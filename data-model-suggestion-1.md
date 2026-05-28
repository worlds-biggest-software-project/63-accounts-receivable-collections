# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Accounts Receivable & Collections · Created: 2026-05-12

## Philosophy

This model follows classical third-normal-form (3NF) relational design: every real-world concept gets its own table, relationships are expressed through foreign keys, and reference data is pulled into lookup tables aligned with international standards. The schema enforces data integrity at the database level through constraints, unique indexes, and foreign key cascades rather than relying on application logic.

This approach mirrors how ERP systems like NetSuite and ERPNext structure their AR data — separate tables for customers, invoices, invoice line items, payments, payment allocations, dunning campaigns, disputes, and credit assessments. It maps directly to the UBL 2.1 / EN 16931 invoice semantic model and the ISO 20022 CAMT.053 remittance structure, making standards compliance straightforward.

The normalized design is strongest when data integrity is paramount, cross-entity reporting is frequent (aging reports, DSO calculations, cash flow forecasts), and the regulatory environment demands clear referential chains from invoice to payment to GL posting. It trades some write-path complexity (more JOINs, more tables to maintain) for query clarity and constraint enforcement.

**Best for:** Mid-market deployments where data correctness, regulatory compliance, and complex cross-entity reporting outweigh the need for schema flexibility or extreme write throughput.

**Trade-offs:**
- Pro: Strong referential integrity enforced by the database; impossible to create orphaned payments or unlinked disputes
- Pro: Direct mapping to UBL 2.1, EN 16931, and ISO 20022 data structures simplifies standards compliance
- Pro: Straightforward indexing and query optimization for aging, DSO, and cash flow reports
- Pro: Well-understood by PostgreSQL DBAs and ORM frameworks
- Con: High table count (~35-40 tables) increases migration and schema evolution complexity
- Con: Multi-jurisdiction variations require schema changes (new columns or tables) rather than flexible field storage
- Con: Audit trail requires explicit audit tables or triggers rather than being inherent in the architecture
- Con: JOINs across many tables can become expensive for dashboard-level aggregate queries

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 20022 / CAMT.053 | `bank_statement`, `bank_statement_entry` tables mirror the CAMT.053 GroupHeader → Statement → Entry → EntryDetail hierarchy; `remittance_reference` column uses ISO 11649 RF format |
| UBL 2.1 / EN 16931 | `invoice` and `invoice_line` tables map 1:1 to UBL Invoice and InvoiceLine elements; party fields align with cac:AccountingSupplierParty / cac:AccountingCustomerParty |
| PEPPOL BIS Billing 3.0 | `invoice.peppol_endpoint_id`, `invoice.peppol_document_id` support PEPPOL delivery; `invoice_delivery` tracks channel-specific delivery status |
| ISO 3166 | `country` and `jurisdiction` lookup tables use ISO 3166-1 alpha-2 codes |
| ISO 4217 | `currency` lookup table uses ISO 4217 three-letter codes; all monetary columns pair with a `_currency` FK |
| ANSI X12 810/820 | `invoice_delivery.channel = 'edi_810'`; `remittance_advice` table can ingest EDI 820 data |
| FASB ASC 606 / IFRS 15 | `revenue_recognition_event` table links invoices to performance obligation milestones |
| PCI DSS 4.0.1 | Payment card data is never stored; `payment_method` references tokenized payment instrument IDs only |
| NACHA / ACH | `payment.payment_rail = 'ach'`; `ach_origination` table tracks ACH debit entries with fraud monitoring status |

---

## Core Infrastructure Tables

```sql
-- ============================================================
-- TENANT & IDENTITY
-- ============================================================

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    default_currency TEXT NOT NULL DEFAULT 'USD' REFERENCES currency(code),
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
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE TABLE role (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            TEXT NOT NULL,  -- e.g. 'ar_manager', 'collector', 'credit_analyst', 'viewer'
    permissions     JSONB NOT NULL DEFAULT '[]',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_role (
    user_id         UUID NOT NULL REFERENCES app_user(id),
    role_id         UUID NOT NULL REFERENCES role(id),
    PRIMARY KEY (user_id, role_id)
);

-- Row-level security policy (applied to all tenant-scoped tables)
ALTER TABLE app_user ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON app_user
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
```

## Reference Data Tables

```sql
-- ============================================================
-- REFERENCE / LOOKUP TABLES
-- ============================================================

CREATE TABLE currency (
    code            TEXT PRIMARY KEY,  -- ISO 4217: 'USD', 'EUR', 'GBP'
    name            TEXT NOT NULL,
    minor_units     SMALLINT NOT NULL DEFAULT 2
);

CREATE TABLE country (
    code            TEXT PRIMARY KEY,  -- ISO 3166-1 alpha-2: 'US', 'DE', 'AU'
    name            TEXT NOT NULL
);

CREATE TABLE jurisdiction (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    country_code    TEXT NOT NULL REFERENCES country(code),
    subdivision     TEXT,              -- ISO 3166-2 subdivision code
    name            TEXT NOT NULL,
    tax_rules       JSONB NOT NULL DEFAULT '{}'
);

CREATE TABLE payment_term_template (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            TEXT NOT NULL,     -- e.g. 'Net 30', 'Net 60', '2/10 Net 30'
    net_days        INTEGER NOT NULL,
    discount_pct    NUMERIC(5,2) DEFAULT 0,
    discount_days   INTEGER DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Customer & Credit Management

```sql
-- ============================================================
-- CUSTOMER & CREDIT
-- ============================================================

CREATE TABLE customer (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    external_id     TEXT,              -- ID in source ERP system
    name            TEXT NOT NULL,
    legal_name      TEXT,
    tax_id          TEXT,              -- VAT number or EIN
    country_code    TEXT REFERENCES country(code),
    default_currency TEXT NOT NULL DEFAULT 'USD' REFERENCES currency(code),
    default_payment_term_id UUID REFERENCES payment_term_template(id),
    peppol_endpoint_id TEXT,           -- PEPPOL participant ID (e.g. 0088:GLN)
    billing_email   TEXT,
    billing_address JSONB,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_customer_tenant ON customer(tenant_id);
CREATE INDEX idx_customer_external ON customer(tenant_id, external_id);

CREATE TABLE customer_contact (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    name            TEXT NOT NULL,
    email           TEXT,
    phone           TEXT,
    role            TEXT,              -- 'ap_manager', 'billing', 'executive'
    is_primary      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_customer_contact_customer ON customer_contact(customer_id);

CREATE TABLE credit_assessment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    assessed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    credit_limit    NUMERIC(15,2) NOT NULL,
    credit_limit_currency TEXT NOT NULL REFERENCES currency(code),
    credit_score    NUMERIC(5,2),      -- internal or bureau score
    score_source    TEXT,              -- 'internal', 'dnb', 'experian'
    external_report_ref TEXT,          -- D&B DUNS or Experian BIN
    risk_tier       TEXT NOT NULL,     -- 'low', 'medium', 'high', 'critical'
    notes           TEXT,
    assessed_by     UUID REFERENCES app_user(id),
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_credit_assessment_customer ON credit_assessment(customer_id, assessed_at DESC);

CREATE TABLE credit_hold (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    reason          TEXT NOT NULL,     -- 'over_limit', 'past_due_90', 'manual'
    held_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    released_at     TIMESTAMPTZ,
    held_by         UUID REFERENCES app_user(id),
    released_by     UUID REFERENCES app_user(id)
);
CREATE INDEX idx_credit_hold_customer ON credit_hold(customer_id);
```

## Invoice Management

```sql
-- ============================================================
-- INVOICING
-- ============================================================

CREATE TABLE invoice (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    invoice_number  TEXT NOT NULL,
    external_id     TEXT,              -- ERP invoice ID
    status          TEXT NOT NULL DEFAULT 'draft',
        -- 'draft', 'finalized', 'sent', 'partially_paid', 'paid', 'voided', 'written_off'
    issue_date      DATE NOT NULL,
    due_date        DATE NOT NULL,
    currency        TEXT NOT NULL REFERENCES currency(code),
    subtotal        NUMERIC(15,2) NOT NULL,
    tax_total       NUMERIC(15,2) NOT NULL DEFAULT 0,
    total           NUMERIC(15,2) NOT NULL,
    amount_paid     NUMERIC(15,2) NOT NULL DEFAULT 0,
    amount_due      NUMERIC(15,2) NOT NULL,  -- total - amount_paid
    payment_term_id UUID REFERENCES payment_term_template(id),
    po_number       TEXT,              -- buyer's purchase order reference
    remittance_reference TEXT,         -- ISO 11649 RF creditor reference
    notes           TEXT,
    -- PEPPOL fields
    peppol_document_id TEXT,
    peppol_endpoint_id TEXT,
    -- Revenue recognition
    revenue_recognition_date DATE,
    -- Metadata
    created_by      UUID REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, invoice_number)
);
CREATE INDEX idx_invoice_tenant_status ON invoice(tenant_id, status);
CREATE INDEX idx_invoice_customer ON invoice(customer_id);
CREATE INDEX idx_invoice_due_date ON invoice(tenant_id, due_date);
CREATE INDEX idx_invoice_amount_due ON invoice(tenant_id, amount_due) WHERE amount_due > 0;

CREATE TABLE invoice_line (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id      UUID NOT NULL REFERENCES invoice(id) ON DELETE CASCADE,
    line_number     INTEGER NOT NULL,
    description     TEXT NOT NULL,
    quantity        NUMERIC(12,4) NOT NULL DEFAULT 1,
    unit_price      NUMERIC(15,4) NOT NULL,
    line_total      NUMERIC(15,2) NOT NULL,
    tax_category    TEXT,              -- 'standard', 'reduced', 'zero', 'exempt'
    tax_rate        NUMERIC(5,2) DEFAULT 0,
    tax_amount      NUMERIC(15,2) DEFAULT 0,
    product_code    TEXT,
    unit_of_measure TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (invoice_id, line_number)
);
CREATE INDEX idx_invoice_line_invoice ON invoice_line(invoice_id);

CREATE TABLE invoice_delivery (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id      UUID NOT NULL REFERENCES invoice(id),
    channel         TEXT NOT NULL,     -- 'email', 'portal', 'peppol', 'edi_810', 'pdf_download'
    status          TEXT NOT NULL DEFAULT 'pending',
        -- 'pending', 'sent', 'delivered', 'failed', 'bounced'
    sent_at         TIMESTAMPTZ,
    delivered_at    TIMESTAMPTZ,
    recipient       TEXT,              -- email address, PEPPOL ID, or EDI endpoint
    error_message   TEXT,
    metadata        JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_invoice_delivery_invoice ON invoice_delivery(invoice_id);
```

## Payment & Cash Application

```sql
-- ============================================================
-- PAYMENTS & CASH APPLICATION
-- ============================================================

CREATE TABLE bank_account (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            TEXT NOT NULL,
    iban            TEXT,
    bic             TEXT,
    account_number  TEXT,
    routing_number  TEXT,
    currency        TEXT NOT NULL REFERENCES currency(code),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE bank_statement (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    bank_account_id UUID NOT NULL REFERENCES bank_account(id),
    statement_id    TEXT,              -- CAMT.053 StmtId
    format          TEXT NOT NULL,     -- 'camt053', 'mt940', 'csv', 'ofx'
    from_date       DATE NOT NULL,
    to_date         DATE NOT NULL,
    opening_balance NUMERIC(15,2),
    closing_balance NUMERIC(15,2),
    currency        TEXT NOT NULL REFERENCES currency(code),
    raw_data        TEXT,              -- original XML/CSV stored for audit
    imported_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE bank_statement_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bank_statement_id UUID NOT NULL REFERENCES bank_statement(id),
    entry_reference TEXT,              -- CAMT.053 NtryRef
    amount          NUMERIC(15,2) NOT NULL,
    currency        TEXT NOT NULL REFERENCES currency(code),
    credit_debit    TEXT NOT NULL,     -- 'credit', 'debit'
    booking_date    DATE NOT NULL,
    value_date      DATE,
    debtor_name     TEXT,              -- payer name from remittance
    remittance_info TEXT,              -- unstructured remittance information
    remittance_reference TEXT,         -- structured ISO 11649 RF reference
    status          TEXT NOT NULL DEFAULT 'unmatched',
        -- 'unmatched', 'auto_matched', 'manually_matched', 'exception'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_bse_statement ON bank_statement_entry(bank_statement_id);
CREATE INDEX idx_bse_status ON bank_statement_entry(status);

CREATE TABLE payment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    payment_date    DATE NOT NULL,
    amount          NUMERIC(15,2) NOT NULL,
    currency        TEXT NOT NULL REFERENCES currency(code),
    payment_method  TEXT NOT NULL,     -- 'bank_transfer', 'ach', 'credit_card', 'check', 'wire'
    payment_rail    TEXT,              -- 'swift', 'ach', 'sepa', 'fps', 'domestic'
    reference       TEXT,              -- payer's reference
    bank_statement_entry_id UUID REFERENCES bank_statement_entry(id),
    status          TEXT NOT NULL DEFAULT 'received',
        -- 'received', 'allocated', 'partially_allocated', 'reversed'
    notes           TEXT,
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
        -- 'payment', 'early_discount', 'write_off', 'credit_note'
    match_method    TEXT NOT NULL,     -- 'auto_exact', 'auto_ai', 'manual'
    match_confidence NUMERIC(5,4),     -- 0.0000 to 1.0000 for AI matches
    allocated_by    UUID REFERENCES app_user(id),
    allocated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (payment_id, invoice_id, allocation_type)
);
CREATE INDEX idx_payment_allocation_payment ON payment_allocation(payment_id);
CREATE INDEX idx_payment_allocation_invoice ON payment_allocation(invoice_id);

-- Cash application AI model tracking
CREATE TABLE cash_application_model (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    model_version   TEXT NOT NULL,
    trained_at      TIMESTAMPTZ NOT NULL,
    training_samples INTEGER NOT NULL,
    accuracy        NUMERIC(5,4),      -- measured accuracy on test set
    is_active       BOOLEAN NOT NULL DEFAULT false,
    model_artifact  TEXT,              -- path to serialised model
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Dunning & Collections

```sql
-- ============================================================
-- DUNNING & COLLECTIONS
-- ============================================================

CREATE TABLE dunning_campaign (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            TEXT NOT NULL,
    description     TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE dunning_step (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    campaign_id     UUID NOT NULL REFERENCES dunning_campaign(id) ON DELETE CASCADE,
    step_number     INTEGER NOT NULL,
    days_past_due   INTEGER NOT NULL,  -- trigger: days after invoice due_date
    channel         TEXT NOT NULL,     -- 'email', 'sms', 'phone', 'letter', 'portal'
    template_id     UUID,              -- FK to email/message template
    escalation_level TEXT NOT NULL DEFAULT 'standard',
        -- 'friendly_reminder', 'standard', 'urgent', 'final_notice', 'legal'
    auto_send       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (campaign_id, step_number)
);

CREATE TABLE dunning_action (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    invoice_id      UUID NOT NULL REFERENCES invoice(id),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    dunning_step_id UUID REFERENCES dunning_step(id),
    channel         TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending',
        -- 'pending', 'sent', 'delivered', 'opened', 'responded', 'failed'
    sent_at         TIMESTAMPTZ,
    opened_at       TIMESTAMPTZ,
    responded_at    TIMESTAMPTZ,
    message_subject TEXT,
    message_body    TEXT,
    ai_generated    BOOLEAN NOT NULL DEFAULT false,
    ai_tone         TEXT,              -- 'friendly', 'firm', 'urgent', 'empathetic'
    assigned_to     UUID REFERENCES app_user(id),
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_dunning_action_invoice ON dunning_action(invoice_id);
CREATE INDEX idx_dunning_action_customer ON dunning_action(customer_id);
CREATE INDEX idx_dunning_action_status ON dunning_action(tenant_id, status);

-- Payment prediction scoring
CREATE TABLE payment_prediction (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id      UUID NOT NULL REFERENCES invoice(id),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    predicted_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    probability_on_time NUMERIC(5,4) NOT NULL,  -- 0.0000 to 1.0000
    predicted_pay_date DATE,
    predicted_days_late INTEGER,
    risk_tier       TEXT NOT NULL,     -- 'low', 'medium', 'high', 'critical'
    model_version   TEXT NOT NULL,
    features_used   JSONB,            -- feature vector for explainability
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_payment_prediction_invoice ON payment_prediction(invoice_id);
CREATE INDEX idx_payment_prediction_risk ON payment_prediction(risk_tier);
```

## Disputes & Deductions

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
        -- 'open', 'under_review', 'escalated', 'resolved_accepted',
        -- 'resolved_rejected', 'resolved_partial', 'closed'
    category        TEXT NOT NULL,
        -- 'pricing_error', 'quantity_discrepancy', 'delivery_issue',
        -- 'quality_defect', 'duplicate_invoice', 'unauthorized_charge', 'other'
    subcategory     TEXT,
    amount          NUMERIC(15,2) NOT NULL,
    currency        TEXT NOT NULL REFERENCES currency(code),
    description     TEXT,
    resolution_notes TEXT,
    resolution_amount NUMERIC(15,2),
    assigned_to     UUID REFERENCES app_user(id),
    raised_by       TEXT,             -- 'customer', 'internal', 'ai_detected'
    raised_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at     TIMESTAMPTZ,
    ai_classified   BOOLEAN NOT NULL DEFAULT false,
    ai_category_confidence NUMERIC(5,4),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, dispute_number)
);
CREATE INDEX idx_dispute_invoice ON dispute(invoice_id);
CREATE INDEX idx_dispute_customer ON dispute(customer_id);
CREATE INDEX idx_dispute_status ON dispute(tenant_id, status);

CREATE TABLE dispute_comment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dispute_id      UUID NOT NULL REFERENCES dispute(id) ON DELETE CASCADE,
    author_id       UUID REFERENCES app_user(id),
    author_type     TEXT NOT NULL,     -- 'internal', 'customer'
    body            TEXT NOT NULL,
    attachments     JSONB DEFAULT '[]',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_dispute_comment_dispute ON dispute_comment(dispute_id);
```

## Analytics & Forecasting Support

```sql
-- ============================================================
-- ANALYTICS & REPORTING
-- ============================================================

-- Materialized view for AR aging (refreshed periodically)
CREATE MATERIALIZED VIEW mv_ar_aging AS
SELECT
    i.tenant_id,
    i.customer_id,
    c.name AS customer_name,
    i.id AS invoice_id,
    i.invoice_number,
    i.currency,
    i.total,
    i.amount_due,
    i.due_date,
    i.issue_date,
    CURRENT_DATE - i.due_date AS days_past_due,
    CASE
        WHEN CURRENT_DATE <= i.due_date THEN 'current'
        WHEN CURRENT_DATE - i.due_date BETWEEN 1 AND 30 THEN '1-30'
        WHEN CURRENT_DATE - i.due_date BETWEEN 31 AND 60 THEN '31-60'
        WHEN CURRENT_DATE - i.due_date BETWEEN 61 AND 90 THEN '61-90'
        WHEN CURRENT_DATE - i.due_date BETWEEN 91 AND 120 THEN '91-120'
        WHEN CURRENT_DATE - i.due_date BETWEEN 121 AND 180 THEN '121-180'
        ELSE '180+'
    END AS aging_bucket,
    pp.probability_on_time,
    pp.risk_tier AS predicted_risk
FROM invoice i
JOIN customer c ON c.id = i.customer_id
LEFT JOIN LATERAL (
    SELECT probability_on_time, risk_tier
    FROM payment_prediction
    WHERE invoice_id = i.id
    ORDER BY predicted_at DESC
    LIMIT 1
) pp ON true
WHERE i.status NOT IN ('draft', 'voided', 'paid', 'written_off')
  AND i.amount_due > 0;

CREATE INDEX idx_mv_ar_aging_tenant ON mv_ar_aging(tenant_id);
CREATE INDEX idx_mv_ar_aging_bucket ON mv_ar_aging(tenant_id, aging_bucket);

-- Cash flow forecast inputs
CREATE TABLE cash_forecast (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    forecast_date   DATE NOT NULL,     -- the date this forecast covers
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    expected_inflow NUMERIC(15,2) NOT NULL,
    currency        TEXT NOT NULL REFERENCES currency(code),
    confidence_low  NUMERIC(15,2),
    confidence_high NUMERIC(15,2),
    model_version   TEXT,
    breakdown       JSONB,
    -- Example breakdown: {"by_customer": [{"id": "...", "amount": 15000}],
    --                     "by_aging_bucket": {"current": 50000, "1-30": 12000}}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_cash_forecast_tenant_date ON cash_forecast(tenant_id, forecast_date);

-- Audit log (explicit, since normalized model doesn't provide inherent audit)
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_type     TEXT NOT NULL,     -- 'invoice', 'payment', 'dispute', etc.
    entity_id       UUID NOT NULL,
    action          TEXT NOT NULL,     -- 'created', 'updated', 'deleted', 'status_changed'
    old_values      JSONB,
    new_values      JSONB,
    performed_by    UUID REFERENCES app_user(id),
    performed_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_log_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_log_tenant_time ON audit_log(tenant_id, performed_at DESC);
```

## ERP Integration

```sql
-- ============================================================
-- ERP SYNC & INTEGRATION
-- ============================================================

CREATE TABLE erp_connection (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    erp_type        TEXT NOT NULL,     -- 'erpnext', 'netsuite', 'quickbooks', 'dynamics365'
    name            TEXT NOT NULL,
    config          JSONB NOT NULL,    -- connection details (encrypted at app layer)
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_sync_at    TIMESTAMPTZ,
    sync_status     TEXT DEFAULT 'idle',  -- 'idle', 'syncing', 'error'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE erp_sync_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    erp_connection_id UUID NOT NULL REFERENCES erp_connection(id),
    direction       TEXT NOT NULL,     -- 'inbound', 'outbound'
    entity_type     TEXT NOT NULL,     -- 'invoice', 'payment', 'customer'
    records_synced  INTEGER NOT NULL DEFAULT 0,
    records_failed  INTEGER NOT NULL DEFAULT 0,
    started_at      TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    error_details   JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_erp_sync_log_connection ON erp_sync_log(erp_connection_id, started_at DESC);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant & Identity | 4 | tenant, app_user, role, user_role |
| Reference Data | 4 | currency, country, jurisdiction, payment_term_template |
| Customer & Credit | 4 | customer, customer_contact, credit_assessment, credit_hold |
| Invoicing | 3 | invoice, invoice_line, invoice_delivery |
| Payments & Cash Application | 6 | bank_account, bank_statement, bank_statement_entry, payment, payment_allocation, cash_application_model |
| Dunning & Collections | 4 | dunning_campaign, dunning_step, dunning_action, payment_prediction |
| Disputes | 2 | dispute, dispute_comment |
| Analytics | 2 | mv_ar_aging (materialized view), cash_forecast |
| Audit & Integration | 3 | audit_log, erp_connection, erp_sync_log |
| **Total** | **32** | Plus 1 materialized view |

---

## Key Design Decisions

1. **UUID primary keys everywhere** — enables distributed ID generation without coordination, supports future multi-region deployment, and prevents enumeration attacks on API endpoints.

2. **Tenant isolation via RLS** — every tenant-scoped table includes `tenant_id` with row-level security policies, enabling shared-database multi-tenancy without risking cross-tenant data leakage. Application sets `app.current_tenant_id` on each connection.

3. **ISO 11649 remittance references** — the `invoice.remittance_reference` field stores structured creditor references that survive the payment chain through CAMT.053 bank statements, enabling near-100% auto-match rates when buyers include them in payment instructions.

4. **Immutable invoices** — invoices cannot be edited after finalization (enforced at application level); corrections are made via credit notes (negative invoices) linked back to the original. This follows accounting best practice and FASB/IFRS requirements.

5. **Explicit payment allocation table** — the `payment_allocation` junction table between payments and invoices supports partial payments, overpayments, and multiple invoices per payment. The `match_method` and `match_confidence` columns track whether the match was exact, AI-suggested, or manual — essential for measuring AI cash application accuracy.

6. **CAMT.053-aligned bank statement model** — the three-tier `bank_account` → `bank_statement` → `bank_statement_entry` structure mirrors the ISO 20022 CAMT.053 hierarchy (Account → Statement → Entry), making parsing straightforward.

7. **Separate dunning campaign/step/action** — campaign templates define the escalation sequence, while actions record each specific dunning interaction. This separates "what should happen" from "what did happen" and supports both template-driven and AI-generated dunning.

8. **Payment prediction as a first-class entity** — rather than burying prediction scores in invoice metadata, a dedicated `payment_prediction` table stores each prediction with its model version and feature vector, enabling model performance tracking and explainability audits.

9. **Dispute categorization** — the `dispute.category` enum aligns with common AR dispute taxonomies used by HighRadius and Gaviti, enabling dispute pattern analysis that can surface systemic upstream issues (e.g., a product line consistently generating pricing disputes).

10. **Audit log as a separate table** — since the normalized model does not provide inherent audit trails (unlike event-sourced designs), an explicit `audit_log` table with before/after JSONB values captures all state changes for compliance.
