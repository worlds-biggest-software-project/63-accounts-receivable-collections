# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Accounts Receivable & Collections · Created: 2026-05-12

## Philosophy

This model combines a relational backbone for operational CRUD with a property graph layer for relationship-heavy queries. The relational tables handle day-to-day AR operations (creating invoices, recording payments, managing dunning), while a generic `graph_node` / `graph_edge` overlay captures the complex, many-to-many relationships that AR teams navigate daily: which invoices relate to which disputes, which customers share common parent companies, which payments cross-reference which bank entries, and which dunning actions led to which outcomes.

AR data is inherently relational in the graph-theory sense. A single payment may settle three invoices from two subsidiaries of the same parent company, referencing a purchase order that spans two delivery notes, with a deduction that triggers a dispute linked to a prior pricing agreement. Commercial AR platforms like HighRadius model this internally as a graph of relationships between entities (their "Autonomous Receivables" architecture traverses entity graphs to auto-classify deductions). Versapay's collaborative portal inherently models buyer-supplier relationships as a graph.

The graph layer enables queries that are expensive or impossible in pure relational models: "Show me all invoices, payments, disputes, and dunning actions for any entity connected to Customer X within 3 hops", "Find customers that share a parent company with a customer currently on credit hold", or "Trace the complete lifecycle of payment P from bank statement entry to final allocation, including any disputes it triggered." These queries would require complex multi-table JOINs or recursive CTEs in a normalized model but are simple graph traversals.

**Best for:** Deployments where understanding entity relationships is critical — multi-subsidiary customer hierarchies, complex payment-to-invoice allocation chains, dispute dependency analysis, and AI-powered conflict-of-interest or risk contagion detection.

**Trade-offs:**
- Pro: Relationship queries (paths, neighborhoods, connected components) are natural and fast
- Pro: Adding new relationship types requires no schema changes — just new edge types
- Pro: Graph traversal naturally supports customer hierarchy and corporate family analysis
- Pro: Excellent foundation for AI features like risk contagion ("if subsidiary A defaults, what's the exposure across the corporate family?")
- Pro: Dispute chain analysis and root cause tracing are straightforward graph queries
- Con: Two data models to maintain (relational + graph) with synchronization overhead
- Con: Graph queries require different tooling and developer skills
- Con: Generic node/edge tables sacrifice some type safety compared to purpose-built tables
- Con: PostgreSQL-native graph queries (recursive CTEs, ltree) are functional but less ergonomic than native graph databases
- Con: Write performance on high-edge-count graphs requires careful indexing

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 20022 / CAMT.053 | Bank statement entries are both relational records and graph nodes; edges connect bank entries to matched payments and invoices, preserving the CAMT.053 remittance chain |
| UBL 2.1 / EN 16931 | Invoice and invoice line relational tables align with UBL structure; graph edges model the UBL `OrderReference` and `DespatchDocumentReference` links |
| PEPPOL BIS Billing 3.0 | PEPPOL delivery events create graph edges between invoices and their PEPPOL transmission records |
| ISO 17442 (LEI) | Legal Entity Identifiers stored on customer nodes enable corporate family graph construction via LEI hierarchy |
| ISO 3166 / ISO 4217 | Standard codes on relational columns; graph edges connect entities to jurisdiction nodes for multi-country traversal |
| FASB ASC 606 / IFRS 15 | Revenue recognition events create graph edges between invoices and performance obligation nodes |
| D&B / Experian | Corporate family tree data from credit bureaus populates parent-subsidiary graph edges between customer nodes |

---

## Relational Layer (Operational CRUD)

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
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           TEXT NOT NULL,
    display_name    TEXT NOT NULL,
    role            TEXT NOT NULL DEFAULT 'viewer',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

-- ============================================================
-- CORE AR ENTITIES (relational, for CRUD operations)
-- ============================================================

CREATE TABLE customer (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    external_id     TEXT,
    name            TEXT NOT NULL,
    legal_name      TEXT,
    tax_id          TEXT,
    lei             TEXT,              -- ISO 17442 Legal Entity Identifier
    country_code    TEXT,
    default_currency TEXT NOT NULL DEFAULT 'USD',
    billing_email   TEXT,
    billing_address JSONB,
    peppol_endpoint_id TEXT,
    credit_limit    NUMERIC(15,2),
    credit_risk_tier TEXT DEFAULT 'medium',
    credit_hold     BOOLEAN NOT NULL DEFAULT false,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_customer_tenant ON customer(tenant_id);
CREATE INDEX idx_customer_lei ON customer(lei) WHERE lei IS NOT NULL;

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
    subtotal        NUMERIC(15,2) NOT NULL,
    tax_total       NUMERIC(15,2) NOT NULL DEFAULT 0,
    total           NUMERIC(15,2) NOT NULL,
    amount_paid     NUMERIC(15,2) NOT NULL DEFAULT 0,
    amount_due      NUMERIC(15,2) NOT NULL,
    po_number       TEXT,
    remittance_reference TEXT,
    payment_term    TEXT,
    notes           TEXT,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, invoice_number)
);
CREATE INDEX idx_invoice_tenant_status ON invoice(tenant_id, status);
CREATE INDEX idx_invoice_customer ON invoice(customer_id);
CREATE INDEX idx_invoice_due ON invoice(tenant_id, due_date);

CREATE TABLE invoice_line (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id      UUID NOT NULL REFERENCES invoice(id) ON DELETE CASCADE,
    line_number     INTEGER NOT NULL,
    description     TEXT NOT NULL,
    quantity        NUMERIC(12,4) NOT NULL DEFAULT 1,
    unit_price      NUMERIC(15,4) NOT NULL,
    line_total      NUMERIC(15,2) NOT NULL,
    tax_rate        NUMERIC(5,2) DEFAULT 0,
    tax_amount      NUMERIC(15,2) DEFAULT 0,
    product_code    TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (invoice_id, line_number)
);

CREATE TABLE payment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    payment_date    DATE NOT NULL,
    amount          NUMERIC(15,2) NOT NULL,
    currency        TEXT NOT NULL,
    payment_method  TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'received',
    reference       TEXT,
    bank_statement_entry_id UUID,
    notes           TEXT,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_payment_tenant ON payment(tenant_id);
CREATE INDEX idx_payment_customer ON payment(customer_id);

CREATE TABLE payment_allocation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_id      UUID NOT NULL REFERENCES payment(id),
    invoice_id      UUID NOT NULL REFERENCES invoice(id),
    amount          NUMERIC(15,2) NOT NULL,
    allocation_type TEXT NOT NULL DEFAULT 'payment',
    match_method    TEXT NOT NULL,
    match_confidence NUMERIC(5,4),
    allocated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_pa_payment ON payment_allocation(payment_id);
CREATE INDEX idx_pa_invoice ON payment_allocation(invoice_id);

CREATE TABLE bank_statement_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    amount          NUMERIC(15,2) NOT NULL,
    currency        TEXT NOT NULL,
    credit_debit    TEXT NOT NULL,
    booking_date    DATE NOT NULL,
    debtor_name     TEXT,
    remittance_info TEXT,
    remittance_reference TEXT,
    status          TEXT NOT NULL DEFAULT 'unmatched',
    raw_data        JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_bse_tenant ON bank_statement_entry(tenant_id, status);

CREATE TABLE dispute (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    invoice_id      UUID NOT NULL REFERENCES invoice(id),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    dispute_number  TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'open',
    category        TEXT NOT NULL,
    amount          NUMERIC(15,2) NOT NULL,
    currency        TEXT NOT NULL,
    description     TEXT,
    assigned_to     UUID REFERENCES app_user(id),
    raised_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at     TIMESTAMPTZ,
    resolution      JSONB,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, dispute_number)
);
CREATE INDEX idx_dispute_tenant ON dispute(tenant_id, status);
CREATE INDEX idx_dispute_invoice ON dispute(invoice_id);

CREATE TABLE dunning_action (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    invoice_id      UUID NOT NULL REFERENCES invoice(id),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    channel         TEXT NOT NULL,
    escalation_level TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending',
    sent_at         TIMESTAMPTZ,
    ai_generated    BOOLEAN NOT NULL DEFAULT false,
    message_subject TEXT,
    message_body    TEXT,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_dunning_invoice ON dunning_action(invoice_id);
CREATE INDEX idx_dunning_customer ON dunning_action(customer_id);

CREATE TABLE payment_prediction (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id      UUID NOT NULL REFERENCES invoice(id),
    customer_id     UUID NOT NULL REFERENCES customer(id),
    probability_on_time NUMERIC(5,4) NOT NULL,
    predicted_pay_date DATE,
    risk_tier       TEXT NOT NULL,
    model_version   TEXT NOT NULL,
    features        JSONB,
    predicted_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_prediction_invoice ON payment_prediction(invoice_id);
```

## Graph Layer

```sql
-- ============================================================
-- PROPERTY GRAPH LAYER
-- ============================================================

-- Graph nodes are lightweight references to relational entities
-- plus pure graph-only nodes (corporate groups, risk clusters)
CREATE TABLE graph_node (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    node_type       TEXT NOT NULL,
        -- Entity-backed: 'customer', 'invoice', 'payment', 'bank_entry',
        --                'dispute', 'dunning_action', 'prediction'
        -- Graph-only:    'corporate_group', 'risk_cluster', 'product_line',
        --                'sales_region', 'erp_order', 'delivery_note'
    entity_id       UUID,              -- FK to relational table (NULL for graph-only nodes)
    label           TEXT NOT NULL,     -- human-readable label for graph visualization
    properties      JSONB NOT NULL DEFAULT '{}',
        -- Denormalized properties for graph queries without joining to relational tables
        -- Customer: {"name": "Acme Corp", "country": "DE", "credit_tier": "medium", "lei": "5493001..."}
        -- Invoice:  {"number": "INV-2026-0042", "total": 7140, "currency": "EUR", "status": "sent"}
        -- Payment:  {"amount": 7140, "method": "bank_transfer", "date": "2026-06-08"}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_gn_tenant_type ON graph_node(tenant_id, node_type);
CREATE INDEX idx_gn_entity ON graph_node(entity_id) WHERE entity_id IS NOT NULL;
CREATE INDEX idx_gn_properties ON graph_node USING GIN (properties);

-- Graph edges represent typed, directed relationships between nodes
CREATE TABLE graph_edge (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    source_id       UUID NOT NULL REFERENCES graph_node(id),
    target_id       UUID NOT NULL REFERENCES graph_node(id),
    edge_type       TEXT NOT NULL,
        -- Financial:      'INVOICED_TO', 'PAID_BY', 'ALLOCATED_TO',
        --                 'MATCHED_FROM', 'CREDITED_TO'
        -- Organizational: 'SUBSIDIARY_OF', 'PARENT_OF', 'SAME_GROUP',
        --                 'CONTACT_FOR', 'MANAGED_BY'
        -- Operational:    'REFERENCES_PO', 'DELIVERED_VIA', 'GENERATED_BY',
        --                 'TRIGGERED', 'ESCALATED_TO'
        -- Dispute:        'DISPUTED', 'DEDUCTED_FROM', 'RELATED_TO',
        --                 'ROOT_CAUSE_OF'
        -- AI:             'PREDICTED_BY', 'CLASSIFIED_BY', 'AI_MATCHED'
    weight          NUMERIC(10,4),     -- optional: for weighted graph algorithms
    properties      JSONB NOT NULL DEFAULT '{}',
        -- Edge-specific data:
        -- ALLOCATED_TO:   {"amount": 7140, "method": "auto_ai", "confidence": 0.97}
        -- SUBSIDIARY_OF:  {"ownership_pct": 100, "source": "dnb", "verified_at": "2026-01-15"}
        -- DISPUTED:       {"amount": 500, "category": "pricing_error"}
        -- PREDICTED_BY:   {"probability": 0.32, "risk_tier": "high", "model": "v4.1"}
    valid_from      TIMESTAMPTZ NOT NULL DEFAULT now(),
    valid_to        TIMESTAMPTZ,       -- NULL = currently active; set to expire temporal edges
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ge_source ON graph_edge(source_id, edge_type);
CREATE INDEX idx_ge_target ON graph_edge(target_id, edge_type);
CREATE INDEX idx_ge_tenant_type ON graph_edge(tenant_id, edge_type);
CREATE INDEX idx_ge_properties ON graph_edge USING GIN (properties);
-- Temporal index for "as-of" queries
CREATE INDEX idx_ge_temporal ON graph_edge(tenant_id, valid_from, valid_to);
```

### Graph Node/Edge Lifecycle

```sql
-- ============================================================
-- TRIGGERS: Auto-create graph nodes when relational entities are created
-- ============================================================

-- Example trigger for customer creation
CREATE OR REPLACE FUNCTION sync_customer_to_graph()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO graph_node (tenant_id, node_type, entity_id, label, properties)
    VALUES (
        NEW.tenant_id,
        'customer',
        NEW.id,
        NEW.name,
        jsonb_build_object(
            'name', NEW.name,
            'country', NEW.country_code,
            'credit_tier', NEW.credit_risk_tier,
            'lei', NEW.lei,
            'credit_limit', NEW.credit_limit,
            'credit_hold', NEW.credit_hold
        )
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_customer_graph
    AFTER INSERT ON customer
    FOR EACH ROW EXECUTE FUNCTION sync_customer_to_graph();

-- Similar triggers for invoice, payment, dispute, etc.
-- Edge creation happens in application logic (e.g., when a payment is allocated,
-- create an ALLOCATED_TO edge from the payment node to the invoice node)
```

## Graph Queries

```sql
-- ============================================================
-- GRAPH QUERY: Customer corporate family and total AR exposure
-- ============================================================

-- "Show me all companies in the same corporate group as customer X
--  and their total outstanding AR"

WITH RECURSIVE corporate_family AS (
    -- Start from the target customer
    SELECT gn.id AS node_id, gn.entity_id, gn.label, 0 AS depth
    FROM graph_node gn
    WHERE gn.entity_id = 'customer-uuid-here'
      AND gn.node_type = 'customer'
      AND gn.tenant_id = 'tenant-uuid'

    UNION ALL

    -- Traverse SUBSIDIARY_OF and PARENT_OF edges in both directions
    SELECT
        CASE WHEN ge.source_id = cf.node_id THEN ge.target_id ELSE ge.source_id END,
        gn2.entity_id,
        gn2.label,
        cf.depth + 1
    FROM corporate_family cf
    JOIN graph_edge ge ON (ge.source_id = cf.node_id OR ge.target_id = cf.node_id)
        AND ge.edge_type IN ('SUBSIDIARY_OF', 'PARENT_OF', 'SAME_GROUP')
        AND ge.tenant_id = 'tenant-uuid'
        AND (ge.valid_to IS NULL OR ge.valid_to > now())  -- only active edges
    JOIN graph_node gn2 ON gn2.id = CASE WHEN ge.source_id = cf.node_id THEN ge.target_id ELSE ge.source_id END
    WHERE cf.depth < 5  -- max traversal depth
)
SELECT
    cf.label AS company_name,
    cf.depth AS hops_from_target,
    c.credit_risk_tier,
    c.credit_hold,
    COALESCE(SUM(i.amount_due), 0) AS total_outstanding,
    COUNT(i.id) FILTER (WHERE i.due_date < CURRENT_DATE) AS overdue_invoices
FROM corporate_family cf
JOIN customer c ON c.id = cf.entity_id
LEFT JOIN invoice i ON i.customer_id = c.id AND i.amount_due > 0 AND i.status NOT IN ('voided', 'written_off')
GROUP BY cf.label, cf.depth, c.credit_risk_tier, c.credit_hold
ORDER BY cf.depth, total_outstanding DESC;

-- ============================================================
-- GRAPH QUERY: Complete invoice lifecycle trace
-- ============================================================

-- "Trace everything connected to invoice INV-2026-0042:
--  payments, bank entries, disputes, dunning actions, predictions"

WITH RECURSIVE invoice_graph AS (
    SELECT gn.id AS node_id, gn.node_type, gn.entity_id, gn.label,
           gn.properties, 0 AS depth, ARRAY[gn.id] AS path
    FROM graph_node gn
    WHERE gn.entity_id = 'invoice-uuid-here'
      AND gn.node_type = 'invoice'
      AND gn.tenant_id = 'tenant-uuid'

    UNION ALL

    SELECT
        gn2.id, gn2.node_type, gn2.entity_id, gn2.label,
        gn2.properties, ig.depth + 1, ig.path || gn2.id
    FROM invoice_graph ig
    JOIN graph_edge ge ON (ge.source_id = ig.node_id OR ge.target_id = ig.node_id)
        AND ge.tenant_id = 'tenant-uuid'
    JOIN graph_node gn2 ON gn2.id = CASE WHEN ge.source_id = ig.node_id THEN ge.target_id ELSE ge.source_id END
    WHERE ig.depth < 3
      AND NOT (gn2.id = ANY(ig.path))  -- prevent cycles
)
SELECT
    node_type,
    label,
    properties,
    depth
FROM invoice_graph
ORDER BY depth, node_type;

-- ============================================================
-- GRAPH QUERY: Risk contagion analysis
-- ============================================================

-- "If customer X goes on credit hold, what's the total exposure
--  across all connected entities (subsidiaries, shared parent, etc.)?"

WITH RECURSIVE risk_network AS (
    SELECT gn.id AS node_id, gn.entity_id, gn.label,
           (gn.properties->>'credit_limit')::NUMERIC AS credit_limit,
           0 AS depth
    FROM graph_node gn
    WHERE gn.entity_id = 'customer-uuid-here'
      AND gn.node_type = 'customer'

    UNION ALL

    SELECT gn2.id, gn2.entity_id, gn2.label,
           (gn2.properties->>'credit_limit')::NUMERIC,
           rn.depth + 1
    FROM risk_network rn
    JOIN graph_edge ge ON ge.source_id = rn.node_id
        AND ge.edge_type IN ('SUBSIDIARY_OF', 'PARENT_OF', 'SAME_GROUP')
        AND (ge.valid_to IS NULL OR ge.valid_to > now())
    JOIN graph_node gn2 ON gn2.id = ge.target_id
        AND gn2.node_type = 'customer'
    WHERE rn.depth < 4
)
SELECT
    rn.label AS entity,
    rn.depth AS distance,
    rn.credit_limit,
    c.total_outstanding,
    c.total_overdue,
    c.credit_hold
FROM risk_network rn
JOIN customer c ON c.id = rn.entity_id;

-- ============================================================
-- GRAPH QUERY: Dispute pattern analysis via product lines
-- ============================================================

-- "Which product lines are generating the most disputes?
--  Trace from dispute → invoice → invoice_line → product_line"

SELECT
    gn_product.label AS product_line,
    ge_root.properties->>'category' AS dispute_category,
    COUNT(*) AS dispute_count,
    SUM((ge_root.properties->>'amount')::NUMERIC) AS total_disputed
FROM graph_edge ge_root
JOIN graph_node gn_dispute ON gn_dispute.id = ge_root.source_id
    AND gn_dispute.node_type = 'dispute'
JOIN graph_edge ge_invoice ON ge_invoice.source_id = ge_root.target_id
    AND ge_invoice.edge_type = 'CONTAINS_LINE'
JOIN graph_edge ge_product ON ge_product.source_id = ge_invoice.target_id
    AND ge_product.edge_type = 'BELONGS_TO_PRODUCT'
JOIN graph_node gn_product ON gn_product.id = ge_product.target_id
    AND gn_product.node_type = 'product_line'
WHERE ge_root.edge_type = 'DISPUTED'
  AND ge_root.tenant_id = 'tenant-uuid'
GROUP BY gn_product.label, ge_root.properties->>'category'
ORDER BY dispute_count DESC;
```

## Supporting Tables

```sql
-- ============================================================
-- ANALYTICS & CONFIGURATION
-- ============================================================

CREATE TABLE dunning_campaign (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            TEXT NOT NULL,
    steps           JSONB NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ar_aging_snapshot (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    snapshot_date   DATE NOT NULL,
    currency        TEXT NOT NULL,
    data            JSONB NOT NULL,
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, snapshot_date, currency)
);

CREATE TABLE cash_forecast (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    forecast_date   DATE NOT NULL,
    currency        TEXT NOT NULL,
    forecast_data   JSONB NOT NULL,
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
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

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    entity_type     TEXT NOT NULL,
    entity_id       UUID NOT NULL,
    action          TEXT NOT NULL,
    changes         JSONB NOT NULL,
    performed_by    UUID REFERENCES app_user(id),
    performed_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);

-- ============================================================
-- AI MODEL REGISTRY
-- ============================================================

CREATE TABLE ai_model_registry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    model_type      TEXT NOT NULL,
    model_version   TEXT NOT NULL,
    metrics         JSONB NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT false,
    model_artifact  TEXT,
    trained_at      TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, model_type, model_version)
);
```

## Graph Visualization Data API

```sql
-- ============================================================
-- GRAPH VISUALIZATION: Return data for D3/Cytoscape rendering
-- ============================================================

-- Returns nodes and edges for a customer's AR neighborhood
-- (suitable for rendering in a force-directed graph UI)

-- Nodes query
SELECT
    gn.id,
    gn.node_type AS type,
    gn.label,
    gn.properties
FROM graph_node gn
WHERE gn.tenant_id = 'tenant-uuid'
  AND (
    gn.entity_id = 'customer-uuid'
    OR gn.id IN (
        SELECT CASE WHEN ge.source_id = src.id THEN ge.target_id ELSE ge.source_id END
        FROM graph_node src
        JOIN graph_edge ge ON (ge.source_id = src.id OR ge.target_id = src.id)
        WHERE src.entity_id = 'customer-uuid'
          AND ge.tenant_id = 'tenant-uuid'
    )
  );

-- Edges query
SELECT
    ge.id,
    ge.source_id AS source,
    ge.target_id AS target,
    ge.edge_type AS type,
    ge.weight,
    ge.properties
FROM graph_edge ge
WHERE ge.tenant_id = 'tenant-uuid'
  AND (
    ge.source_id IN (SELECT id FROM graph_node WHERE entity_id = 'customer-uuid')
    OR ge.target_id IN (SELECT id FROM graph_node WHERE entity_id = 'customer-uuid')
  )
  AND (ge.valid_to IS NULL OR ge.valid_to > now());
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant & Identity | 2 | tenant, app_user |
| Core AR Entities | 8 | customer, invoice, invoice_line, payment, payment_allocation, bank_statement_entry, dispute, dunning_action |
| AI | 2 | payment_prediction, ai_model_registry |
| Graph Layer | 2 | graph_node, graph_edge (the entire graph in 2 generic tables) |
| Analytics & Config | 4 | dunning_campaign, ar_aging_snapshot, cash_forecast, erp_connection |
| Audit | 1 | audit_log |
| **Total** | **19** | Relational tables for CRUD + 2 graph tables for relationship queries |

---

## Key Design Decisions

1. **Two-table graph overlay, not a graph database** — the `graph_node` / `graph_edge` pattern implements a property graph entirely within PostgreSQL. This avoids the operational complexity of running a separate graph database (Neo4j, Amazon Neptune) while providing graph query capabilities via recursive CTEs. For teams that outgrow this, the node/edge data can be exported to a dedicated graph database with minimal transformation.

2. **Graph nodes reference relational entities via `entity_id`** — each graph node for an operational entity (customer, invoice, payment) carries an `entity_id` that references the corresponding relational table. This means the relational tables remain the system of record for CRUD operations, while the graph layer adds relationship intelligence on top. The graph is a projection, not a replacement.

3. **Graph-only nodes for non-operational concepts** — `corporate_group`, `risk_cluster`, `product_line`, and `sales_region` are pure graph nodes with no relational counterpart. They exist solely to model organizational and analytical relationships that don't need CRUD tables. For example, a `corporate_group` node connects all subsidiaries of a holding company, enabling the risk contagion query.

4. **Temporal edges via `valid_from` / `valid_to`** — relationships change over time (a subsidiary is acquired, a customer changes corporate group, a credit hold is applied and released). Temporal edge validity enables "as-of" graph queries: "What was the corporate family structure on December 31, 2025?" — useful for historical AR exposure analysis.

5. **Denormalized properties on nodes** — graph nodes carry a `properties` JSONB column with key attributes copied from the relational entity (customer name, invoice total, payment amount). This enables graph-only queries that don't need to JOIN back to relational tables for common display fields. The trade-off is that property updates must be synced (via triggers or application logic).

6. **Edge types encode relationship semantics** — rather than separate relationship tables (as in the normalized model), a single `edge_type` column differentiates `INVOICED_TO` from `PAID_BY` from `SUBSIDIARY_OF`. New relationship types are added by using a new string value — no schema changes required. The GIN index on `properties` enables filtered edge queries.

7. **Recursive CTEs for graph traversal** — PostgreSQL's `WITH RECURSIVE` provides graph traversal up to configurable depth limits. The `path` array in recursive queries prevents cycles. For most AR use cases (corporate family discovery, invoice lifecycle tracing, risk contagion), traversal depths of 3-5 hops are sufficient.

8. **Graph powers AI features** — the graph layer is particularly valuable for AI: risk contagion models can traverse corporate family edges to assess group-level exposure; dispute pattern analysis can trace from disputes through invoices to product lines to identify systemic issues; and payment prediction models can include graph-derived features (customer's parent company payment behavior, peer company risk tier) alongside traditional features.

9. **Triggers maintain graph-relational consistency** — database triggers automatically create graph nodes when relational entities are inserted. Edge creation is handled in application logic because edges often depend on business rules (e.g., an `ALLOCATED_TO` edge is created only after cash application logic runs). This hybrid approach keeps the graph reasonably fresh without complex synchronization infrastructure.

10. **Graph visualization as first-class output** — the graph structure directly feeds force-directed graph visualizations (D3.js, Cytoscape.js) in the AR dashboard. A collections manager can visually see the network around a problem customer — all connected invoices, payments, disputes, and corporate siblings — which is a capability that no open-source AR tool currently provides.
