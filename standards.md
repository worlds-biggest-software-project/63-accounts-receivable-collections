# Standards & API Reference

> Project: Accounts Receivable & Collections · Generated: 2026-05-06

## Industry Standards & Specifications

### ISO Standards

**ISO 20022 — Financial Messaging Standard**
- URL: https://www.swift.com/standards/iso-20022/iso-20022-standards
- The global standard for financial message exchange. For AR, the most relevant message types are CAMT.053 (bank-to-customer end-of-day statement, replacing the legacy MT940), CAMT.054 (debit/credit notification for immediate payment alerts), and PAIN.001 (payment initiation). ISO 20022's rich, structured XML format includes detailed remittance information — invoice numbers, due dates, and payment terms — enabling 85–95% auto-match rates in cash application workflows. As of November 2025, SWIFT adopted MX (ISO 20022) message types for wire processing; Fedwire ISO 20022 went live in summer 2025, making this the dominant payment messaging format for AR teams.

**CAMT.053 — Bank-to-Customer Statement**
- URL: https://www.swift.com/myswift/services/training/swift-training-catalogue/browse-swift-training-catalogue/end-day-account-reporting-iso-20022-camt053
- Format: https://finconvert.dev/formats/camt053
- The SEPA-mandated end-of-day bank statement format (successor to MT940). AR cash application systems must parse CAMT.053 to ingest inbound payment data from European bank feeds. The format's nested XML structure (namespace `urn:iso:std:iso:20022:tech:xsd:camt.053.001.XX`) carries structured remittance data that enables automated invoice matching. CAMT.054 is the intraday notification variant used for immediate payment alert and allocation.

**ISO 11649 — Structured Creditor Reference (RF Reference)**
- URL: https://www.iso.org/standard/50649.html
- A structured invoice reference standard for embedding in payment instructions and bank statements. When suppliers include an ISO 11649 RF reference on invoices, AR systems can achieve near-100% auto-match rates in CAMT.053-based cash application, as the reference survives the full payment chain.

### W3C & IETF Standards

**OASIS UBL 2.1 — Universal Business Language**
- URL: https://www.oasis-open.org/committees/ubl/
- Spec: https://docs.oasis-open.org/ubl/os-UBL-2.1/UBL-2.1.html
- The XML standard for electronic business documents, including invoices, credit notes, and payment advice. UBL 2.1 is the syntax used by PEPPOL BIS Billing 3.0 and EN 16931 for e-invoice delivery. AR systems targeting EU markets or PEPPOL connectivity must generate and consume UBL 2.1 invoice documents. The UBL Invoice document type (`ubl:Invoice`) includes line items, party identification, payment terms, and tax totals.

**EN 16931 — European Core Invoice Semantic Data Model**
- URL: https://www.theinvoicinghub.com/en-16931/
- The European standard (CEN) that defines the mandatory data fields for electronic invoices across the EU. It is the abstract semantic model; UBL 2.1 and CII (Cross Industry Invoice / UN/CEFACT) are the two XML syntaxes used to express it. Any AR system generating invoices for EU B2B or B2G transactions must produce EN 16931-compliant documents to meet the Directive 2014/55/EU mandate. Country-specific national rules extend the core model (e.g., Germany's XRechnung, Italy's FatturaPA).

**RFC 7231 — HTTP/1.1 Semantics**
- URL: https://datatracker.ietf.org/doc/html/rfc7231
- The foundational HTTP protocol specification underpinning all REST APIs in this domain, including those of Versapay, Billtrust, ERPNext, and NetSuite SuiteTalk. AR API implementations should follow standard HTTP semantics for method usage (GET, POST, PUT, PATCH, DELETE), status codes, and content negotiation.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- OAuth 2.0 is the standard for delegated API authentication across all major AR platforms. NetSuite SuiteTalk REST, Stripe Billing, and enterprise AR integrations use OAuth 2.0 for third-party application access. For 2025+ implementations, PKCE (RFC 7636) is mandatory; the implicit flow is deprecated. Financial-Grade API (FAPI) extends OAuth 2.0 with enhanced security requirements for financial services APIs.

**OpenID Connect 1.0 (OIDC)**
- URL: https://openid.net/specs/openid-connect-core-1_0.html
- Adds identity authentication on top of OAuth 2.0. Required by enterprise AR SaaS customers for SSO integration. SaaS AR platforms must support OIDC for enterprise buyers' SSO requirements (Okta, Azure AD, Google Workspace).

### Data Model & API Specifications

**PEPPOL BIS Billing 3.0**
- URL: https://docs.peppol.eu/poacc/billing/3.0/bis/
- Syntax reference: https://docs.peppol.eu/poacc/billing/3.0/syntax/ubl-invoice/
- The PEPPOL interoperability profile for e-invoicing, built on top of UBL 2.1 and EN 16931. Required for invoice delivery via the PEPPOL network (mandated in EU, Norway, Singapore, Australia, and progressively in other markets). AR systems serving B2B or B2G customers in PEPPOL-enabled countries must register as a PEPPOL Access Point or integrate with a service provider (e.g., Storecove) that offers PEPPOL API access. PEPPOL BIS Billing 3.0 was updated in the November 2025 release.

**OpenAPI Specification 3.1.1 / 3.2.0**
- URL: https://spec.openapis.org/oas/v3.1.1.html / https://spec.openapis.org/oas/v3.2.0.html
- The standard for describing REST APIs using JSON or YAML. OpenAPI 3.1 introduced full JSON Schema Draft 2020-12 alignment, enabling AR API data models (invoice, payment, customer, remittance) to be formally specified and validated. OpenAPI 3.2.0 (September 2025) added streaming media type support relevant for real-time AR event feeds (SSE, JSON Lines). AR platform APIs should publish OpenAPI specs to support client SDK generation and integration testing.

**ANSI X12 810 — EDI Invoice Transaction Set**
- URL: https://www.seeburger.com/resources/good-to-know/ansi-x12-edi-810
- The US EDI standard for electronic invoice delivery in supply chain contexts. Large retailers, manufacturers, and distributors require EDI 810 invoice submission from suppliers. AR systems serving US supply chain segments must generate X12 810 documents or integrate via an EDI translation layer (e.g., SPS Commerce, TrueCommerce).

**ANSI X12 820 — Payment Order / Remittance Advice**
- URL: https://www.seeburger.com/resources/good-to-know/ansi-x12-edi-820
- The US EDI format for payment remittance advice. When a buyer pays via ACH or wire and sends an EDI 820, AR cash application systems must parse the 820 to match the payment to the corresponding open invoices (referenced in 810). The 820 is essential for automated cash application in US supply chain accounts receivable.

### Security & Compliance Standards

**PCI DSS 4.0.1 — Payment Card Industry Data Security Standard**
- URL: https://www.pcisecuritystandards.org/document_library/
- Guide: https://www.upguard.com/blog/pci-compliance
- PCI DSS 4.0.1 became fully mandatory on March 31, 2025. AR platforms that accept credit card payments for invoice settlement must comply with all requirements. Key 2025+ requirements include: MFA for all access to the cardholder data environment (Requirement 8.4.2), script integrity checks for payment pages (Requirement 6.4.3), and tamper-detection on payment page scripts assessed weekly (Requirement 11.6.1). PCI DSS v4.0 prohibits relying on disk-level encryption alone for PAN storage — truncation or strong cryptography is required.

**NACHA Operating Rules — ACH Network**
- URL: https://www.nacha.org/newrules
- 2026 changes: https://www.jpmorgan.com/insights/treasury/payables-disbursements/prepare-for-the-2026-nacha-rule-changes
- The US rules governing ACH (Automated Clearing House) payments, which underpin the majority of B2B receivables collection in the US. Phase 1 of the 2026 NACHA rule changes (March 20, 2026) requires non-consumer originators and third parties with 6M+ ACH transactions/year to implement risk-based fraud monitoring for outgoing ACH entries. Phase 2 (June 19, 2026) extends this to all remaining non-consumer originators. AR platforms that auto-initiate ACH debits for invoice collection must implement compliant fraud monitoring processes.

**FASB ASC 606 / IFRS 15 — Revenue Recognition**
- URL: https://rms.softrax.com/glossary/asc-606-ifrs-15/
- The joint FASB/IASB five-step revenue recognition framework that determines when an invoice may be raised and AR recorded. AR automation systems must generate invoices and recognize receivables in alignment with ASC 606 / IFRS 15 performance obligation milestones. SaaS AR systems must account for ASC 606's higher probability-of-collection threshold (75–80%) versus IFRS 15's (50%) when determining whether an invoice should be raised for a customer with a questionable credit profile.

**GDPR — General Data Protection Regulation**
- URL: https://gdpr-info.eu/
- EU regulation governing customer personal data processing. AR systems holding customer contact data, payment history, and credit scores must implement data residency controls, retention policies, and data subject rights workflows (deletion, portability). Dunning emails constitute direct marketing under GDPR and require lawful basis. Non-EU equivalents include CCPA (California), PIPEDA (Canada).

---

## Similar Products — Developer Documentation & APIs

### Versapay

- **Description:** Collaborative AR platform with buyer-supplier invoice portal, AI cash application, dispute management, and dunning workflows. Targets $10M–$500M revenue companies.
- **API Documentation:** https://developers.versapay.com/ and https://versapay.document360.io/docs/ar-api
- **Postman Collection:** https://www.postman.com/api-evangelist/versapay/documentation/uv90jro/versapay-api-reference
- **API Standards:** REST/JSON, current version 1.3.34; endpoint base: `https://secure.versapay.com/api/`
- **Authentication:** API Token & Key via HTTPS Basic Access Authentication; JWT Token via HTTPS Bearer Authentication
- **Notes:** AR API provides RESTful access to Cash Application data. UAT environment available at `https://uat.versapay.com/account`.

---

### Billtrust

- **Description:** Mid-market AR automation: electronic invoicing, Business Payments Network (BPN), AI-assisted cash application, and collections management. Serves $50M–$500M revenue segment.
- **API Documentation:** https://api-docs.aws-prod.billtrust.com/basic-usage/overview/
- **Collections Service API:** https://api-docs.aws-prod.billtrust.com/services/collection-service/notes
- **Payment Acceptance Rules API:** https://api-docs.aws-prod.billtrust.com/services/payment-rules/
- **API Standards:** REST; base URL: `https://arc-aegis.billtrust.com`
- **Authentication:** BTQ Authorization service (proprietary token-based auth)
- **Notes:** Public API opened to allow customers real-time data access and custom process automation against the Billtrust platform.

---

### Stripe Billing / Invoicing

- **Description:** Developer-first payment and billing platform with invoicing, subscription billing, and collections capabilities. Widely used by SaaS companies for AR automation.
- **API Documentation:** https://docs.stripe.com/api/invoices
- **Billing APIs Overview:** https://docs.stripe.com/billing/billing-apis
- **Invoice Integration Guide:** https://docs.stripe.com/invoicing/integration
- **Collection Methods:** https://docs.stripe.com/billing/collection-method
- **SDKs:** Official libraries for Node.js, Python, Ruby, PHP, Java, Go, .NET — https://docs.stripe.com/libraries
- **API Standards:** REST/JSON; OpenAPI spec published
- **Authentication:** API Key (secret key / publishable key); OAuth 2.0 for Connect integrations
- **Notes:** Invoice objects support both `charge_automatically` (auto-debit from stored payment method) and `send_invoice` (manual payment) collection methods. Webhooks available for payment, dunning, and dispute events. Strong developer documentation and broad SDK coverage make this a reference implementation for AR API design patterns.

---

### NetSuite SuiteTalk REST

- **Description:** Oracle NetSuite's REST API for ERP data including invoices, AR, customers, and payments. The dominant ERP integration target for mid-market AR automation tools (Tesorio, Gaviti, Billtrust all integrate here).
- **API Documentation:** https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/book_1559132836.html
- **REST API Browser (record types):** Available within NetSuite instance at `/app/recordscatalog`
- **Invoice REST Endpoint:** `POST https://{account}.suitetalk.api.netsuite.com/services/rest/record/v1/invoice`
- **Developer Guide:** https://netsuite.folio3.com/blog/getting-started-with-netsuite-suitetalk-rest-api-in-postman/
- **API Standards:** REST/JSON (SuiteTalk REST); SOAP (SuiteTalk SOAP — legacy); SuiteQL for queries
- **Authentication:** OAuth 2.0 (preferred for new integrations); Token-Based Authentication (TBA) for service accounts
- **Notes:** Requires enabling the Accounts Receivable feature in NetSuite settings before the Invoice record type is accessible via REST. SuiteScript (server-side JavaScript) available for custom logic. REST API is the modern interface; SOAP is legacy but still widely used.

---

### Tesorio

- **Description:** AI-powered cash flow forecasting and AR automation platform, primarily built for NetSuite customers. Predictive payment scoring and automated collections at invoice level.
- **API Documentation:** https://apitracker.io/a/tesorio (tracker; Tesorio has a developer portal accessible to customers)
- **NetSuite Integration:** Uses NetSuite SuiteTalk REST/SuiteQL + SuiteScript bundle (`Tesorio bundle` installed via SuiteApp)
- **API Standards:** REST-based; primarily accessed via ERP connectors rather than direct public API
- **Authentication:** OAuth 2.0 for NetSuite connectivity; API keys for Tesorio-to-CRM integrations (Salesforce)
- **Notes:** No fully public developer API documented at time of research; integrations available via NetSuite bundle, Salesforce managed package, and bank feed connectors.

---

### Gaviti

- **Description:** Modular AI-driven collections platform: credit management, predictive dunning, dispute management, and cash application. ERP-agnostic with broad connector library.
- **API Documentation:** https://help.gaviti.com (customer Help Center; API activation requires account setup)
- **Integration Page:** https://gaviti.com/gaviti-erp-integration/
- **ERP Connectors:** NetSuite, QuickBooks, Xero, Sage, SAP, and custom ERPs via HTTPS endpoint / SFTP / dedicated email
- **API Standards:** REST/JSON; also supports SFTP file-based integration for ERP data sync
- **Authentication:** API key (activation via account settings)
- **Notes:** ERP-agnostic design supports both API-based and file-based (SFTP/CSV) integration. No public OpenAPI spec found. Developer documentation accessible via Help Center to credentialed customers.

---

### ERPNext / Frappe

- **Description:** Open-source ERP (GPL-3.0) with full AR lifecycle: invoicing, payment reconciliation, aging reports, and multi-currency support. The only fully open-source solution in the AR automation category.
- **API Documentation:** https://docs.frappe.io/framework/user/en/api/rest
- **REST API Reference:** https://docs.frappe.io/framework/user/en/guides/integration/rest_api
- **Full Documentation:** https://docs.erpnext.com/
- **Unofficial API Docs (community):** https://github.com/alyf-de/frappe_api-docs
- **AR Data Access:** No dedicated AR doctype; access via `Sales Invoice`, `Payment Entry`, and `Customer` doctypes at `/api/resource/:doctype`
- **API Standards:** REST/JSON; CRUD operations via `/api/resource/`; report data via `/api/method/frappe.client.get_report`
- **Authentication:** API Key + API Secret (token-based); session-based auth also supported
- **Notes:** Frappe REST API exposes all doctypes generically; AR aging reports accessed via `/api/method/`. Payment gateway plugins (Stripe, Razorpay) available as community apps. GPL-3.0 licence: any distributed derivative must also be GPL-3.0.

---

### Storecove (PEPPOL Access Point API)

- **Description:** PEPPOL Access Point provider offering a REST API to send and receive e-invoices via the PEPPOL network. Enables any application to deliver EN 16931-compliant invoices to EU B2B and B2G recipients without becoming a PEPPOL Access Point directly.
- **API Documentation:** https://www.storecove.com/docs/
- **API Standards:** REST/JSON; supports UBL 2.1, CII, and Storecove's own JSON Pure format (auto-converts to PEPPOL UBL)
- **Authentication:** API Key via HTTP header
- **Notes:** Simplest path for AR platforms to add PEPPOL e-invoicing without managing PEPPOL PKI infrastructure. Supports JSON Pure mode (send JSON; Storecove generates compliant UBL 2.1), JSON Parsed mode (send pre-built UBL/CII XML), and JSON Enveloped mode. Pricing model is per-document.

---

## Notes

**Evolving Standards Landscape**

- The global e-invoicing mandate wave is accelerating: Belgium mandated UBL 2.1 for B2B invoices from January 2026; Germany's XRechnung and France's Factur-X mandates for B2B are scheduled for phased rollout from 2026–2028. AR platforms must monitor country-specific mandate timelines as they affect invoice delivery requirements.
- SWIFT's full migration from legacy MT messages to ISO 20022 MX messages for cross-border payments is structurally complete as of late 2025. AR systems relying on MT940 bank statement parsing should migrate to CAMT.053 parsing to maintain bank connectivity.
- NACHA's 2026 fraud monitoring rules introduce a compliance burden for AR platforms that auto-originate ACH debits for collections; risk-based monitoring must be implemented before June 2026 for all non-consumer originators.
- No domain-specific MCP (Model Context Protocol) servers were identified for AR data at time of research. AR AI integrations will likely adopt MCP for exposing invoice, payment, and collections data to LLM agents as the ecosystem matures, but no published MCP server specifications exist in this domain as of May 2026.

**Open Source Gap**

ERPNext (GPL-3.0) is the only open-source implementation providing AR API access. Its REST API exposes all the core AR doctypes but offers no dedicated AR analytics endpoint and no native PEPPOL, ISO 20022, or EDI 820 support. An AI-native AR platform would need to implement or integrate all of these standards from scratch, representing significant but well-documented engineering work.
