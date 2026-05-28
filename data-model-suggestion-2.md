# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Accounts Receivable & Collections · Created: 2026-05-12

## Philosophy

This model treats every state change as an immutable domain event stored in an append-only event store. The current state of any invoice, payment, or collection case is derived by replaying its event stream. Read-optimized projections (materialized views) serve queries — a classic CQRS (Command Query Responsibility Segregation) pattern.

Event sourcing is used in production by financial services firms (Icon Solutions documents its use in payment processing; HighRadius's "agentic AI" internally tracks every AR action as an event for model training). The pattern is the gold standard for domains where regulatory audit trails are non-negotiable — AR automation falls squarely in this category given FASB ASC 606 revenue recognition requirements, NACHA ACH compliance, and GDPR data subject rights.

The core principle is: **never update, only append**. An invoice isn't "updated to paid" — instead, an `InvoicePaid` event is appended, and the read model projection reflects the new state. This means the system can answer "what was the state of invoice #1234 on March 15?" by replaying events up to that date — a capability that normalized relational models cannot provide without expensive audit trigger infrastructure.

**Best for:** Deployments where complete audit trails are mandatory, temporal queries are needed (e.g., "what was our AR aging on the last day of Q1?"), AI model training benefits from rich event histories, and regulatory compliance requires proving the exact sequence of actions taken on every receivable.

**Trade-offs:**
- Pro: Complete, immutable audit trail is inherent — not bolted on
- Pro: Temporal queries ("state at time T") are trivial via event replay
- Pro: Rich event streams are ideal training data for payment prediction and cash application ML models
- Pro: Event replay enables testing new business rules against historical data
- Pro: Natural fit for webhook/event-driven integrations with ERPs and banks
- Con: Higher storage requirements (every state change is persisted, not just current state)
- Con: Read model projections must be maintained and rebuilt; adds operational complexity
- Con: Eventual consistency between write (event store) and read (projections) requires careful UX design
- Con: Developers unfamiliar with event sourcing face a learning curve
- Con: Queries spanning many entities (e.g., "total AR across all customers") require well-designed projections

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 20022 / CAMT.053 | Bank statement ingestion generates `BankStatementImported` and `BankEntryReceived` events; CAMT.053 XML preserved as event payload for full traceability |
| UBL 2.1 / EN 16931 | `InvoiceFinalized` event payload includes the full UBL-compatible invoice document structure |
| PEPPOL BIS Billing 3.0 | `InvoiceDeliveredViaPeppol` event captures PEPPOL delivery receipt and document ID |
| FASB ASC 606 / IFRS 15 | `RevenueRecognized` event links to performance obligation; revenue recognition is an auditable event, not a silent field update |
| ISO 11649 | Structured creditor references stored in `InvoiceFinalized` event payload |
| NACHA / ACH | `AchDebitInitiated`, `AchDebitSettled`, `AchDebitReturned` events provide the full ACH lifecycle audit trail required by 2026 NACHA rules |
| GDPR | Event store supports data subject deletion by tombstoning (marking events as redacted) while preserving the event sequence for audit integrity |
| PCI DSS 4.0.1 | Payment card tokens stored in events; raw card data never enters the event store |

---

## Event Store (Write Side)

```sql
-- ============================================================
-- CORE EVENT STORE
-- ============================================================

-- The single source of truth: an append-only event log
CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    stream_type     TEXT NOT NULL,
        -- 'invoice', 'payment', 'customer', 'dispute', 'dunning_case',
        -- 'credit_assessment', 'bank_statement', 'cash_application_batch'
    stream_id       UUID NOT NULL,     -- the aggregate ID (e.g., invoice UUID)
    event_type      TEXT NOT NULL,
        -- Invoice: 'InvoiceCreated', 'InvoiceLineAdded', 'InvoiceFinalized',
        --          'InvoiceSent', 'InvoiceDelivered', 'InvoiceDeliveredViaPeppol',
        --          'InvoicePaymentApplied', 'InvoicePaid', 'InvoiceVoided',
        --          'InvoiceWrittenOff', 'InvoiceCreditNoteIssued'
        -- Payment: 'PaymentReceived', 'PaymentAllocated', 'PaymentPartiallyAllocated',
        --          'PaymentReversed', 'PaymentUnallocated'
        -- CashApp: 'CashAppBatchStarted', 'CashAppAutoMatched', 'CashAppAiMatched',
        --          'CashAppManuallyMatched', 'CashAppExceptionRaised'
        -- Dunning: 'DunningCaseOpened', 'DunningStepScheduled', 'DunningMessageSent',
        --          'DunningMessageDelivered', 'DunningMessageOpened',
        --          'DunningResponseReceived', 'DunningCaseClosed',
        --          'DunningEscalated', 'DunningAiMessageGenerated'
        -- Dispute: 'DisputeRaised', 'DisputeClassified', 'DisputeAiClassified',
        --          'DisputeAssigned', 'DisputeCommentAdded', 'DisputeResolved',
        --          'DisputeClosed'
        -- Credit:  'CreditAssessed', 'CreditLimitChanged', 'CreditHoldApplied',
        --          'CreditHoldReleased'
        -- Bank:    'BankStatementImported', 'BankEntryReceived'
        -- Predict: 'PaymentPredictionGenerated', 'PredictionModelTrained'
    event_version   INTEGER NOT NULL,  -- schema version for this event type
    sequence_number BIGINT NOT NULL,   -- global ordering within the stream
    payload         JSONB NOT NULL,    -- event-specific data
    metadata        JSONB NOT NULL DEFAULT '{}',
        -- {"user_id": "...", "ip": "...", "correlation_id": "...", "causation_id": "..."}
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    is_redacted     BOOLEAN NOT NULL DEFAULT false  -- GDPR tombstone flag
);

-- Ensure ordering within a stream
ALTER TABLE event_store ADD CONSTRAINT uq_stream_sequence
    UNIQUE (tenant_id, stream_type, stream_id, sequence_number);

-- Primary query patterns
CREATE INDEX idx_es_stream ON event_store(tenant_id, stream_type, stream_id, sequence_number);
CREATE INDEX idx_es_type ON event_store(tenant_id, event_type, occurred_at);
CREATE INDEX idx_es_occurred ON event_store(tenant_id, occurred_at);

-- Partition by month for performance on large tenants
-- (In production, use declarative partitioning on occurred_at)
-- CREATE TABLE event_store_2026_05 PARTITION OF event_store
--     FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');
```

### Example Event Payloads

```sql
-- InvoiceCreated event
-- payload: {
--   "invoice_number": "INV-2026-0042",
--   "customer_id": "c8a1...",
--   "currency": "EUR",
--   "issue_date": "2026-05-12",
--   "due_date": "2026-06-11",
--   "payment_term": "Net 30",
--   "po_number": "PO-9876",
--   "remittance_reference": "RF18539007547034",
--   "lines": [
--     {
--       "line_number": 1,
--       "description": "Consulting services - April 2026",
--       "quantity": 40,
--       "unit_price": 150.00,
--       "line_total": 6000.00,
--       "tax_category": "standard",
--       "tax_rate": 19.00,
--       "tax_amount": 1140.00
--     }
--   ],
--   "subtotal": 6000.00,
--   "tax_total": 1140.00,
--   "total": 7140.00,
--   "peppol_endpoint_id": "0088:7300010000001"
-- }

-- PaymentReceived event
-- payload: {
--   "customer_id": "c8a1...",
--   "amount": 7140.00,
--   "currency": "EUR",
--   "payment_date": "2026-06-08",
--   "payment_method": "bank_transfer",
--   "payment_rail": "sepa",
--   "bank_statement_entry_id": "bse-...",
--   "remittance_reference": "RF18539007547034",
--   "debtor_name": "Acme GmbH"
-- }

-- CashAppAiMatched event
-- payload: {
--   "payment_id": "pay-...",
--   "invoice_id": "inv-...",
--   "amount": 7140.00,
--   "match_confidence": 0.9720,
--   "match_reasons": ["remittance_reference_exact", "amount_exact", "customer_match"],
--   "model_version": "cashapp-v3.2.1"
-- }

-- DunningAiMessageGenerated event
-- payload: {
--   "invoice_id": "inv-...",
--   "customer_id": "c8a1...",
--   "channel": "email",
--   "tone": "empathetic",
--   "subject": "Friendly reminder: Invoice INV-2026-0042 is approaching due date",
--   "body": "...",
--   "model_version": "dunning-llm-v2.0",
--   "payment_prediction": {"probability_on_time": 0.3200, "risk_tier": "high"}
-- }

-- PaymentPredictionGenerated event
-- payload: {
--   "invoice_id": "inv-...",
--   "customer_id": "c8a1...",
--   "probability_on_time": 0.3200,
--   "predicted_pay_date": "2026-06-25",
--   "predicted_days_late": 14,
--   "risk_tier": "high",
--   "model_version": "prediction-v4.1.0",
--   "features": {
--     "historical_avg_days_late": 12.3,
--     "invoice_amount_percentile": 0.85,
--     "payment_count_last_12m": 8,
--     "dispute_count_last_12m": 1,
--     "credit_score": 72.5
--   }
-- }
```

## Read-Side Projections

```sql
-- ============================================================
-- PROJECTION: CURRENT INVOICE STATE
-- ============================================================

CREATE TABLE proj_invoice (
    id              UUID PRIMARY KEY,  -- same as stream_id
    tenant_id       UUID NOT NULL,
    customer_id     UUID NOT NULL,
    invoice_number  TEXT NOT NULL,
    status          TEXT NOT NULL,
    issue_date      DATE NOT NULL,
    due_date        DATE NOT NULL,
    currency        TEXT NOT NULL,
    subtotal        NUMERIC(15,2) NOT NULL,
    tax_total       NUMERIC(15,2) NOT NULL,
    total           NUMERIC(15,2) NOT NULL,
    amount_paid     NUMERIC(15,2) NOT NULL DEFAULT 0,
    amount_due      NUMERIC(15,2) NOT NULL,
    po_number       TEXT,
    remittance_reference TEXT,
    peppol_endpoint_id TEXT,
    peppol_document_id TEXT,
    days_past_due   INTEGER GENERATED ALWAYS AS (CURRENT_DATE - due_date) STORED,
    last_dunning_at TIMESTAMPTZ,
    last_payment_at TIMESTAMPTZ,
    prediction_risk_tier TEXT,
    prediction_probability NUMERIC(5,4),
    last_event_sequence BIGINT NOT NULL,  -- tracks projection freshness
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, invoice_number)
);
CREATE INDEX idx_proj_invoice_tenant_status ON proj_invoice(tenant_id, status);
CREATE INDEX idx_proj_invoice_customer ON proj_invoice(customer_id);
CREATE INDEX idx_proj_invoice_due ON proj_invoice(tenant_id, due_date);
CREATE INDEX idx_proj_invoice_overdue ON proj_invoice(tenant_id, days_past_due)
    WHERE amount_due > 0 AND status NOT IN ('voided', 'written_off');

-- ============================================================
-- PROJECTION: CURRENT CUSTOMER STATE
-- ============================================================

CREATE TABLE proj_customer (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    name            TEXT NOT NULL,
    legal_name      TEXT,
    tax_id          TEXT,
    country_code    TEXT,
    default_currency TEXT NOT NULL,
    billing_email   TEXT,
    peppol_endpoint_id TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    -- Aggregated AR metrics (updated by projection handler)
    total_outstanding NUMERIC(15,2) NOT NULL DEFAULT 0,
    total_overdue   NUMERIC(15,2) NOT NULL DEFAULT 0,
    oldest_overdue_date DATE,
    current_credit_limit NUMERIC(15,2),
    credit_risk_tier TEXT,
    credit_hold_active BOOLEAN NOT NULL DEFAULT false,
    avg_days_to_pay NUMERIC(8,2),
    invoice_count_open INTEGER NOT NULL DEFAULT 0,
    last_payment_date DATE,
    last_event_sequence BIGINT NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_proj_customer_tenant ON proj_customer(tenant_id);
CREATE INDEX idx_proj_customer_overdue ON proj_customer(tenant_id, total_overdue DESC)
    WHERE total_overdue > 0;

-- ============================================================
-- PROJECTION: CURRENT PAYMENT STATE
-- ============================================================

CREATE TABLE proj_payment (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    customer_id     UUID NOT NULL,
    payment_date    DATE NOT NULL,
    amount          NUMERIC(15,2) NOT NULL,
    currency        TEXT NOT NULL,
    payment_method  TEXT NOT NULL,
    payment_rail    TEXT,
    status          TEXT NOT NULL,
    amount_allocated NUMERIC(15,2) NOT NULL DEFAULT 0,
    amount_unallocated NUMERIC(15,2) NOT NULL,
    bank_statement_entry_id UUID,
    match_method    TEXT,              -- 'auto_exact', 'auto_ai', 'manual'
    match_confidence NUMERIC(5,4),
    last_event_sequence BIGINT NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_proj_payment_tenant ON proj_payment(tenant_id);
CREATE INDEX idx_proj_payment_customer ON proj_payment(customer_id);
CREATE INDEX idx_proj_payment_unallocated ON proj_payment(tenant_id)
    WHERE amount_unallocated > 0;

-- ============================================================
-- PROJECTION: PAYMENT ALLOCATIONS
-- ============================================================

CREATE TABLE proj_payment_allocation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_id      UUID NOT NULL REFERENCES proj_payment(id),
    invoice_id      UUID NOT NULL REFERENCES proj_invoice(id),
    amount          NUMERIC(15,2) NOT NULL,
    allocation_type TEXT NOT NULL,
    match_method    TEXT NOT NULL,
    match_confidence NUMERIC(5,4),
    allocated_at    TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_proj_pa_payment ON proj_payment_allocation(payment_id);
CREATE INDEX idx_proj_pa_invoice ON proj_payment_allocation(invoice_id);

-- ============================================================
-- PROJECTION: DISPUTE STATE
-- ============================================================

CREATE TABLE proj_dispute (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    invoice_id      UUID NOT NULL,
    customer_id     UUID NOT NULL,
    dispute_number  TEXT NOT NULL,
    status          TEXT NOT NULL,
    category        TEXT NOT NULL,
    subcategory     TEXT,
    amount          NUMERIC(15,2) NOT NULL,
    currency        TEXT NOT NULL,
    description     TEXT,
    assigned_to     UUID,
    raised_at       TIMESTAMPTZ NOT NULL,
    resolved_at     TIMESTAMPTZ,
    resolution_amount NUMERIC(15,2),
    ai_classified   BOOLEAN NOT NULL DEFAULT false,
    comment_count   INTEGER NOT NULL DEFAULT 0,
    last_event_sequence BIGINT NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_proj_dispute_tenant ON proj_dispute(tenant_id, status);
CREATE INDEX idx_proj_dispute_invoice ON proj_dispute(invoice_id);

-- ============================================================
-- PROJECTION: DUNNING CASE STATE
-- ============================================================

CREATE TABLE proj_dunning_case (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    invoice_id      UUID NOT NULL,
    customer_id     UUID NOT NULL,
    status          TEXT NOT NULL,     -- 'active', 'paused', 'closed'
    current_step    INTEGER NOT NULL DEFAULT 0,
    escalation_level TEXT NOT NULL,
    total_messages_sent INTEGER NOT NULL DEFAULT 0,
    last_message_sent_at TIMESTAMPTZ,
    last_message_opened_at TIMESTAMPTZ,
    last_response_at TIMESTAMPTZ,
    next_action_at  TIMESTAMPTZ,
    ai_tone_used    TEXT,
    last_event_sequence BIGINT NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_proj_dunning_tenant ON proj_dunning_case(tenant_id, status);
CREATE INDEX idx_proj_dunning_next ON proj_dunning_case(tenant_id, next_action_at)
    WHERE status = 'active';

-- ============================================================
-- PROJECTION: AR AGING SNAPSHOT
-- ============================================================

CREATE TABLE proj_ar_aging (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    snapshot_date   DATE NOT NULL,
    currency        TEXT NOT NULL,
    bucket_current  NUMERIC(15,2) NOT NULL DEFAULT 0,
    bucket_1_30     NUMERIC(15,2) NOT NULL DEFAULT 0,
    bucket_31_60    NUMERIC(15,2) NOT NULL DEFAULT 0,
    bucket_61_90    NUMERIC(15,2) NOT NULL DEFAULT 0,
    bucket_91_120   NUMERIC(15,2) NOT NULL DEFAULT 0,
    bucket_121_180  NUMERIC(15,2) NOT NULL DEFAULT 0,
    bucket_180_plus NUMERIC(15,2) NOT NULL DEFAULT 0,
    total_outstanding NUMERIC(15,2) NOT NULL,
    dso             NUMERIC(8,2),
    invoice_count   INTEGER NOT NULL,
    customer_count  INTEGER NOT NULL,
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, snapshot_date, currency)
);
CREATE INDEX idx_proj_aging_tenant ON proj_ar_aging(tenant_id, snapshot_date DESC);
```

## Tenant & Configuration (Non-Event-Sourced)

```sql
-- ============================================================
-- CONFIGURATION TABLES (not event-sourced — CRUD is fine for config)
-- ============================================================

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    default_currency TEXT NOT NULL DEFAULT 'USD',
    timezone        TEXT NOT NULL DEFAULT 'UTC',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           TEXT NOT NULL,
    display_name    TEXT NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE TABLE dunning_campaign_config (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            TEXT NOT NULL,
    steps           JSONB NOT NULL,
    -- Example steps: [
    --   {"step": 1, "days_past_due": -3, "channel": "email", "level": "friendly_reminder"},
    --   {"step": 2, "days_past_due": 7, "channel": "email", "level": "standard"},
    --   {"step": 3, "days_past_due": 21, "channel": "phone", "level": "urgent"},
    --   {"step": 4, "days_past_due": 45, "channel": "email", "level": "final_notice"}
    -- ]
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE erp_connection (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    erp_type        TEXT NOT NULL,
    name            TEXT NOT NULL,
    config          JSONB NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE bank_account (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            TEXT NOT NULL,
    iban            TEXT,
    account_number  TEXT,
    currency        TEXT NOT NULL DEFAULT 'USD',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ai_model_registry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    model_type      TEXT NOT NULL,     -- 'payment_prediction', 'cash_application', 'dunning_generation', 'dispute_classification'
    model_version   TEXT NOT NULL,
    trained_at      TIMESTAMPTZ NOT NULL,
    training_event_range TSTZRANGE,    -- range of events used for training
    metrics         JSONB NOT NULL,    -- {"accuracy": 0.87, "f1": 0.84, "auc": 0.91}
    is_active       BOOLEAN NOT NULL DEFAULT false,
    model_artifact  TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, model_type, model_version)
);
```

## Temporal Queries (The Event-Sourcing Advantage)

```sql
-- ============================================================
-- EXAMPLE: Reconstruct invoice state at a specific point in time
-- ============================================================

-- "What was the status of invoice INV-2026-0042 on June 1, 2026?"
-- This query replays events to reconstruct state — impossible in a
-- traditional CRUD model without a separate audit table.

WITH invoice_events AS (
    SELECT
        event_type,
        payload,
        occurred_at,
        ROW_NUMBER() OVER (ORDER BY sequence_number) AS seq
    FROM event_store
    WHERE tenant_id = 'tenant-uuid-here'
      AND stream_type = 'invoice'
      AND stream_id = 'invoice-uuid-here'
      AND occurred_at <= '2026-06-01T23:59:59Z'
    ORDER BY sequence_number
)
SELECT
    payload->>'invoice_number' AS invoice_number,
    event_type AS last_event,
    occurred_at AS last_event_at,
    CASE
        WHEN event_type = 'InvoiceCreated' THEN 'draft'
        WHEN event_type = 'InvoiceFinalized' THEN 'finalized'
        WHEN event_type = 'InvoiceSent' THEN 'sent'
        WHEN event_type = 'InvoicePaymentApplied' THEN 'partially_paid'
        WHEN event_type = 'InvoicePaid' THEN 'paid'
        WHEN event_type = 'InvoiceVoided' THEN 'voided'
        ELSE 'unknown'
    END AS status_at_date
FROM invoice_events
WHERE seq = (SELECT MAX(seq) FROM invoice_events);

-- ============================================================
-- EXAMPLE: AR aging snapshot as of any historical date
-- ============================================================

-- "What was our AR aging on March 31, 2026 (end of Q1)?"
-- Replay all invoice and payment events up to that date to reconstruct
-- the outstanding balance for each invoice.

WITH invoice_states AS (
    SELECT DISTINCT ON (stream_id)
        stream_id AS invoice_id,
        payload->>'customer_id' AS customer_id,
        (payload->>'total')::NUMERIC AS total,
        (payload->>'due_date')::DATE AS due_date,
        event_type AS last_status_event
    FROM event_store
    WHERE tenant_id = 'tenant-uuid-here'
      AND stream_type = 'invoice'
      AND event_type IN ('InvoiceFinalized', 'InvoiceSent', 'InvoicePaymentApplied', 'InvoicePaid', 'InvoiceVoided')
      AND occurred_at <= '2026-03-31T23:59:59Z'
    ORDER BY stream_id, sequence_number DESC
),
payments_applied AS (
    SELECT
        payload->>'invoice_id' AS invoice_id,
        SUM((payload->>'amount')::NUMERIC) AS total_paid
    FROM event_store
    WHERE tenant_id = 'tenant-uuid-here'
      AND event_type IN ('CashAppAutoMatched', 'CashAppAiMatched', 'CashAppManuallyMatched')
      AND occurred_at <= '2026-03-31T23:59:59Z'
    GROUP BY payload->>'invoice_id'
)
SELECT
    CASE
        WHEN '2026-03-31'::DATE <= is.due_date THEN 'current'
        WHEN '2026-03-31'::DATE - is.due_date BETWEEN 1 AND 30 THEN '1-30'
        WHEN '2026-03-31'::DATE - is.due_date BETWEEN 31 AND 60 THEN '31-60'
        WHEN '2026-03-31'::DATE - is.due_date BETWEEN 61 AND 90 THEN '61-90'
        ELSE '90+'
    END AS aging_bucket,
    COUNT(*) AS invoice_count,
    SUM(is.total - COALESCE(pa.total_paid, 0)) AS amount_outstanding
FROM invoice_states is
LEFT JOIN payments_applied pa ON pa.invoice_id = is.invoice_id::TEXT
WHERE is.last_status_event NOT IN ('InvoicePaid', 'InvoiceVoided')
  AND is.total - COALESCE(pa.total_paid, 0) > 0
GROUP BY 1
ORDER BY 1;
```

## Projection Rebuild Process

```sql
-- ============================================================
-- PROJECTION CHECKPOINT: tracks which events have been projected
-- ============================================================

CREATE TABLE projection_checkpoint (
    projection_name TEXT NOT NULL,
    tenant_id       UUID NOT NULL,
    last_event_id   UUID NOT NULL,
    last_sequence   BIGINT NOT NULL,
    last_occurred_at TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (projection_name, tenant_id)
);

-- To rebuild a projection from scratch:
-- 1. TRUNCATE the projection table
-- 2. DELETE FROM projection_checkpoint WHERE projection_name = 'proj_invoice'
-- 3. Run the projection handler, which replays all events from sequence 0

-- To catch up a projection after downtime:
-- SELECT * FROM event_store
-- WHERE tenant_id = :tenant
--   AND sequence_number > (
--     SELECT last_sequence FROM projection_checkpoint
--     WHERE projection_name = 'proj_invoice' AND tenant_id = :tenant
--   )
-- ORDER BY sequence_number;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 1 | Single append-only event_store table (partitioned by month) |
| Projections — Core | 4 | proj_invoice, proj_customer, proj_payment, proj_payment_allocation |
| Projections — AR Ops | 3 | proj_dispute, proj_dunning_case, proj_ar_aging |
| Projection Infrastructure | 1 | projection_checkpoint |
| Configuration (CRUD) | 6 | tenant, app_user, dunning_campaign_config, erp_connection, bank_account, ai_model_registry |
| **Total** | **15** | Dramatically fewer tables than normalized; complexity shifts to event handlers and projection logic |

---

## Key Design Decisions

1. **Single event store table** — all domain events for all aggregate types live in one partitioned table. This simplifies backup, replication, and cross-aggregate queries. The `stream_type` + `stream_id` composite identifies each aggregate's event stream. In production, the table would be partitioned by `occurred_at` (monthly) for performance.

2. **Events are the source of truth; projections are disposable** — the `proj_*` tables can be dropped and rebuilt from the event store at any time. This means schema changes to read models are non-destructive migrations: create a new projection, replay events, swap. No data migration scripts needed.

3. **Configuration tables use traditional CRUD** — tenant settings, dunning campaign configurations, and ERP connections don't benefit from event sourcing (they change rarely and don't need temporal queries). Mixing CRUD for config with event sourcing for domain data is a pragmatic pattern used in production financial systems.

4. **GDPR via tombstoning** — the `is_redacted` flag on events allows marking personal data events as redacted (payload replaced with `{"redacted": true, "reason": "gdpr_deletion", "redacted_at": "..."}`) without breaking the event sequence. The projection handler skips redacted events. This satisfies GDPR Article 17 while preserving the audit chain integrity.

5. **Event versioning** — `event_version` allows event schema evolution. When the payload structure of `InvoiceCreated` changes (e.g., adding a new field), the version increments. Projection handlers include upcasters that transform old event versions to the current schema during replay.

6. **Correlation and causation IDs** — the `metadata` JSONB field on each event carries `correlation_id` (which user action or API call triggered this event chain) and `causation_id` (which preceding event caused this one). This enables full causal tracing: "this dunning email was sent because this payment prediction scored high risk, which was triggered by this invoice creation."

7. **AI events are first-class citizens** — `PaymentPredictionGenerated`, `CashAppAiMatched`, and `DunningAiMessageGenerated` are domain events just like `InvoiceCreated`. This means AI model decisions are auditable, traceable, and replayable. When a new model version is deployed, you can replay historical events through it to compare outcomes.

8. **Projection freshness tracking** — each projection row carries `last_event_sequence` so the application can detect stale projections. The `projection_checkpoint` table tracks global progress per projection per tenant, enabling parallel projection catch-up after downtime.

9. **Natural fit for ML training** — the event store is a chronologically ordered dataset of every AR action. Payment prediction models train on the sequence: `InvoiceCreated` → `DunningStepScheduled` → ... → `InvoicePaid` (with actual days to payment). Cash application models train on `BankEntryReceived` → `CashAppAutoMatched`/`CashAppManuallyMatched` pairs. No separate data pipeline is needed to extract training data.

10. **Event-driven integration** — the event store naturally feeds webhook/event-bus integrations. ERP sync, bank statement imports, and PEPPOL delivery confirmations are all events that arrive asynchronously and are appended to the store. The projection handler processes them in order, maintaining consistency.
