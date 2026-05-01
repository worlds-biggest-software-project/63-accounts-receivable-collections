# Accounts Receivable & Collections — Feature & Functionality Survey

> Candidate #63 · Researched: 2026-05-01

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| HighRadius | Enterprise AR automation (Gartner MQ Leader) | Commercial SaaS | https://www.highradius.com |
| Billtrust | Mid-market AR automation: invoicing to cash | Commercial SaaS | https://www.billtrust.com |
| Versapay | Collaborative AR with buyer-supplier portal | Commercial SaaS | https://www.versapay.com |
| Tesorio | AI cash flow forecasting and AR (NetSuite-native) | Commercial SaaS | https://www.tesorio.com |
| Gaviti | AI-driven collections and credit management | Commercial SaaS | https://gaviti.com |
| Esker | Order-to-cash and procure-to-pay automation suite | Commercial SaaS | https://www.esker.com |
| ERPNext / Frappe | Open-source ERP with AR and invoicing modules | Open Source — GPL-3.0 | https://erpnext.com |
| Odoo Invoicing | AR invoicing and payment follow-up | Open Source (Community) LGPL-3.0 / Commercial | https://www.odoo.com |

## Feature Analysis by Solution

### HighRadius

**Core features**
- AI-powered cash application: 90%+ auto-match rate for inbound payments to open invoices
- Agentic AI for autonomous remittance retrieval from email attachments, PDFs, and customer portals
- Predictive collections: AI identifies delinquency risk weeks before due date using customer behavioural patterns
- Automated dunning with configurable escalation paths
- Deduction management: dispute triage, root cause classification, and resolution workflow
- e-Invoicing with PEPPOL support for EU delivery
- End-to-end invoice-to-cash platform: e-invoicing → cash application → collections → deductions

**Differentiating features**
- Gartner Magic Quadrant Leader for AR automation three consecutive years (2023–2026)
- Agentic AI that reasons across unstructured data (messy emails, portal logins) to extract remittance — beyond rules-based RPA
- 20% DSO reduction and 30% productivity improvement cited in customer case studies
- Full suite: single platform covers all AR sub-processes without third-party integrations between modules
- HighRadius AR, AP, and Treasury modules share a data model, enabling working capital optimisation across functions

**UX patterns**
- Collections workspace: prioritised worklist of accounts ranked by AI delinquency score
- Payment portal for customers to view invoices, submit remittances, and dispute line items
- Exception management queue for AI-flagged cash application mismatches
- Executive dashboard: DSO trend, cash forecast, AR aging by risk tier

**Integration points**
- Deep ERP integrations: SAP, Oracle, Microsoft Dynamics 365, NetSuite
- Bank connectivity via SWIFT MT940/MT942 and CAMT.053 bank statement feeds
- PEPPOL for e-invoice delivery to EU buyers
- Credit bureau integrations: Dun & Bradstreet and Experian B2B for customer credit scoring

**Known gaps**
- Enterprise-only pricing; cost-prohibitive for companies below $100M revenue
- Implementation complexity: large deployments run 6–18 months
- Overdependence on HighRadius ecosystem; switching costs are very high after data and model history accumulate

**Licence / IP notes**
- Fully commercial. Valued at $3.1B+ (PitchBook 2026). Agentic AI architecture and predictive scoring models are proprietary trade secrets. No source access.

---

### Billtrust

**Core features**
- Electronic invoicing via email, EDI, and customer-preferred formats
- Business Payments Network (BPN): electronic payment acceptance from buyer ERP systems
- AI-assisted cash application with automated remittance capture
- Collections management with configurable dunning workflows
- Customer payment portal with self-service invoice access and payment
- Credit management with customer risk scoring

**Differentiating features**
- Business Payments Network provides buyer-side ERP connectivity for straight-through payment reconciliation
- Mid-market fit: feature depth is appropriate for $50M–$500M revenue without enterprise implementation overhead
- Invoice delivery flexibility: adapts to buyer's preferred format (PDF, EDI 810, PEPPOL, portal upload)

**UX patterns**
- AR specialist dashboard with aging and collection activity queue
- Customer portal with invoice search, dispute flagging, and partial payment support
- Automated email dunning with configurable escalation schedules

**Integration points**
- NetSuite, QuickBooks, SAP, and Dynamics 365 ERP connectors
- ACH, credit card, and wire payment acceptance
- EDI X12 810 and 820 (invoice and payment advice) for US supply chains
- PEPPOL for European invoice delivery

**Known gaps**
- Cash application AI less mature than HighRadius; higher exception rates on complex remittances
- Billtrust was taken private by GS Capital Partners (2023); strategic direction under PE ownership creates uncertainty
- Collections intelligence is less predictive than Gaviti or HighRadius

**Licence / IP notes**
- Fully commercial. Taken private 2023. No source access.

---

### Versapay

**Core features**
- Collaborative AR portal: buyers can view invoices, raise disputes, submit partial payments, and exchange documents with the supplier AR team
- Dispute and deduction management workflow with task assignment and resolution tracking
- AI-enabled cash application with automated remittance matching
- Collections automation with segmented dunning based on customer risk
- Cash flow forecasting from AR aging data
- Customer payment behavior analytics

**Differentiating features**
- Best-in-class buyer-supplier collaboration portal: disputes and communications happen in a shared workspace rather than email threads
- Preemptive collections segmentation: AI segments high-risk and low-risk customers before due date, enabling proactive outreach rather than reactive dunning
- Customisable dunning workflows based on urgency, risk tier, and customer relationship value

**UX patterns**
- Shared invoice workspace where both AR team and buyer can see invoice status and messages
- Risk-stratified collections worklist with recommended next action per account
- Dashboard with collection effectiveness index, DSO trend, and dispute aging

**Integration points**
- Oracle, SAP, NetSuite, Dynamics 365, and QuickBooks ERP connectors
- ACH, credit card, and virtual card payment acceptance
- PEPPOL for EU invoice delivery

**Known gaps**
- Cash application AI less mature than HighRadius for complex, unstructured remittances
- Pricing starts at $5,000/month, limiting accessibility for companies below $10M revenue
- Less depth in deduction management compared to HighRadius

**Licence / IP notes**
- Fully commercial SaaS. No source access.

---

### Tesorio

**Core features**
- AI-powered cash flow forecasting: predicts cash inflows by invoice, customer, and time horizon
- Predictive payment scoring: ML model assigns probability of on-time payment to each open invoice
- Collections automation with AI-prioritised worklist and automated email outreach
- NetSuite-native architecture with deep bidirectional sync
- AR aging analytics with cohort analysis by customer segment

**Differentiating features**
- Best predictive cash flow analytics in the category: ML forecasting cited as best-in-class for NetSuite-based companies
- Invoice-level payment probability scoring is the most granular predictive collections capability in the mid-market
- Built for finance operators: no-code workflow configuration without IT involvement

**UX patterns**
- Cash flow forecast view with adjustable time horizons and scenario comparison
- Collections task queue ranked by predicted payment risk score
- Inline email composition with AI-suggested message templates based on customer relationship history

**Integration points**
- NetSuite as primary ERP integration (deepest compatibility)
- Salesforce CRM for customer context in collections communications
- Bank feed connectivity for cash position updates
- Limited connectors outside the NetSuite ecosystem

**Known gaps**
- Narrow ERP compatibility: best for NetSuite; significantly less effective with SAP, Oracle, or Dynamics
- No e-invoicing or buyer payment portal; focused on analytics and collections workflow
- $15,000–$24,000/year entry price is significant for small companies

**Licence / IP notes**
- Fully commercial SaaS. No source access.

---

### Gaviti

**Core features**
- Modular AR platform: credit management, dunning, dispute management, cash application, and payment portal are independently selectable
- AI-powered predictive analytics: customer payment behaviour scoring for collections prioritisation
- Credit risk monitoring: continuous assessment of customer credit health with limit recommendations
- AI-enhanced dunning: optimises email content, timing, and channel based on customer response patterns
- Cash application with automated invoice-to-payment matching
- Collections analytics: DSO trends, team performance metrics, and dunning effectiveness reporting

**Differentiating features**
- Modular architecture: companies buy only the AR sub-processes they need rather than a full platform
- Credit limit recommendation engine: AI suggests credit limit adjustments based on payment history and external credit data
- Dunning optimisation at the communication level: AI adjusts message tone, subject line, and timing per customer — beyond template selection
- Suitable for both mid-market and large enterprises due to modular scalability

**UX patterns**
- Collections dashboard with prioritised account list and suggested next action
- Email personalisation interface with AI-drafted message variants
- Credit management view with customer payment history and recommended credit limit

**Integration points**
- NetSuite, QuickBooks, Xero, Sage, and SAP connectors
- Stripe, PayPal, and ACH payment acceptance
- Dun & Bradstreet and Experian B2B credit data integration

**Known gaps**
- Less breadth in invoicing and e-invoicing compared to HighRadius or Billtrust
- Smaller customer base and fewer enterprise reference accounts than HighRadius
- Cash application AI accuracy on unstructured remittances not independently benchmarked

**Licence / IP notes**
- Fully commercial SaaS. No source access.

---

### Esker

**Core features**
- Order-to-cash (O2C) full suite: order management, invoicing, cash application, collections
- AI-based order capture from unstructured customer orders (email, fax, EDI)
- e-Invoicing with PEPPOL and global compliance coverage
- Collections and dunning workflow management
- Procure-to-pay (P2P) suite on the AP side, enabling single-vendor O2C + P2P

**Differentiating features**
- Full order-to-cash coverage including order management, which HighRadius and Billtrust do not include
- Strong European presence with deep PEPPOL and VAT compliance for EU markets
- Single vendor for both O2C and P2P eliminates point-solution integration tax

**UX patterns**
- Order management queue with AI classification of order type and urgency
- Collections dashboard with configurable dunning campaign management
- Supplier and customer portals for self-service document exchange

**Integration points**
- SAP, Oracle, and Dynamics 365 ERP integrations
- PEPPOL for European e-invoicing compliance
- EDI X12 for US supply chain integration

**Known gaps**
- Generalist positioning dilutes AR depth compared to specialists like HighRadius or Gaviti
- Collections AI less sophisticated than Gaviti's predictive scoring
- Cash application automation less mature than HighRadius

**Licence / IP notes**
- Fully commercial. French-headquartered public company. No source access.

---

### ERPNext / Frappe

**Core features**
- Sales invoicing with payment terms and dunning reminder triggers
- Customer credit limit management
- Basic payment reconciliation: matching incoming payments to open invoices
- Accounts receivable aging report
- Multi-currency AR with exchange rate management
- All features in open-source core; no paid tier required

**Differentiating features**
- 100% open-source GPL-3.0; unlimited users with self-hosted deployment
- Full ERP context: AR is integrated with sales orders, delivery notes, and inventory natively
- No per-user or per-invoice fees; total cost is infrastructure only

**UX patterns**
- Form-based invoice creation and status tracking
- Bulk payment entry via journal vouchers
- AR aging report with drill-down to individual invoices

**Integration points**
- REST API for all documents and reports
- Email-based dunning reminder system (configurable templates)
- Payment gateway plugins (Stripe, Razorpay, PayPal) via community apps

**Known gaps**
- No AI-driven collections intelligence or predictive payment scoring
- Dunning is template-driven with fixed schedules; no adaptive personalisation
- No automated cash application; payment matching is manual
- No buyer payment portal; no e-invoicing (PEPPOL)
- No deduction management or dispute tracking

**Licence / IP notes**
- GPL-3.0. All source code freely available. Any distributed derivative must also be GPL-3.0. No patent concerns identified. Safe for commercial self-hosted deployment.

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Electronic invoice generation and delivery (email, PDF, EDI, and portal)
- Payment portal for customers to view invoices and submit payment
- AR aging report with drill-down to invoice and customer level
- Basic dunning: automated email reminders on configurable schedules
- Cash application: matching incoming payments to open invoices
- Customer credit limit management with configurable hold triggers
- ERP synchronisation for AR transaction posting
- Multi-currency AR with exchange rate support

### Differentiating Features
- Predictive payment scoring: ML-based probability of on-time payment per invoice at creation
- Agentic AI cash application: autonomous remittance extraction from email, PDF, and portal logins
- Dynamic dunning personalisation: AI selects channel, tone, timing, and settlement offer per customer
- Deduction management: structured dispute workflow with root cause classification and resolution tracking
- Collaborative AR portal: shared buyer-supplier invoice workspace for dispute resolution
- PEPPOL e-invoicing for EU compliance and structured invoice delivery
- Credit risk monitoring with real-time external credit bureau integration
- Cash flow forecasting from AR pipeline with invoice-level precision

### Underserved Areas / Opportunities
- Open-source AR automation with AI: no GPL/MIT-licensed project provides predictive payment scoring, AI cash application, or adaptive dunning — a complete gap
- Mid-market AI collections: the $10M–$100M revenue segment cannot afford HighRadius or Versapay and has outgrown ERPNext; no affordable AI-native option exists
- Transparent collections AI: all commercial predictive models are black boxes; an OSS platform with inspectable scoring models addresses audit and compliance concerns
- PEPPOL in open source: no open-source AR tool natively supports PEPPOL; EU mandates are forcing companies to solve this with expensive commercial tools

### AI-Augmentation Candidates
- Cash application: LLM extraction of remittance from unstructured email and PDF is the highest-value AR AI use case, currently locked behind HighRadius pricing
- Payment prediction: gradient-boosted models trained on customer payment history can achieve 85%+ accuracy in classifying late-paying invoices before due date
- Dunning personalisation: LLM generating customer-specific collection emails based on relationship history outperforms fixed templates
- Dispute classification: AI reading dispute descriptions and classifying root cause (pricing error, delivery dispute, quantity discrepancy) reduces manual triage time
- Cash flow forecasting: ML forecasting from AR aging, payment scores, and historical payment patterns enables reliable weekly cash projections

## Legal & IP Summary

All major commercial AR automation vendors (HighRadius, Billtrust, Versapay, Tesorio, Gaviti, Esker) are fully closed-source; their AI models, predictive scoring methodologies, and cash application algorithms are proprietary trade secrets. HighRadius holds trade secret protection over its agentic AR AI architecture; no public patents were identified but its predictive scoring techniques are not publicly disclosed. ERPNext is GPL-3.0; any distributed derivative must also be GPL-3.0. Odoo Community is LGPL-3.0 but accounting features require the enterprise tier (Odoo Enterprise Licence), making meaningful OSS AR automation difficult without significant redevelopment. No patent-encumbered techniques were identified in building AI payment prediction models, cash application matching, or dunning personalisation systems from scratch — these are standard ML techniques applied to financial data without specific patent protection in the domain. Integration with Dun & Bradstreet or Experian B2B credit data requires a commercial data licence from those providers.

## Recommended Feature Scope

**Must-have (MVP)**:
- Electronic invoice generation and multi-channel delivery (email, PDF, and self-service portal)
- Customer payment portal with invoice search, payment submission, and dispute flagging
- AR aging report with customer-level and invoice-level drill-down
- Automated dunning on configurable schedules with escalation paths
- Basic cash application: automated matching of bank-deposited payments to open invoices by amount and reference
- ERP synchronisation for AR transaction posting (ERPNext, NetSuite, QuickBooks connectors)
- Customer credit limit management with order hold triggers

**Should-have (v1.1)**:
- Predictive payment scoring: ML model assigning delinquency probability per invoice at creation
- AI cash application: remittance extraction from email attachments and PDF with 85%+ auto-match rate
- Dynamic dunning personalisation: AI-generated email content varied by customer risk tier and relationship history
- PEPPOL / UBL e-invoicing for EU mandate compliance
- Cash flow forecasting from AR pipeline with daily and weekly horizon views

**Nice-to-have (backlog)**:
- Deduction management: structured dispute workflow with root cause classification
- Collaborative AR portal: shared buyer-supplier invoice workspace with inline communication
- External credit bureau integration (Dun & Bradstreet / Experian B2B) for new customer onboarding
- Collections analytics: team performance metrics and dunning effectiveness scoring
- DSO benchmarking against industry peers using anonymised aggregate data
