# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Accounts Receivable & Collections · Created: 2026-05-12

## Philosophy

This model uses a relational backbone for the core AR entities (invoices, payments, customers, disputes) but delegates jurisdiction-specific, configurable, and AI-generated fields to JSONB columns. The relational structure ensures query performance and referential integrity for the fields that every deployment shares, while JSONB columns absorb the variation that comes from different countries, ERPs, industries, and AI model outputs.

This approach is modeled after how modern SaaS platforms like Stripe handle extensibility. Stripe's Invoice object has fixed fields (`amount_due`, `currency`, `status`) alongside a freeform `metadata` map and structured-but-variable `custom_fields`. The same pattern appears in Versapay's API (fixed invoice fields plus configurable attributes) and NetSuite's SuiteTalk REST (fixed record fields plus custom fields stored as key-value pairs).

The hybrid model is strongest for rapid MVP development and multi-jurisdiction deployment. When Belgium mandates XRechnung-specific invoice fields and Australia requires different GST structures, you add keys to a JSONB column rather than running ALTER TABLE migrations. When a new AI model produces output fields that didn't exist at schema design time, those land in JSONB too. The trade-off is that JSONB fields lack database-level type constraints — validation shifts to the application layer.

**Best for:** Teams building an MVP that must support multiple jurisdictions quickly, projects where the data model is still evolving, and deployments where AI model outputs change frequently and shouldn't require schema migrations.

**Trade-offs:**
- Pro: No ALTER TABLE migrations when adding jurisdiction-specific or AI-specific fields
- Pro: Fastest path from design to working MVP — fewer tables, less ORM boilerplate
- Pro: Natural fit for multi-jurisdiction e-invoicing where each country mandates different fields
- Pro: JSONB columns with GIN indexes provide excellent query performance for containment queries
- Pro: Flexible metadata supports customer-specific customizations without schema changes
- Con: JSONB fields lack database-level type constraints and NOT NULL enforcement
- Con: Application-layer validation is required for all JSONB structures
- Con: Foreign key relationships cannot reference values inside JSONB columns
- Con: Complex JSONB queries (nested path extraction) are less readable than simple column access
- Con: Data warehouse/BI tools may struggle with variable JSONB structures

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 20022 / CAMT.053 | Bank statement entries stored with relational core fields; CAMT.053-specific XML elements preserved in `raw_entry JSONB` for format-specific data that varies between bank implementations |
| UBL 2.1 / EN 16931 | Core EN 16931 mandatory fields are relational columns; country-specific extensions (XRechnung Leitweg-ID, FatturaPA CodiceDestinatario) go in `invoice.country_extensions JSONB` |
| PEPPOL BIS Billing 3.0 | PEPPOL delivery metadata (endpoint IDs, document IDs, delivery receipts) stored in `invoice.delivery_channels JSONB` array |
| ISO 3166 / ISO 4217 | Relational `country_code` and `currency` columns use standard codes; no JSONB needed |
| ANSI X12 810/820 | EDI-specific segment data preserved in `invoice.edi_data JSONB` for round-trip fidelity |
| FASB ASC 606 / IFRS 15 | Revenue recognition metadata in `invoice.rev_rec JSONB` — varies between ASC 606 and IFRS 15 regimes |
| PCI DSS 4.0.1 | Payment method JSONB stores tokenized references only; no card data |
| NACHA / ACH | ACH origination details in `payment.rail_details JSONB` with fraud monitoring status fields |

---

## Core Tables

```sql
-- ============================================================
-- TENANT & IDENTITY
-- ============================================================

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    default_currency TEXT NOT NULL DEFAULT 'USD',
    timezone        TEXT NOT NULL DEFAULT 'UTC',
    -- All tenant configuration in one JSONB column
    config          JSONB NOT NULL DEFAULT '{}',
    -- Example config: {
    --   "dunning_defaults": {"net_days": 30, "escalation_days": [7, 21, 45, 60]},
    --   "invoice_prefix": "INV",
    --   "invoice_sequence": 1042,
    --   "ai_features": {"payment_prediction": true, "ai_dunning": true, "ai_cash_app": true},
    --   "peppol": {"access_point": "storecove", "sender_id": "0088:1234567890"},
    --   "erp_sync": {"type": "netsuite", "sync_interval_minutes": 15},
    --   "credit_defaults": {"auto_hold_days_overdue": 90, "default_limit": 50000},
    --   "supported_currencies": ["USD", "EUR", "GBP"],
    --   "country_rules": {
    --     "DE": {"tax_rate": 19, "e_invoice_format": "xrechnung"},
    --     "AU": {"tax_rate": 10, "e_invoice_format": "peppol_bis3"}
    --   }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           TEXT NOT NULL,
    display_name    TEXT NOT NULL,
    role            TEXT NOT NULL DEFAULT 'viewer',
        -- 'admin', 'ar_manager', 'collector', 'credit_analyst', 'viewer'
    permissions     JSONB NOT NULL DEFAULT '[]',
    -- Example permissions: ["invoice:create", "payment:allocate", "dispute:resolve",
    --                       "dunning:send", "credit:assess", "report:view"]
    is_active       BOOLEAN NOT NULL DEFAULT true,
    profile         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

ALTER TABLE app_user ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON app_user
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
```

## Customer & Credit

```sql
-- ============================================================
-- CUSTOMER & CREDIT
-- ============================================================

CREATE TABLE customer (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    external_id     TEXT,
    name            TEXT NOT NULL,
    country_code    TEXT,              -- ISO 3166-1 alpha-2
    default_currency TEXT NOT NULL DEFAULT 'USD',
    billing_email   TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,

    -- Credit management (relational — queried frequently)
    credit_limit    NUMERIC(15,2),
    credit_limit_currency TEXT,
    credit_risk_tier TEXT DEFAULT 'medium',  -- 'low', 'medium', 'high', 'critical'
    credit_hold     BOOLEAN NOT NULL DEFAULT false,

    -- Aggregated AR metrics (updated by triggers or application)
    total_outstanding NUMERIC(15,2) NOT NULL DEFAULT 0,
    total_overdue   NUMERIC(15,2) NOT NULL DEFAULT 0,
    avg_days_to_pay NUMERIC(8,2),
    open_invoice_count INTEGER NOT NULL DEFAULT 0,
    last_payment_date DATE,

    -- Flexible fields
    contacts        JSONB NOT NULL DEFAULT '[]',
    -- Example contacts: [
    --   {"name": "Jane Smith", "email": "jane@acme.com", "role": "ap_manager", "is_primary": true, "phone": "+1-555-0123"},
    --   {"name": "Bob Lee", "email": "bob@acme.com", "role": "billing", "is_primary": false}
    -- ]

    addresses       JSONB NOT NULL DEFAULT '{}',
    -- Example addresses: {
    --   "billing": {"street": "123 Main St", "city": "Austin", "state": "TX", "postal_code": "78701", "country": "US"},
    --   "shipping": {"street": "456 Oak Ave", "city": "Austin", "state": "TX", "postal_code": "78702", "country": "US"}
    -- }

    identifiers     JSONB NOT NULL DEFAULT '{}',
    -- Example identifiers: {
    --   "tax_id": "DE123456789",
    --   "duns": "123456789",
    --   "peppol_id": "0088:7300010000001",
    --   "lei": "5493001KJTIIGC8Y1R12",
    --   "erp_customer_id": "CUST-00042"
    -- }

    credit_history  JSONB NOT NULL DEFAULT '[]',
    -- Example credit_history: [
    --   {"date": "2026-01-15", "limit": 50000, "score": 78, "source": "dnb", "risk_tier": "medium", "assessed_by": "user-uuid"},
    --   {"date": "2026-04-01", "limit": 75000, "score": 82, "source": "internal", "risk_tier": "low", "assessed_by": "user-uuid"}
    -- ]

    metadata        JSONB NOT NULL DEFAULT '{}',

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_customer_tenant ON customer(tenant_id);
CREATE INDEX idx_customer_external ON customer(tenant_id, external_id);
CREATE INDEX idx_customer_overdue ON customer(tenant_id, total_overdue DESC) WHERE total_overdue > 0;
CREATE INDEX idx_customer_credit_hold ON customer(tenant_id) WHERE credit_hold = true;
-- GIN index for searching inside JSONB identifiers
CREATE INDEX idx_customer_identifiers ON customer USING GIN (identifiers);
```

## Invoicing

```sql
-- ============================================================
-- INVOICING
-- ============================================================

CREATE TABLE invoice (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    invoice_number  TEXT NOT NULL,
    external_id     TEXT,
    status          TEXT NOT NULL DEFAULT 'draft',
    issue_date      DATE NOT NULL,
    due_date        DATE NOT NULL,
    currency        TEXT NOT NULL,

    -- Core monetary fields (relational — used in every query)
    subtotal        NUMERIC(15,2) NOT NULL,
    tax_total       NUMERIC(15,2) NOT NULL DEFAULT 0,
    total           NUMERIC(15,2) NOT NULL,
    amount_paid     NUMERIC(15,2) NOT NULL DEFAULT 0,
    amount_due      NUMERIC(15,2) NOT NULL,

    -- Common fields (relational)
    po_number       TEXT,
    remittance_reference TEXT,         -- ISO 11649 RF reference
    payment_term    TEXT,              -- 'Net 30', 'Net 60', '2/10 Net 30'
    net_days        INTEGER,

    -- Line items as JSONB array (fewer tables, flexible structure)
    lines           JSONB NOT NULL DEFAULT '[]',
    -- Example lines: [
    --   {
    --     "line_number": 1,
    --     "description": "Consulting services - April 2026",
    --     "quantity": 40,
    --     "unit_price": 150.00,
    --     "line_total": 6000.00,
    --     "tax_category": "standard",
    --     "tax_rate": 19.00,
    --     "tax_amount": 1140.00,
    --     "product_code": "SVC-CONSULT",
    --     "unit_of_measure": "hours"
    --   }
    -- ]

    -- Tax breakdown (varies by jurisdiction)
    tax_breakdown   JSONB NOT NULL DEFAULT '[]',
    -- Example: [
    --   {"category": "standard", "rate": 19.00, "taxable_amount": 6000.00, "tax_amount": 1140.00}
    -- ]

    -- Delivery tracking (multi-channel)
    delivery_channels JSONB NOT NULL DEFAULT '[]',
    -- Example: [
    --   {"channel": "email", "status": "delivered", "sent_at": "2026-05-12T10:00:00Z", "recipient": "ap@acme.com"},
    --   {"channel": "peppol", "status": "delivered", "sent_at": "2026-05-12T10:01:00Z", "peppol_doc_id": "peppolid-123", "peppol_endpoint": "0088:7300010000001"},
    --   {"channel": "portal", "status": "viewed", "viewed_at": "2026-05-12T14:30:00Z"}
    -- ]

    -- Country-specific extensions
    country_extensions JSONB NOT NULL DEFAULT '{}',
    -- Germany XRechnung example: {"leitweg_id": "04011000-1234512345-06", "buyer_reference": "BUYER-REF-001"}
    -- Italy FatturaPA example: {"codice_destinatario": "0000000", "tipo_documento": "TD01"}
    -- Australia example: {"abn": "51824753556", "gst_amount": 600.00}

    -- EDI data (preserved for round-trip fidelity)
    edi_data        JSONB,

    -- Revenue recognition
    rev_rec         JSONB,
    -- Example: {"standard": "asc606", "recognized_date": "2026-04-30", "performance_obligation": "completed"}

    -- AI predictions linked to this invoice
    ai_predictions  JSONB NOT NULL DEFAULT '{}',
    -- Example: {
    --   "payment_prediction": {
    --     "probability_on_time": 0.32,
    --     "predicted_pay_date": "2026-06-25",
    --     "predicted_days_late": 14,
    --     "risk_tier": "high",
    --     "model_version": "prediction-v4.1.0",
    --     "predicted_at": "2026-05-12T10:00:00Z"
    --   },
    --   "dispute_risk": {"probability": 0.15, "likely_category": "pricing_error"}
    -- }

    -- Flexible metadata
    metadata        JSONB NOT NULL DEFAULT '{}',
    tags            TEXT[] DEFAULT '{}',

    created_by      UUID REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, invoice_number)
);
CREATE INDEX idx_invoice_tenant_status ON invoice(tenant_id, status);
CREATE INDEX idx_invoice_customer ON invoice(customer_id);
CREATE INDEX idx_invoice_due_date ON invoice(tenant_id, due_date);
CREATE INDEX idx_invoice_overdue ON invoice(tenant_id, amount_due) WHERE amount_due > 0;
CREATE INDEX idx_invoice_tags ON invoice USING GIN (tags);
-- GIN index for querying inside JSONB predictions
CREATE INDEX idx_invoice_ai ON invoice USING GIN (ai_predictions);
```

## Payments & Cash Application

```sql
-- ============================================================
-- PAYMENTS & CASH APPLICATION
-- ============================================================

CREATE TABLE bank_statement_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    bank_account_id UUID,             -- optional FK to a bank_accounts config table
    statement_date  DATE NOT NULL,
    amount          NUMERIC(15,2) NOT NULL,
    currency        TEXT NOT NULL,
    credit_debit    TEXT NOT NULL,     -- 'credit', 'debit'
    booking_date    DATE NOT NULL,
    value_date      DATE,
    debtor_name     TEXT,
    remittance_info TEXT,
    remittance_reference TEXT,
    status          TEXT NOT NULL DEFAULT 'unmatched',
    format_source   TEXT,              -- 'camt053', 'mt940', 'csv', 'ofx'

    -- Full raw entry data (format-specific fields vary)
    raw_entry       JSONB,
    -- CAMT.053 example: {
    --   "ntry_ref": "20260512001",
    --   "acct_svcr_ref": "SVCR-REF-001",
    --   "domain": {"code": "PMNT", "family": "RCDT", "sub_family": "ESCT"},
    --   "related_parties": {"debtor": {"name": "Acme GmbH", "id": "DE89370400440532013000"}},
    --   "remittance_info": {"structured": {"creditor_ref": "RF18539007547034"}, "unstructured": "Invoice INV-2026-0042"}
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_bse_tenant_status ON bank_statement_entry(tenant_id, status);
CREATE INDEX idx_bse_date ON bank_statement_entry(tenant_id, booking_date);

CREATE TABLE payment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    payment_date    DATE NOT NULL,
    amount          NUMERIC(15,2) NOT NULL,
    currency        TEXT NOT NULL,
    payment_method  TEXT NOT NULL,     -- 'bank_transfer', 'ach', 'credit_card', 'check', 'wire'
    status          TEXT NOT NULL DEFAULT 'received',
    bank_statement_entry_id UUID REFERENCES bank_statement_entry(id),

    -- Rail-specific details (ACH, SEPA, SWIFT — each has different fields)
    rail_details    JSONB NOT NULL DEFAULT '{}',
    -- ACH example: {"rail": "ach", "trace_number": "091000010000001", "sec_code": "CCD", "fraud_check_status": "passed"}
    -- SEPA example: {"rail": "sepa", "end_to_end_id": "E2E-REF-001", "mandate_id": "MNDT-001"}
    -- Wire example: {"rail": "swift", "swift_ref": "SWIFTREF001", "intermediary_bank": "DEUTDEFF"}

    notes           TEXT,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_payment_tenant ON payment(tenant_id);
CREATE INDEX idx_payment_customer ON payment(customer_id);
CREATE INDEX idx_payment_date ON payment(tenant_id, payment_date);

CREATE TABLE payment_allocation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_id      UUID NOT NULL REFERENCES payment(id),
    invoice_id      UUID NOT NULL REFERENCES invoice(id),
    amount          NUMERIC(15,2) NOT NULL,
    allocation_type TEXT NOT NULL DEFAULT 'payment',
    match_method    TEXT NOT NULL,     -- 'auto_exact', 'auto_ai', 'manual'
    match_confidence NUMERIC(5,4),

    -- AI match explanation (only populated for AI matches)
    match_details   JSONB,
    -- Example: {
    --   "model_version": "cashapp-v3.2.1",
    --   "confidence": 0.972,
    --   "reasons": ["remittance_reference_exact", "amount_exact", "customer_match"],
    --   "alternative_matches": [
    --     {"invoice_id": "inv-other-uuid", "confidence": 0.34, "reasons": ["amount_partial"]}
    --   ]
    -- }

    allocated_by    UUID REFERENCES app_user(id),
    allocated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_pa_payment ON payment_allocation(payment_id);
CREATE INDEX idx_pa_invoice ON payment_allocation(invoice_id);
```

## Dunning & Collections

```sql
-- ============================================================
-- DUNNING & COLLECTIONS
-- ============================================================

CREATE TABLE dunning_case (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    invoice_id      UUID NOT NULL REFERENCES invoice(id),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    status          TEXT NOT NULL DEFAULT 'active',  -- 'active', 'paused', 'closed'
    current_step    INTEGER NOT NULL DEFAULT 0,
    escalation_level TEXT NOT NULL DEFAULT 'friendly_reminder',

    -- Campaign config (copied at creation, not FK — allows campaign changes without affecting active cases)
    campaign_config JSONB NOT NULL,
    -- Example: {
    --   "campaign_name": "Standard Net 30",
    --   "steps": [
    --     {"step": 1, "days_past_due": -3, "channel": "email", "level": "friendly_reminder", "auto_send": true},
    --     {"step": 2, "days_past_due": 7, "channel": "email", "level": "standard", "auto_send": true},
    --     {"step": 3, "days_past_due": 21, "channel": "phone", "level": "urgent", "auto_send": false},
    --     {"step": 4, "days_past_due": 45, "channel": "email", "level": "final_notice", "auto_send": true}
    --   ]
    -- }

    -- Action log (append-only array of all dunning actions taken)
    actions         JSONB NOT NULL DEFAULT '[]',
    -- Example: [
    --   {
    --     "step": 1, "channel": "email", "status": "delivered", "sent_at": "2026-05-09T09:00:00Z",
    --     "opened_at": "2026-05-09T14:22:00Z", "subject": "Friendly reminder: INV-2026-0042",
    --     "ai_generated": false, "assigned_to": null
    --   },
    --   {
    --     "step": 2, "channel": "email", "status": "sent", "sent_at": "2026-05-19T09:00:00Z",
    --     "subject": "Payment reminder: INV-2026-0042 is 7 days past due",
    --     "ai_generated": true, "ai_tone": "firm", "ai_model": "dunning-llm-v2.0",
    --     "message_body": "Dear Jane, we noticed invoice INV-2026-0042 for EUR 7,140.00...",
    --     "assigned_to": "user-uuid"
    --   }
    -- ]

    next_action_at  TIMESTAMPTZ,
    assigned_to     UUID REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_dunning_tenant_status ON dunning_case(tenant_id, status);
CREATE INDEX idx_dunning_next_action ON dunning_case(tenant_id, next_action_at) WHERE status = 'active';
CREATE INDEX idx_dunning_invoice ON dunning_case(invoice_id);
CREATE INDEX idx_dunning_customer ON dunning_case(customer_id);
```

## Disputes

```sql
-- ============================================================
-- DISPUTES & DEDUCTIONS
-- ============================================================

CREATE TABLE dispute (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    invoice_id      UUID NOT NULL REFERENCES invoice(id),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    dispute_number  TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'open',
    category        TEXT NOT NULL,
    subcategory     TEXT,
    amount          NUMERIC(15,2) NOT NULL,
    currency        TEXT NOT NULL,
    description     TEXT,
    assigned_to     UUID REFERENCES app_user(id),

    -- AI classification details
    ai_classification JSONB,
    -- Example: {
    --   "classified": true,
    --   "category": "pricing_error",
    --   "confidence": 0.89,
    --   "model_version": "dispute-clf-v1.3",
    --   "classified_at": "2026-05-12T10:05:00Z",
    --   "alternative_categories": [
    --     {"category": "quantity_discrepancy", "confidence": 0.08}
    --   ]
    -- }

    -- Resolution details
    resolution      JSONB,
    -- Example: {
    --   "outcome": "accepted",
    --   "amount": 500.00,
    --   "credit_note_id": "cn-uuid",
    --   "resolved_by": "user-uuid",
    --   "resolved_at": "2026-05-20T16:00:00Z",
    --   "notes": "Pricing error confirmed — credit note issued"
    -- }

    -- Conversation thread (comments from both sides)
    comments        JSONB NOT NULL DEFAULT '[]',
    -- Example: [
    --   {"author": "customer", "name": "Jane Smith", "body": "We were quoted $145/unit, not $150", "at": "2026-05-12T10:00:00Z", "attachments": []},
    --   {"author": "internal", "user_id": "user-uuid", "body": "Checking with sales team", "at": "2026-05-12T11:30:00Z", "attachments": []},
    --   {"author": "internal", "user_id": "user-uuid", "body": "Confirmed — pricing error. Issuing credit note.", "at": "2026-05-13T09:00:00Z", "attachments": ["attachment-uuid"]}
    -- ]

    raised_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, dispute_number)
);
CREATE INDEX idx_dispute_tenant_status ON dispute(tenant_id, status);
CREATE INDEX idx_dispute_invoice ON dispute(invoice_id);
CREATE INDEX idx_dispute_customer ON dispute(customer_id);
CREATE INDEX idx_dispute_category ON dispute(tenant_id, category);
```

## Analytics & Audit

```sql
-- ============================================================
-- ANALYTICS & REPORTING
-- ============================================================

-- Daily AR aging snapshots (generated by scheduled job)
CREATE TABLE ar_aging_snapshot (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    snapshot_date   DATE NOT NULL,
    currency        TEXT NOT NULL,
    data            JSONB NOT NULL,
    -- Example data: {
    --   "totals": {
    --     "current": 150000, "1_30": 45000, "31_60": 12000,
    --     "61_90": 8000, "91_120": 3000, "121_180": 1500, "180_plus": 500,
    --     "total": 220000
    --   },
    --   "dso": 38.5,
    --   "invoice_count": 142,
    --   "customer_count": 67,
    --   "by_risk_tier": {
    --     "low": {"amount": 165000, "count": 98},
    --     "medium": {"amount": 35000, "count": 28},
    --     "high": {"amount": 17000, "count": 12},
    --     "critical": {"amount": 3000, "count": 4}
    --   },
    --   "by_currency": {
    --     "USD": {"total": 180000, "count": 110},
    --     "EUR": {"total": 40000, "count": 32}
    --   }
    -- }
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, snapshot_date, currency)
);
CREATE INDEX idx_aging_snapshot_tenant ON ar_aging_snapshot(tenant_id, snapshot_date DESC);

-- Cash flow forecast
CREATE TABLE cash_forecast (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    forecast_date   DATE NOT NULL,
    currency        TEXT NOT NULL,
    forecast_data   JSONB NOT NULL,
    -- Example: {
    --   "expected_inflow": 85000,
    --   "confidence_low": 72000,
    --   "confidence_high": 95000,
    --   "model_version": "forecast-v2.1",
    --   "by_customer": [
    --     {"customer_id": "cust-uuid", "name": "Acme Corp", "expected": 25000, "confidence": 0.85}
    --   ],
    --   "by_aging_bucket": {"current": 60000, "1_30": 20000, "31_60": 5000}
    -- }
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_cash_forecast_tenant ON cash_forecast(tenant_id, forecast_date);

-- ============================================================
-- AUDIT LOG
-- ============================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_type     TEXT NOT NULL,
    entity_id       UUID NOT NULL,
    action          TEXT NOT NULL,
    changes         JSONB NOT NULL,
    -- Example: {"status": {"from": "sent", "to": "partially_paid"}, "amount_paid": {"from": 0, "to": 3570}}
    performed_by    UUID REFERENCES app_user(id),
    performed_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_tenant_time ON audit_log(tenant_id, performed_at DESC);

-- ============================================================
-- ERP INTEGRATION
-- ============================================================

CREATE TABLE erp_sync_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    direction       TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    records_synced  INTEGER NOT NULL DEFAULT 0,
    records_failed  INTEGER NOT NULL DEFAULT 0,
    details         JSONB,
    started_at      TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_erp_sync_tenant ON erp_sync_log(tenant_id, started_at DESC);
```

## Example JSONB Queries

```sql
-- ============================================================
-- EXAMPLE QUERIES DEMONSTRATING JSONB ACCESS PATTERNS
-- ============================================================

-- Find all invoices with high-risk AI payment predictions
SELECT id, invoice_number, customer_id, total, due_date,
       ai_predictions->'payment_prediction'->>'risk_tier' AS risk_tier,
       (ai_predictions->'payment_prediction'->>'probability_on_time')::NUMERIC AS prob
FROM invoice
WHERE tenant_id = 'tenant-uuid'
  AND ai_predictions @> '{"payment_prediction": {"risk_tier": "high"}}'
  AND status NOT IN ('paid', 'voided')
ORDER BY prob ASC;

-- Find customers by PEPPOL endpoint ID
SELECT id, name, identifiers->>'peppol_id' AS peppol_id
FROM customer
WHERE tenant_id = 'tenant-uuid'
  AND identifiers @> '{"peppol_id": "0088:7300010000001"}';

-- Extract German XRechnung Leitweg-ID from invoice
SELECT invoice_number, country_extensions->>'leitweg_id' AS leitweg_id
FROM invoice
WHERE tenant_id = 'tenant-uuid'
  AND country_extensions ? 'leitweg_id';

-- Find all dunning cases where AI-generated messages were sent
SELECT dc.id, dc.invoice_id, i.invoice_number, dc.customer_id
FROM dunning_case dc
JOIN invoice i ON i.id = dc.invoice_id
WHERE dc.tenant_id = 'tenant-uuid'
  AND dc.actions @> '[{"ai_generated": true}]';

-- Calculate total line items across invoices (unnesting JSONB array)
SELECT i.invoice_number,
       line->>'description' AS line_desc,
       (line->>'line_total')::NUMERIC AS line_total
FROM invoice i,
     jsonb_array_elements(i.lines) AS line
WHERE i.tenant_id = 'tenant-uuid'
  AND i.id = 'invoice-uuid';

-- Cash application match confidence histogram
SELECT
    CASE
        WHEN match_confidence >= 0.95 THEN '95-100%'
        WHEN match_confidence >= 0.85 THEN '85-95%'
        WHEN match_confidence >= 0.70 THEN '70-85%'
        ELSE 'below 70%'
    END AS confidence_band,
    COUNT(*) AS match_count,
    match_method
FROM payment_allocation
WHERE match_method = 'auto_ai'
GROUP BY 1, match_method
ORDER BY 1;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant & Identity | 2 | tenant, app_user (roles/permissions in JSONB) |
| Customer & Credit | 1 | customer (contacts, addresses, identifiers, credit history all in JSONB) |
| Invoicing | 1 | invoice (lines, delivery, country extensions, AI predictions all in JSONB) |
| Payments & Cash App | 3 | bank_statement_entry, payment, payment_allocation |
| Dunning & Collections | 1 | dunning_case (campaign config and action log in JSONB) |
| Disputes | 1 | dispute (AI classification, resolution, comments all in JSONB) |
| Analytics | 2 | ar_aging_snapshot, cash_forecast |
| Audit & Integration | 2 | audit_log, erp_sync_log |
| **Total** | **13** | Approximately 60% fewer tables than the normalized model |

---

## Key Design Decisions

1. **Invoice lines as JSONB array, not a separate table** — this is the single biggest structural difference from the normalized model. Invoice lines are always read and written together with their parent invoice; there is no use case for querying a line item independently of its invoice. Embedding them in JSONB eliminates the `invoice_line` table and all the JOIN overhead. The `jsonb_array_elements()` function handles the rare case where line-level analysis is needed.

2. **Customer contacts and addresses in JSONB** — contacts and addresses are always accessed in the context of their parent customer. Storing them as JSONB arrays eliminates two junction tables. The GIN index on `identifiers` supports fast lookup by PEPPOL ID, tax ID, DUNS number, or any other identifier.

3. **Dunning action log as append-only JSONB array** — rather than a separate `dunning_action` table, each dunning case carries its complete action history as a JSONB array. This keeps the dunning case self-contained — a single row contains the full context needed to decide the next action. Append-only semantics (never modify existing array elements, only append new ones) provide a lightweight audit trail within the JSONB structure.

4. **Country-specific extensions in a dedicated JSONB column** — the `invoice.country_extensions` column absorbs jurisdiction-specific fields (XRechnung Leitweg-ID, FatturaPA CodiceDestinatario, Australian ABN/GST) without schema changes. Adding support for a new country is a code change, not a database migration.

5. **AI predictions embedded in the invoice** — the `invoice.ai_predictions` JSONB column stores payment prediction scores, dispute risk scores, and other model outputs directly on the invoice. This eliminates a separate prediction table and ensures predictions are always loaded with the invoice (since collectors view invoices with their risk scores). The GIN index enables filtering by risk tier.

6. **Rail-specific payment details in JSONB** — ACH, SEPA, and SWIFT payments each carry different metadata (trace numbers, mandate IDs, SWIFT references). Rather than creating rail-specific tables or adding nullable columns for each rail, the `payment.rail_details` JSONB column adapts to whatever payment rail data is available.

7. **Tenant configuration as single JSONB column** — all tenant settings (dunning defaults, AI feature flags, PEPPOL configuration, credit rules, country-specific tax rules) live in `tenant.config`. This eliminates a constellation of settings tables and makes it trivial to add new configuration options without schema changes.

8. **CAMT.053 raw entry preservation** — the `bank_statement_entry.raw_entry` JSONB column preserves the full CAMT.053 entry data (including bank-specific extensions) while extracting the universally-needed fields (amount, date, debtor name, remittance reference) into relational columns for efficient querying.

9. **Dispute comments as JSONB array** — the buyer-supplier conversation thread on disputes is stored as an append-only JSONB array on the dispute itself. This keeps each dispute fully self-contained for API responses and portal rendering without requiring a JOIN to a comments table.

10. **GIN indexes for JSONB containment queries** — the `@>` (containment) operator with GIN indexes provides index-backed queries into JSONB structures. This is critical for queries like "find all invoices with high-risk predictions" or "find customer by PEPPOL ID" — they use the GIN index rather than scanning every row's JSONB payload.
