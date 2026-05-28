# Accounts Receivable & Collections -- Development Plan

> Project: Candidate #63 -- Accounts Receivable & Collections
> Generated: 2026-05-25

---

## Technology Decisions

### Language & Runtime: TypeScript / Node.js (v22 LTS)

**Rationale:** The target buyer persona (AR managers at $10M--$100M revenue mid-market companies) will deploy this via Docker or managed hosting. TypeScript provides type safety across the full stack (API, workers, frontend), has the strongest ecosystem for REST API development (Fastify, Prisma, Bull), and enables a single-language codebase that lowers the barrier for OSS contributors. Node.js v22 LTS provides native fetch, built-in test runner, and stable ES module support. The AI integration layer (LLM calls for dunning generation, ML inference for payment prediction) is well-served by the Anthropic SDK, OpenAI SDK, and ONNX Runtime for Node -- no Python microservice is needed for MVP.

### Database: PostgreSQL 16

**Rationale:** Every data model suggestion uses PostgreSQL as the foundation. The project requires: multi-tenant row-level security (RLS), JSONB for jurisdiction-specific fields and AI model outputs, materialized views for AR aging reports, and standard relational integrity for financial data. PostgreSQL 16 offers improved JSONB query performance, better parallel query execution for aggregate reports, and logical replication for read replicas serving dashboard queries. The Hybrid Relational + JSONB model (Data Model Suggestion 3) is selected as the primary schema design -- it provides the fastest path to MVP with ~13 tables, handles multi-jurisdiction e-invoicing via JSONB extensions, and embeds AI predictions directly on invoices. Key elements from Suggestion 1 (explicit payment_term_template table, separate invoice_line table for line-level dispute analysis) and Suggestion 2 (audit event log for compliance, correlation/causation tracking) will be adopted as the schema matures in later phases.

### API Framework: Fastify

**Rationale:** Fastify offers schema-based request/response validation (aligns with OpenAPI 3.1 spec generation), superior throughput vs Express, and first-class TypeScript support. The AR API will publish an OpenAPI spec to support SDK generation for ERP connector developers -- Fastify's schema-first design makes this natural. Stripe's API design patterns (versioned endpoints, idempotency keys, expandable objects) will be adopted as a reference architecture.

### Task Queue & Background Jobs: BullMQ (Redis-backed)

**Rationale:** AR automation requires reliable background processing: scheduled dunning execution, bank statement ingestion, ERP sync, AI prediction batch jobs, and PEPPOL delivery. BullMQ provides delayed jobs (dunning scheduling), rate limiting (ERP API quotas), retries with backoff (bank feed failures), and job priority (escalated dunning over routine). Redis is already needed for session management and caching.

### Frontend: Next.js 15 (App Router) + shadcn/ui

**Rationale:** The AR platform requires both an internal dashboard (collections worklist, aging reports, cash application queue) and a customer-facing payment portal (invoice viewing, payment submission, dispute flagging). Next.js App Router provides server-side rendering for dashboard performance, API routes for the portal, and React Server Components for data-heavy views. shadcn/ui provides accessible, composable UI components that can be themed per tenant. Recharts or Nivo for aging and DSO trend charts.

### AI/ML Layer: Pluggable architecture

**Rationale:** The platform must support both hosted AI (Anthropic Claude / OpenAI for dunning content generation, dispute classification) and local models (ONNX Runtime for payment prediction scoring). A provider-agnostic interface allows self-hosted deployments to run local models while cloud deployments can use hosted APIs. Payment prediction uses gradient-boosted trees (XGBoost/LightGBM exported to ONNX) trained on tenant-specific payment history. Cash application matching uses a combination of deterministic rules (exact reference match, amount match) and ML-based fuzzy matching for unstructured remittances.

### Authentication: NextAuth.js + OIDC

**Rationale:** Enterprise AR customers require SSO (Okta, Azure AD, Google Workspace). NextAuth.js supports OIDC providers natively, handles session management, and integrates with Next.js App Router. The customer payment portal uses separate magic-link authentication (no SSO dependency for buyers accessing invoices).

### Deployment: Docker Compose (self-hosted) / Kubernetes-ready

**Rationale:** The target mid-market buyer runs self-hosted or private-cloud infrastructure. Docker Compose provides a single-command deployment with PostgreSQL, Redis, the API server, the Next.js frontend, and a BullMQ worker. A Helm chart is provided for Kubernetes deployments. Environment-based configuration separates secrets from application config.

---

## Project Structure

```
accounts-receivable-collections/
|-- apps/
|   |-- api/                          # Fastify REST API server
|   |   |-- src/
|   |   |   |-- routes/               # Route handlers (invoices, payments, customers, etc.)
|   |   |   |-- services/             # Business logic layer
|   |   |   |-- models/               # Prisma-generated types + domain models
|   |   |   |-- middleware/           # Auth, tenant isolation, rate limiting
|   |   |   |-- integrations/        # ERP connectors, bank feed parsers, PEPPOL
|   |   |   |-- ai/                  # AI provider interfaces + model runners
|   |   |   |-- jobs/                # BullMQ job handlers (dunning, sync, prediction)
|   |   |   |-- validators/          # Zod schemas for request validation
|   |   |   |-- utils/               # Shared utilities
|   |   |   +-- server.ts
|   |   |-- prisma/
|   |   |   |-- schema.prisma
|   |   |   +-- migrations/
|   |   +-- package.json
|   |-- web/                          # Next.js frontend (dashboard + portal)
|   |   |-- src/
|   |   |   |-- app/
|   |   |   |   |-- (dashboard)/     # Internal AR team dashboard
|   |   |   |   |-- (portal)/        # Customer-facing payment portal
|   |   |   |   +-- api/             # API routes for frontend-specific needs
|   |   |   |-- components/          # Shared UI components
|   |   |   |-- hooks/               # React hooks
|   |   |   |-- lib/                 # Client-side utilities
|   |   |   +-- styles/
|   |   +-- package.json
|   +-- worker/                       # BullMQ worker process
|       |-- src/
|       |   |-- processors/          # Job processors
|       |   +-- index.ts
|       +-- package.json
|-- packages/
|   |-- shared/                       # Shared types, constants, validation schemas
|   |-- ai-providers/                 # AI provider abstraction layer
|   |-- bank-parsers/                 # CAMT.053, MT940, CSV bank statement parsers
|   |-- einvoice/                     # UBL 2.1 / PEPPOL / EN 16931 generation
|   +-- erp-connectors/              # ERPNext, NetSuite, QuickBooks connectors
|-- docker/
|   |-- docker-compose.yml
|   |-- Dockerfile.api
|   |-- Dockerfile.web
|   +-- Dockerfile.worker
|-- docs/
|   |-- api/                          # OpenAPI spec + generated docs
|   +-- architecture/                 # ADRs, data model docs
|-- tests/
|   |-- e2e/                          # Playwright end-to-end tests
|   |-- integration/                  # API integration tests
|   +-- fixtures/                     # Test data generators
|-- turbo.json                        # Turborepo config
|-- package.json                      # Root workspace
+-- tsconfig.base.json
```

---

## Phase Dependency Graph

```
Phase 1: Foundation
    |
    v
Phase 2: Core Invoicing ----+
    |                        |
    v                        v
Phase 3: Payments &     Phase 4: Dunning &
Cash Application         Collections
    |                        |
    +-------+  +-------------+
            |  |
            v  v
        Phase 5: Customer
        Payment Portal
            |
            v
Phase 6: AI -- Payment Prediction
            |
            v
Phase 7: AI -- Cash Application
            |
            v
Phase 8: AI -- Dunning Personalisation
            |
            v
Phase 9: Disputes & Deductions
            |
            v
Phase 10: E-Invoicing (PEPPOL / UBL)
            |
            v
Phase 11: ERP Connectors
            |
            v
Phase 12: Analytics, Forecasting
          & Credit Management
```

**Parallelization:** Phases 3 and 4 can run in parallel after Phase 2. Phases 6, 7, and 8 are sequential (each builds on AI infrastructure established in Phase 6). Phases 9, 10, 11, and 12 can be partially parallelized depending on team size.

---

## Phase 1: Foundation & Infrastructure

**Goal:** Establish the monorepo, database schema, multi-tenant architecture, authentication, and CI/CD pipeline. No business logic -- only the skeleton that all subsequent phases build on.

**Duration:** 2--3 weeks

### Task 1.1: Monorepo & Tooling Setup

**What:** Initialize Turborepo workspace with `apps/api`, `apps/web`, `apps/worker`, and `packages/shared`. Configure TypeScript, ESLint, Prettier, and Vitest across all packages. Set up Husky pre-commit hooks for lint and type-check.

**Design:**

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**"] },
    "dev": { "cache": false, "persistent": true },
    "test": { "dependsOn": ["^build"] },
    "lint": {},
    "typecheck": {}
  }
}
```

```json
// Root package.json (workspace config)
{
  "name": "ar-collections",
  "private": true,
  "workspaces": ["apps/*", "packages/*"],
  "scripts": {
    "dev": "turbo dev",
    "build": "turbo build",
    "test": "turbo test",
    "lint": "turbo lint",
    "typecheck": "turbo typecheck",
    "db:migrate": "cd apps/api && npx prisma migrate dev",
    "db:seed": "cd apps/api && npx prisma db seed"
  },
  "devDependencies": {
    "turbo": "^2.5.0",
    "typescript": "^5.8.0",
    "@types/node": "^22.0.0"
  }
}
```

**Testing:**
- `turbo build` completes without errors across all packages
- `turbo lint` passes with zero warnings
- `turbo typecheck` passes in strict mode
- Each package resolves imports from `packages/shared` correctly
- Husky pre-commit hook runs lint + typecheck on staged files

### Task 1.2: Database Schema & Prisma Setup

**What:** Create the PostgreSQL schema following the Hybrid Relational + JSONB model (Suggestion 3). Set up Prisma ORM with the initial migration covering: `tenant`, `app_user`, `customer`, `invoice`, `payment`, `payment_allocation`, `bank_statement_entry`, `dunning_case`, `dispute`, `ar_aging_snapshot`, `cash_forecast`, `audit_log`, `erp_sync_log`. Enable row-level security for tenant isolation.

**Design:**

```prisma
// prisma/schema.prisma (excerpt)
generator client {
  provider        = "prisma-client-js"
  previewFeatures = ["multiSchema", "postgresqlExtensions"]
}

datasource db {
  provider   = "postgresql"
  url        = env("DATABASE_URL")
  extensions = [pgcrypto]
}

model Tenant {
  id              String   @id @default(dbgenerated("gen_random_uuid()")) @db.Uuid
  name            String
  slug            String   @unique
  defaultCurrency String   @default("USD") @map("default_currency")
  timezone        String   @default("UTC")
  config          Json     @default("{}")
  createdAt       DateTime @default(now()) @map("created_at") @db.Timestamptz
  updatedAt       DateTime @updatedAt @map("updated_at") @db.Timestamptz

  users     AppUser[]
  customers Customer[]
  invoices  Invoice[]
  payments  Payment[]

  @@map("tenant")
}

model Customer {
  id               String   @id @default(dbgenerated("gen_random_uuid()")) @db.Uuid
  tenantId         String   @map("tenant_id") @db.Uuid
  externalId       String?  @map("external_id")
  name             String
  countryCode      String?  @map("country_code")
  defaultCurrency  String   @default("USD") @map("default_currency")
  billingEmail     String?  @map("billing_email")
  isActive         Boolean  @default(true) @map("is_active")
  creditLimit      Decimal? @map("credit_limit") @db.Decimal(15, 2)
  creditLimitCurrency String? @map("credit_limit_currency")
  creditRiskTier   String   @default("medium") @map("credit_risk_tier")
  creditHold       Boolean  @default(false) @map("credit_hold")
  totalOutstanding Decimal  @default(0) @map("total_outstanding") @db.Decimal(15, 2)
  totalOverdue     Decimal  @default(0) @map("total_overdue") @db.Decimal(15, 2)
  avgDaysToPay     Decimal? @map("avg_days_to_pay") @db.Decimal(8, 2)
  openInvoiceCount Int      @default(0) @map("open_invoice_count")
  lastPaymentDate  DateTime? @map("last_payment_date") @db.Date
  contacts         Json     @default("[]")
  addresses        Json     @default("{}")
  identifiers      Json     @default("{}")
  creditHistory    Json     @default("[]") @map("credit_history")
  metadata         Json     @default("{}")
  createdAt        DateTime @default(now()) @map("created_at") @db.Timestamptz
  updatedAt        DateTime @updatedAt @map("updated_at") @db.Timestamptz

  tenant   Tenant    @relation(fields: [tenantId], references: [id])
  invoices Invoice[]
  payments Payment[]

  @@index([tenantId])
  @@index([tenantId, externalId])
  @@map("customer")
}
```

**Testing:**
- `prisma migrate dev` creates all 13 tables without errors
- `prisma db push` applies RLS policies successfully
- Seed script creates a test tenant, 3 customers, 10 invoices, 5 payments
- JSONB columns accept and return structured data via Prisma client
- Unique constraints reject duplicate invoice numbers within a tenant
- Foreign key constraints reject orphaned records (invoice without customer)
- Index existence verified via `pg_indexes` system catalog query

### Task 1.3: Fastify API Server Skeleton

**What:** Create the API server with health check, request logging (Pino), OpenAPI spec generation (via `@fastify/swagger`), tenant context middleware (extracts tenant from JWT, sets RLS context), and error handling. No business routes yet.

**Design:**

```typescript
// apps/api/src/server.ts
import Fastify from 'fastify';
import swagger from '@fastify/swagger';
import swaggerUi from '@fastify/swagger-ui';
import { tenantMiddleware } from './middleware/tenant';
import { errorHandler } from './middleware/error-handler';

export async function buildApp() {
  const app = Fastify({
    logger: {
      level: process.env.LOG_LEVEL || 'info',
      transport: process.env.NODE_ENV === 'development'
        ? { target: 'pino-pretty' }
        : undefined,
    },
    genReqId: () => crypto.randomUUID(),
  });

  await app.register(swagger, {
    openapi: {
      info: {
        title: 'AR Collections API',
        version: '0.1.0',
        description: 'Accounts Receivable & Collections platform API',
      },
      servers: [{ url: process.env.API_BASE_URL || 'http://localhost:3001' }],
      components: {
        securitySchemes: {
          bearerAuth: { type: 'http', scheme: 'bearer', bearerFormat: 'JWT' },
        },
      },
    },
  });

  await app.register(swaggerUi, { routePrefix: '/docs' });

  app.addHook('onRequest', tenantMiddleware);
  app.setErrorHandler(errorHandler);

  app.get('/health', async () => ({ status: 'ok', timestamp: new Date().toISOString() }));

  return app;
}
```

```typescript
// apps/api/src/middleware/tenant.ts
import { FastifyRequest, FastifyReply } from 'fastify';
import { prisma } from '../lib/prisma';

export async function tenantMiddleware(request: FastifyRequest, reply: FastifyReply) {
  // Skip for health check and docs
  if (request.url === '/health' || request.url.startsWith('/docs')) return;

  const tenantId = request.headers['x-tenant-id'] as string;
  if (!tenantId) {
    return reply.status(400).send({ error: 'Missing X-Tenant-Id header' });
  }

  // Set PostgreSQL RLS context
  await prisma.$executeRawUnsafe(
    `SET LOCAL app.current_tenant_id = '${tenantId}'`
  );

  request.tenantId = tenantId;
}
```

**Testing:**
- `GET /health` returns `200 { status: "ok" }`
- `GET /docs` renders Swagger UI with API spec
- Requests without `X-Tenant-Id` header return `400`
- Requests with valid `X-Tenant-Id` proceed to route handler
- Request IDs are UUID format and appear in logs
- Error handler returns structured error JSON with correlation ID
- Pino logs include request duration, status code, and tenant ID

### Task 1.4: Authentication & Authorization

**What:** Integrate NextAuth.js for the web frontend with credential (email/password for development), Google, and generic OIDC providers. Create a JWT-based API authentication flow. Implement role-based access control (RBAC) with roles: `admin`, `ar_manager`, `collector`, `credit_analyst`, `viewer`.

**Design:**

```typescript
// apps/web/src/app/api/auth/[...nextauth]/route.ts
import NextAuth from 'next-auth';
import CredentialsProvider from 'next-auth/providers/credentials';
import { PrismaAdapter } from '@auth/prisma-adapter';
import { prisma } from '@/lib/prisma';

export const authOptions = {
  adapter: PrismaAdapter(prisma),
  providers: [
    CredentialsProvider({
      name: 'Credentials',
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Password', type: 'password' },
      },
      async authorize(credentials) {
        // Validate against app_user table with bcrypt-hashed password
      },
    }),
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.tenantId = user.tenantId;
        token.role = user.role;
      }
      return token;
    },
    async session({ session, token }) {
      session.user.tenantId = token.tenantId;
      session.user.role = token.role;
      return session;
    },
  },
};

const handler = NextAuth(authOptions);
export { handler as GET, handler as POST };
```

```typescript
// apps/api/src/middleware/authorize.ts
export function requireRole(...roles: string[]) {
  return async (request: FastifyRequest, reply: FastifyReply) => {
    const userRole = request.user?.role;
    if (!userRole || !roles.includes(userRole)) {
      return reply.status(403).send({ error: 'Insufficient permissions' });
    }
  };
}
```

**Testing:**
- Login with valid credentials returns a session with tenantId and role
- Login with invalid credentials returns `401`
- JWT tokens include tenantId and role claims
- `requireRole('admin')` blocks `viewer` role users with `403`
- `requireRole('admin', 'ar_manager')` permits both roles
- OIDC flow completes with a mock provider (using NextAuth test utilities)
- Session expiry triggers re-authentication

### Task 1.5: Docker Compose & CI Pipeline

**What:** Create Docker Compose configuration for local development (PostgreSQL 16, Redis 7, API server, web frontend, worker). Set up GitHub Actions CI pipeline for lint, typecheck, test, and build.

**Design:**

```yaml
# docker/docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ar_collections
      POSTGRES_USER: ar_user
      POSTGRES_PASSWORD: ${DB_PASSWORD:-dev_password}
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ar_user -d ar_collections"]
      interval: 5s
      timeout: 3s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s

  api:
    build:
      context: ..
      dockerfile: docker/Dockerfile.api
    environment:
      DATABASE_URL: postgresql://ar_user:${DB_PASSWORD:-dev_password}@postgres:5432/ar_collections
      REDIS_URL: redis://redis:6379
      NODE_ENV: development
    ports:
      - "3001:3001"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy

  web:
    build:
      context: ..
      dockerfile: docker/Dockerfile.web
    environment:
      NEXT_PUBLIC_API_URL: http://api:3001
      NEXTAUTH_URL: http://localhost:3000
      NEXTAUTH_SECRET: ${NEXTAUTH_SECRET:-dev_secret}
    ports:
      - "3000:3000"
    depends_on:
      - api

  worker:
    build:
      context: ..
      dockerfile: docker/Dockerfile.worker
    environment:
      DATABASE_URL: postgresql://ar_user:${DB_PASSWORD:-dev_password}@postgres:5432/ar_collections
      REDIS_URL: redis://redis:6379
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy

volumes:
  pgdata:
```

**Testing:**
- `docker compose up` starts all 5 services without errors
- Health checks pass for PostgreSQL and Redis within 30 seconds
- API server connects to PostgreSQL and responds to `/health`
- Web frontend loads login page at `http://localhost:3000`
- Worker process connects to Redis and logs "ready" message
- `docker compose down -v` cleanly removes all containers and volumes
- GitHub Actions CI pipeline: lint, typecheck, unit test, build all pass on push to main

### Definition of Done -- Phase 1

- [ ] Monorepo builds, lints, and typechecks without errors
- [ ] PostgreSQL schema created with all 13 tables and RLS policies
- [ ] Prisma client generates types matching the schema
- [ ] Seed script populates test data for development
- [ ] API server starts, serves `/health` and `/docs`
- [ ] Tenant context middleware sets RLS context on every request
- [ ] Authentication flow works for credentials and at least one OIDC provider
- [ ] RBAC middleware enforces role-based access
- [ ] Docker Compose starts the full stack with one command
- [ ] CI pipeline passes on GitHub Actions

---

## Phase 2: Core Invoicing

**Goal:** Implement CRUD operations for invoices: create, finalize, void, and list. Deliver invoices via email (PDF attachment). Generate AR aging reports. This is the first business-value phase.

**Duration:** 3--4 weeks

### Task 2.1: Customer CRUD API

**What:** Create REST endpoints for customer management: `POST /customers`, `GET /customers`, `GET /customers/:id`, `PATCH /customers/:id`. Include contact management within the JSONB `contacts` field. Validate ISO 3166 country codes.

**Design:**

```typescript
// apps/api/src/routes/customers.ts
import { FastifyInstance } from 'fastify';
import { z } from 'zod';

const CustomerCreateSchema = z.object({
  name: z.string().min(1).max(255),
  externalId: z.string().optional(),
  countryCode: z.string().length(2).optional(),
  defaultCurrency: z.string().length(3).default('USD'),
  billingEmail: z.string().email().optional(),
  creditLimit: z.number().positive().optional(),
  contacts: z.array(z.object({
    name: z.string(),
    email: z.string().email().optional(),
    phone: z.string().optional(),
    role: z.enum(['ap_manager', 'billing', 'executive', 'other']),
    isPrimary: z.boolean().default(false),
  })).optional(),
  identifiers: z.object({
    taxId: z.string().optional(),
    duns: z.string().optional(),
    peppolId: z.string().optional(),
  }).optional(),
});

export async function customerRoutes(app: FastifyInstance) {
  app.post('/customers', {
    preHandler: [requireRole('admin', 'ar_manager')],
    schema: { body: CustomerCreateSchema },
  }, async (request, reply) => {
    const customer = await customerService.create(request.tenantId, request.body);
    return reply.status(201).send(customer);
  });

  app.get('/customers', {
    preHandler: [requireRole('admin', 'ar_manager', 'collector', 'viewer')],
  }, async (request) => {
    return customerService.list(request.tenantId, request.query);
  });
}
```

**Testing:**
- Create customer with valid data returns `201` with UUID
- Create customer with duplicate externalId within tenant returns `409`
- Create customer with invalid country code returns `400`
- List customers returns only customers for the authenticated tenant
- List customers supports pagination (`?page=1&limit=20`)
- List customers supports filtering by `creditHold=true`, `riskTier=high`
- Update customer name and contacts via `PATCH` returns `200`
- Update customer from another tenant returns `404` (RLS enforcement)
- Customer contacts JSONB validates email format
- Audit log entry created for every customer create/update

### Task 2.2: Invoice CRUD & Lifecycle

**What:** Create REST endpoints for invoice lifecycle: `POST /invoices` (create draft), `POST /invoices/:id/finalize` (lock for editing), `POST /invoices/:id/void`, `GET /invoices`, `GET /invoices/:id`. Enforce immutability after finalization. Calculate totals from line items. Generate ISO 11649 remittance references.

**Design:**

```typescript
// apps/api/src/services/invoice.service.ts
export class InvoiceService {
  async create(tenantId: string, data: InvoiceCreateInput): Promise<Invoice> {
    // Calculate totals from lines
    const lines = data.lines.map((line, idx) => ({
      ...line,
      lineNumber: idx + 1,
      lineTotal: line.quantity * line.unitPrice,
      taxAmount: line.quantity * line.unitPrice * (line.taxRate / 100),
    }));

    const subtotal = lines.reduce((sum, l) => sum + l.lineTotal, 0);
    const taxTotal = lines.reduce((sum, l) => sum + l.taxAmount, 0);
    const total = subtotal + taxTotal;

    // Generate sequential invoice number
    const invoiceNumber = await this.generateInvoiceNumber(tenantId);

    // Generate ISO 11649 creditor reference
    const remittanceReference = generateISO11649Reference(invoiceNumber);

    return prisma.invoice.create({
      data: {
        tenantId,
        customerId: data.customerId,
        invoiceNumber,
        status: 'draft',
        issueDate: data.issueDate,
        dueDate: data.dueDate,
        currency: data.currency,
        lines: JSON.stringify(lines),
        subtotal,
        taxTotal,
        total,
        amountDue: total,
        remittanceReference,
        paymentTerm: data.paymentTerm,
        poNumber: data.poNumber,
      },
    });
  }

  async finalize(tenantId: string, invoiceId: string): Promise<Invoice> {
    const invoice = await this.getByIdOrThrow(tenantId, invoiceId);
    if (invoice.status !== 'draft') {
      throw new BusinessError('Only draft invoices can be finalized');
    }
    return prisma.invoice.update({
      where: { id: invoiceId },
      data: { status: 'finalized', updatedAt: new Date() },
    });
  }

  async void(tenantId: string, invoiceId: string, reason: string): Promise<Invoice> {
    const invoice = await this.getByIdOrThrow(tenantId, invoiceId);
    if (['paid', 'voided', 'written_off'].includes(invoice.status)) {
      throw new BusinessError(`Cannot void invoice in status: ${invoice.status}`);
    }
    // If partially paid, require credit note first
    if (invoice.amountPaid > 0) {
      throw new BusinessError('Cannot void invoice with payments applied. Issue a credit note instead.');
    }
    return prisma.invoice.update({
      where: { id: invoiceId },
      data: { status: 'voided', amountDue: 0, updatedAt: new Date() },
    });
  }
}
```

**Testing:**
- Create invoice with 3 line items: totals calculated correctly
- Create invoice: invoice number auto-increments per tenant
- Create invoice: remittance reference follows ISO 11649 RF format (starts with "RF", passes check digit validation)
- Finalize draft invoice: status changes to `finalized`
- Finalize non-draft invoice: returns `400`
- Edit finalized invoice: returns `400` (immutability enforced)
- Void finalized invoice: status changes to `voided`, amountDue set to 0
- Void partially paid invoice: returns `400` with credit note guidance
- Void already voided invoice: returns `400`
- List invoices: supports filtering by status, customer, date range
- List invoices: supports sorting by due_date, total, created_at
- Audit log records status transitions with before/after values

### Task 2.3: PDF Invoice Generation

**What:** Generate PDF invoices from invoice data using a template engine. Include: supplier details, customer details, line items table, tax breakdown, payment terms, ISO 11649 remittance reference, and QR code for payment. PDF must align with EN 16931 required fields for future PEPPOL compliance.

**Design:**

```typescript
// apps/api/src/services/pdf.service.ts
import { jsPDF } from 'jspdf';
import QRCode from 'qrcode';

export class PdfService {
  async generateInvoicePdf(invoice: InvoiceWithRelations): Promise<Buffer> {
    const doc = new jsPDF();

    // Header: supplier logo + details
    this.renderSupplierHeader(doc, invoice.tenant);

    // Customer address block (EN 16931: BG-7 Buyer)
    this.renderCustomerBlock(doc, invoice.customer);

    // Invoice metadata (number, date, due date, PO, payment terms)
    this.renderInvoiceMetadata(doc, invoice);

    // Line items table (EN 16931: BG-25 Invoice Line)
    this.renderLineItems(doc, invoice.lines);

    // Tax summary (EN 16931: BG-23 VAT Breakdown)
    this.renderTaxSummary(doc, invoice.taxBreakdown);

    // Totals block
    this.renderTotals(doc, invoice);

    // Payment instructions with remittance reference
    this.renderPaymentInstructions(doc, invoice);

    // QR code for payment (EPC QR code format for SEPA, or generic URL)
    const qrDataUrl = await QRCode.toDataURL(this.buildPaymentQRData(invoice));
    doc.addImage(qrDataUrl, 'PNG', 150, 240, 40, 40);

    return Buffer.from(doc.output('arraybuffer'));
  }
}
```

**Testing:**
- Generated PDF contains all EN 16931 mandatory fields
- Line items table renders correctly for 1, 5, and 20+ line items (pagination)
- Tax breakdown shows per-rate subtotals
- QR code is scannable and contains correct payment reference
- PDF file size is reasonable (< 500KB for a 20-line invoice)
- Multi-currency invoices render with correct currency symbols
- Invoice with zero tax renders without tax section

### Task 2.4: Email Invoice Delivery

**What:** Send finalized invoices via email with PDF attachment. Track delivery status (sent, delivered, bounced) in the `delivery_channels` JSONB field. Use a configurable SMTP transport (nodemailer) or transactional email service (SendGrid, Resend).

**Design:**

```typescript
// apps/api/src/services/email-delivery.service.ts
export class EmailDeliveryService {
  async sendInvoice(invoice: Invoice, recipient: string): Promise<void> {
    const pdf = await this.pdfService.generateInvoicePdf(invoice);

    const result = await this.mailer.sendMail({
      from: `${invoice.tenant.name} <ar@${invoice.tenant.slug}.example.com>`,
      to: recipient,
      subject: `Invoice ${invoice.invoiceNumber} from ${invoice.tenant.name}`,
      html: this.renderInvoiceEmailTemplate(invoice),
      attachments: [{
        filename: `${invoice.invoiceNumber}.pdf`,
        content: pdf,
        contentType: 'application/pdf',
      }],
    });

    // Update delivery_channels JSONB
    await this.updateDeliveryStatus(invoice.id, {
      channel: 'email',
      status: 'sent',
      sentAt: new Date().toISOString(),
      recipient,
      messageId: result.messageId,
    });
  }
}
```

**Testing:**
- Send invoice email: PDF attached with correct filename
- Send invoice email: HTML body contains invoice summary and payment link
- Send to invalid email: delivery status updated to `failed` with error message
- Delivery status persisted in `delivery_channels` JSONB array
- Multiple deliveries (email + re-send) append to the array, not overwrite
- Rate limiting: max 100 emails per tenant per hour enforced
- Email template renders correctly in major email clients (validated via Litmus/mailtrap)

### Task 2.5: AR Aging Report

**What:** Implement the AR aging report that buckets outstanding invoices by days past due: current, 1--30, 31--60, 61--90, 91--120, 121--180, 180+. Provide customer-level and invoice-level drill-down. Calculate DSO (Days Sales Outstanding). Store daily snapshots for trend analysis.

**Design:**

```typescript
// apps/api/src/services/aging-report.service.ts
export class AgingReportService {
  async getAgingReport(tenantId: string, options: AgingReportOptions): Promise<AgingReport> {
    const invoices = await prisma.invoice.findMany({
      where: {
        tenantId,
        status: { notIn: ['draft', 'voided', 'paid', 'written_off'] },
        amountDue: { gt: 0 },
      },
      include: { customer: true },
    });

    const today = new Date();
    const buckets = this.bucketInvoices(invoices, today);

    // Calculate DSO: (Accounts Receivable / Total Credit Sales) * Number of Days
    const totalCreditsales = await this.getTotalCreditSales(tenantId, 90); // last 90 days
    const totalAR = invoices.reduce((sum, inv) => sum + Number(inv.amountDue), 0);
    const dso = totalCreditsales > 0 ? (totalAR / totalCreditsales) * 90 : 0;

    return {
      asOfDate: today.toISOString().split('T')[0],
      currency: options.currency || 'USD',
      totals: buckets.totals,
      byCustomer: buckets.byCustomer,
      dso: Math.round(dso * 10) / 10,
      invoiceCount: invoices.length,
      customerCount: new Set(invoices.map(i => i.customerId)).size,
    };
  }

  async takeSnapshot(tenantId: string): Promise<void> {
    const report = await this.getAgingReport(tenantId, {});
    await prisma.arAgingSnapshot.create({
      data: {
        tenantId,
        snapshotDate: new Date(),
        currency: report.currency,
        data: report as any,
      },
    });
  }
}
```

**Testing:**
- Invoice due today: appears in "current" bucket
- Invoice 15 days past due: appears in "1-30" bucket
- Invoice 200 days past due: appears in "180+" bucket
- Paid invoices excluded from aging report
- Voided invoices excluded from aging report
- Draft invoices excluded from aging report
- Customer drill-down shows correct per-customer subtotals
- Sum of all buckets equals total AR outstanding
- DSO calculation matches manual calculation from test data
- Daily snapshot stored in `ar_aging_snapshot` table
- Historical snapshots queryable for trend analysis

### Definition of Done -- Phase 2

- [ ] Customer CRUD API with validation and pagination
- [ ] Invoice create, finalize, void lifecycle working
- [ ] Invoice number auto-generation and ISO 11649 remittance reference
- [ ] PDF invoice generation with EN 16931 field coverage
- [ ] Email delivery with PDF attachment and delivery tracking
- [ ] AR aging report with bucket totals, DSO calculation, and customer drill-down
- [ ] Daily aging snapshot job configured
- [ ] All endpoints documented in OpenAPI spec
- [ ] Integration tests cover all status transitions

---

## Phase 3: Payments & Cash Application

**Goal:** Record payments, match them to invoices, parse bank statements (CAMT.053, MT940, CSV), and build the manual cash application workflow. No AI matching yet -- that is Phase 7.

**Duration:** 3--4 weeks

### Task 3.1: Payment Recording API

**What:** Create endpoints to record incoming payments: `POST /payments`, `GET /payments`, `GET /payments/:id`. Support payment methods: bank transfer, ACH, wire, check, credit card (tokenized reference only). Track allocation status.

**Design:**

```typescript
// apps/api/src/routes/payments.ts
const PaymentCreateSchema = z.object({
  customerId: z.string().uuid(),
  paymentDate: z.string().date(),
  amount: z.number().positive(),
  currency: z.string().length(3),
  paymentMethod: z.enum(['bank_transfer', 'ach', 'credit_card', 'check', 'wire']),
  reference: z.string().optional(),
  bankStatementEntryId: z.string().uuid().optional(),
  railDetails: z.record(z.unknown()).optional(),
  notes: z.string().optional(),
});
```

**Testing:**
- Create payment with valid data returns `201`
- Payment amount must be positive (reject zero and negative)
- Payment status defaults to `received`
- Payment with bankStatementEntryId links to the bank entry
- List payments supports filtering by customer, date range, status
- Payment currency must be a valid ISO 4217 code
- Concurrent creation of payments for same customer is safe (no race conditions)

### Task 3.2: Payment Allocation (Manual Cash Application)

**What:** Create endpoint `POST /payments/:id/allocate` to allocate a payment to one or more invoices. Support partial payments, overpayments, and multi-invoice allocation. Update invoice `amount_paid` and `amount_due` fields. Transition invoice status to `partially_paid` or `paid`.

**Design:**

```typescript
// apps/api/src/services/cash-application.service.ts
export class CashApplicationService {
  async allocate(tenantId: string, paymentId: string, allocations: AllocationInput[]): Promise<void> {
    return prisma.$transaction(async (tx) => {
      const payment = await tx.payment.findUniqueOrThrow({ where: { id: paymentId } });

      let totalAllocated = 0;
      for (const alloc of allocations) {
        const invoice = await tx.invoice.findUniqueOrThrow({ where: { id: alloc.invoiceId } });

        if (alloc.amount > invoice.amountDue) {
          throw new BusinessError(`Allocation exceeds amount due on invoice ${invoice.invoiceNumber}`);
        }

        await tx.paymentAllocation.create({
          data: {
            paymentId,
            invoiceId: alloc.invoiceId,
            amount: alloc.amount,
            allocationType: alloc.type || 'payment',
            matchMethod: 'manual',
          },
        });

        const newAmountPaid = Number(invoice.amountPaid) + alloc.amount;
        const newAmountDue = Number(invoice.total) - newAmountPaid;
        await tx.invoice.update({
          where: { id: alloc.invoiceId },
          data: {
            amountPaid: newAmountPaid,
            amountDue: newAmountDue,
            status: newAmountDue <= 0 ? 'paid' : 'partially_paid',
          },
        });

        totalAllocated += alloc.amount;
      }

      // Update payment status
      const existingAllocations = await tx.paymentAllocation.aggregate({
        where: { paymentId },
        _sum: { amount: true },
      });
      const totalAlloc = Number(existingAllocations._sum.amount || 0);
      await tx.payment.update({
        where: { id: paymentId },
        data: {
          status: totalAlloc >= Number(payment.amount) ? 'allocated' : 'partially_allocated',
        },
      });
    });
  }
}
```

**Testing:**
- Allocate full payment to single invoice: invoice status becomes `paid`, amountDue = 0
- Allocate partial payment: invoice status becomes `partially_paid`, amountDue reduced
- Allocate payment across 3 invoices: all invoices updated correctly
- Allocation exceeding invoice amountDue: returns `400`
- Allocation exceeding payment amount: returns `400`
- Double-allocation (same payment to same invoice twice): handled via upsert or rejected
- Deallocate (reverse allocation): invoice amountDue restored, payment status reverted
- Transaction atomicity: if any allocation fails, none are applied
- Customer `totalOutstanding` and `totalOverdue` updated after allocation

### Task 3.3: Bank Statement Parser (CAMT.053)

**What:** Parse ISO 20022 CAMT.053 XML bank statements into `bank_statement_entry` records. Extract: entry reference, amount, currency, credit/debit, booking date, value date, debtor name, structured remittance reference (ISO 11649 RF), and unstructured remittance info. Preserve raw XML entry in JSONB `raw_entry`.

**Design:**

```typescript
// packages/bank-parsers/src/camt053.parser.ts
import { XMLParser } from 'fast-xml-parser';

export class Camt053Parser {
  parse(xml: string): BankStatementEntry[] {
    const parser = new XMLParser({ ignoreAttributes: false, attributeNamePrefix: '@' });
    const doc = parser.parse(xml);
    const stmt = doc.Document.BkToCstmrStmt.Stmt;
    const entries: BankStatementEntry[] = [];

    for (const ntry of Array.isArray(stmt.Ntry) ? stmt.Ntry : [stmt.Ntry]) {
      entries.push({
        entryReference: ntry.NtryRef,
        amount: parseFloat(ntry.Amt['#text']),
        currency: ntry.Amt['@Ccy'],
        creditDebit: ntry.CdtDbtInd === 'CRDT' ? 'credit' : 'debit',
        bookingDate: ntry.BookgDt?.Dt,
        valueDate: ntry.ValDt?.Dt,
        debtorName: ntry.NtryDtls?.TxDtls?.RltdPties?.Dbtr?.Nm,
        remittanceReference: this.extractStructuredReference(ntry),
        remittanceInfo: this.extractUnstructuredRemittance(ntry),
        rawEntry: ntry,
      });
    }
    return entries;
  }

  private extractStructuredReference(ntry: any): string | undefined {
    const strd = ntry.NtryDtls?.TxDtls?.RmtInf?.Strd;
    if (strd?.CdtrRefInf?.Ref) return strd.CdtrRefInf.Ref;
    return undefined;
  }
}
```

**Testing:**
- Parse valid CAMT.053 v8 XML: correct number of entries extracted
- Parse CAMT.053 with single entry (not wrapped in array): handles correctly
- Extract ISO 11649 RF structured reference from creditor reference field
- Extract unstructured remittance info text
- Extract debtor name from related parties
- Amount parsed with correct decimal places (EUR uses 2, JPY uses 0)
- Credit/debit indicator mapped correctly
- Raw XML entry preserved in `rawEntry` JSONB for audit
- Invalid XML: throws descriptive parse error
- CAMT.053 from different banks (Deutsche Bank, ING, Commonwealth Bank): test fixtures for each

### Task 3.4: Bank Statement Parsers (MT940, CSV)

**What:** Add parsers for legacy MT940 format (still used by many banks) and generic CSV bank statement format. Implement a parser registry that auto-detects format from file content.

**Design:**

```typescript
// packages/bank-parsers/src/registry.ts
export class BankParserRegistry {
  private parsers: Map<string, BankStatementParser> = new Map();

  register(format: string, parser: BankStatementParser) {
    this.parsers.set(format, parser);
  }

  detectAndParse(content: string): { format: string; entries: BankStatementEntry[] } {
    if (content.includes('BkToCstmrStmt')) return { format: 'camt053', entries: this.parsers.get('camt053')!.parse(content) };
    if (content.startsWith(':20:') || content.includes(':60F:')) return { format: 'mt940', entries: this.parsers.get('mt940')!.parse(content) };
    return { format: 'csv', entries: this.parsers.get('csv')!.parse(content) };
  }
}
```

**Testing:**
- MT940 parser extracts entries with correct amounts and dates
- MT940 multi-statement file: all statements parsed
- CSV parser handles comma-separated and semicolon-separated formats
- CSV parser handles quoted fields containing commas
- Auto-detection correctly identifies CAMT.053, MT940, and CSV
- Unknown format throws descriptive error
- All parsers produce identical `BankStatementEntry` output schema

### Task 3.5: Deterministic Cash Application (Rule-Based)

**What:** Implement automatic payment-to-invoice matching using deterministic rules (before AI is added in Phase 7). Matching hierarchy: (1) exact ISO 11649 remittance reference, (2) exact amount + customer match, (3) PO number reference match. Create an exception queue for unmatched entries.

**Design:**

```typescript
// apps/api/src/services/auto-match.service.ts
export class AutoMatchService {
  async matchBankEntries(tenantId: string, entryIds: string[]): Promise<MatchResult[]> {
    const results: MatchResult[] = [];

    for (const entryId of entryIds) {
      const entry = await prisma.bankStatementEntry.findUniqueOrThrow({ where: { id: entryId } });
      if (entry.creditDebit !== 'credit') continue; // only match credits (incoming payments)

      // Strategy 1: Exact remittance reference match
      if (entry.remittanceReference) {
        const invoice = await prisma.invoice.findFirst({
          where: {
            tenantId,
            remittanceReference: entry.remittanceReference,
            amountDue: { gt: 0 },
            status: { notIn: ['draft', 'voided', 'written_off'] },
          },
        });
        if (invoice && Number(invoice.amountDue) === entry.amount) {
          results.push({ entryId, invoiceId: invoice.id, method: 'auto_exact', confidence: 1.0 });
          continue;
        }
      }

      // Strategy 2: Exact amount + customer name match
      const customerMatch = await this.findCustomerByDebtorName(tenantId, entry.debtorName);
      if (customerMatch) {
        const invoices = await prisma.invoice.findMany({
          where: {
            tenantId,
            customerId: customerMatch.id,
            amountDue: entry.amount,
            status: { notIn: ['draft', 'voided', 'written_off'] },
          },
        });
        if (invoices.length === 1) {
          results.push({ entryId, invoiceId: invoices[0].id, method: 'auto_exact', confidence: 0.95 });
          continue;
        }
      }

      // No match: send to exception queue
      results.push({ entryId, invoiceId: null, method: 'exception', confidence: 0 });
    }

    return results;
  }
}
```

**Testing:**
- Entry with exact RF reference and exact amount: auto-matched with confidence 1.0
- Entry with RF reference but wrong amount: sent to exception queue
- Entry with matching amount and customer name (single invoice): auto-matched at 0.95
- Entry with matching amount but multiple possible invoices: sent to exception queue
- Entry with no remittance reference and no debtor name: sent to exception queue
- Debit entries skipped (not matched)
- Matched entries: payment and allocation records created automatically
- Invoice status transitions correctly after auto-match
- Exception queue accessible via `GET /cash-application/exceptions`

### Definition of Done -- Phase 3

- [ ] Payment recording API with full CRUD
- [ ] Manual payment allocation with partial payment and multi-invoice support
- [ ] CAMT.053 bank statement parser with structured reference extraction
- [ ] MT940 and CSV parsers with auto-format detection
- [ ] Rule-based auto-matching with 3-strategy hierarchy
- [ ] Exception queue for unmatched bank entries
- [ ] Invoice status transitions (partially_paid, paid) on allocation
- [ ] Customer AR metrics updated on payment events
- [ ] Integration tests cover all matching scenarios

---

## Phase 4: Dunning & Collections

**Goal:** Implement configurable dunning campaigns with scheduled escalation. Build the collections worklist. No AI-generated content yet -- that is Phase 8.

**Duration:** 2--3 weeks

### Task 4.1: Dunning Campaign Configuration

**What:** Create API for dunning campaign templates: `POST /dunning-campaigns`, `GET /dunning-campaigns`, `PATCH /dunning-campaigns/:id`. Each campaign defines a sequence of steps with days-past-due triggers, channels (email, SMS, phone), escalation levels, and auto-send flags.

**Design:**

```typescript
const DunningCampaignSchema = z.object({
  name: z.string(),
  steps: z.array(z.object({
    step: z.number().int().positive(),
    daysPastDue: z.number().int(), // negative = before due date
    channel: z.enum(['email', 'sms', 'phone', 'letter', 'portal']),
    level: z.enum(['friendly_reminder', 'standard', 'urgent', 'final_notice', 'legal']),
    autoSend: z.boolean().default(true),
    templateId: z.string().optional(),
  })).min(1),
});
```

**Testing:**
- Create campaign with 4 steps: stored correctly
- Steps must have unique step numbers: rejects duplicates
- daysPastDue can be negative (pre-due-date reminders): accepted
- Steps must be ordered by daysPastDue: validated
- Default campaign created during tenant provisioning
- Campaign update does not affect active dunning cases (snapshot on case creation)

### Task 4.2: Dunning Case Lifecycle

**What:** When an invoice becomes overdue, automatically create a `dunning_case` record linked to the invoice. The dunning case snapshots the campaign configuration at creation. Implement the dunning scheduler that triggers steps based on days past due. Auto-close cases when invoices are paid.

**Design:**

```typescript
// apps/worker/src/processors/dunning-scheduler.ts
export async function processDunningSchedule(tenantId: string): Promise<void> {
  // Find overdue invoices without active dunning cases
  const overdueInvoices = await prisma.invoice.findMany({
    where: {
      tenantId,
      status: { in: ['finalized', 'sent'] },
      dueDate: { lt: new Date() },
      amountDue: { gt: 0 },
    },
  });

  for (const invoice of overdueInvoices) {
    const existingCase = await prisma.dunningCase.findFirst({
      where: { invoiceId: invoice.id, status: 'active' },
    });
    if (!existingCase) {
      // Create new dunning case with campaign snapshot
      const campaign = await getDefaultCampaign(tenantId);
      await prisma.dunningCase.create({
        data: {
          tenantId,
          invoiceId: invoice.id,
          customerId: invoice.customerId,
          status: 'active',
          currentStep: 0,
          escalationLevel: 'friendly_reminder',
          campaignConfig: campaign,
          actions: [],
          nextActionAt: calculateNextAction(invoice.dueDate, campaign.steps[0]),
        },
      });
    }
  }

  // Process due actions for active cases
  const dueCases = await prisma.dunningCase.findMany({
    where: {
      tenantId,
      status: 'active',
      nextActionAt: { lte: new Date() },
    },
    include: { invoice: true },
  });

  for (const dunningCase of dueCases) {
    await executeDunningStep(dunningCase);
  }
}
```

**Testing:**
- Overdue invoice: dunning case auto-created
- Already-tracked invoice: no duplicate dunning case
- Step triggered on correct day (e.g., 7 days past due for step 2)
- Pre-due-date step (daysPastDue = -3): triggers 3 days before due date
- Invoice paid: dunning case auto-closed
- Invoice partially paid: dunning case remains active
- Manual pause: dunning case status set to `paused`, no further steps
- Resume paused case: next step calculated from current date
- Escalation level updates as steps progress

### Task 4.3: Dunning Email Templates

**What:** Create template-based dunning emails with merge fields for invoice details, customer name, amount due, payment link, and remittance reference. Provide default templates for each escalation level (friendly_reminder through final_notice).

**Design:**

```typescript
// apps/api/src/services/dunning-template.service.ts
const DEFAULT_TEMPLATES = {
  friendly_reminder: {
    subject: 'Friendly reminder: Invoice {{invoiceNumber}} is approaching due date',
    body: `Dear {{contactName}},

This is a friendly reminder that invoice {{invoiceNumber}} for {{currency}} {{amountDue}} is due on {{dueDate}}.

You can view and pay this invoice at: {{portalLink}}

Payment reference: {{remittanceReference}}

Thank you for your prompt attention.

Best regards,
{{tenantName}} Accounts Receivable`,
  },
  // ... standard, urgent, final_notice templates
};
```

**Testing:**
- Template renders with correct merge field values
- Missing merge field: rendered as empty string (not crash)
- HTML and plain text versions generated
- Payment link includes correct portal URL with invoice reference
- Each escalation level has a distinct default template
- Custom templates override defaults per campaign
- Email sent via same delivery infrastructure as invoice emails

### Task 4.4: Collections Worklist

**What:** Build a prioritized collections worklist API that ranks customers/invoices requiring collector attention. Rank by: days past due, amount outstanding, escalation level, and time since last collector action.

**Design:**

```typescript
// apps/api/src/routes/collections.ts
app.get('/collections/worklist', async (request) => {
  const worklist = await prisma.$queryRaw`
    SELECT
      dc.id AS dunning_case_id,
      i.invoice_number,
      i.amount_due,
      i.currency,
      i.due_date,
      CURRENT_DATE - i.due_date AS days_past_due,
      c.name AS customer_name,
      c.total_overdue AS customer_total_overdue,
      dc.escalation_level,
      dc.current_step,
      dc.next_action_at,
      dc.assigned_to
    FROM dunning_case dc
    JOIN invoice i ON i.id = dc.invoice_id
    JOIN customer c ON c.id = dc.customer_id
    WHERE dc.tenant_id = ${request.tenantId}
      AND dc.status = 'active'
    ORDER BY
      CASE dc.escalation_level
        WHEN 'legal' THEN 1
        WHEN 'final_notice' THEN 2
        WHEN 'urgent' THEN 3
        WHEN 'standard' THEN 4
        WHEN 'friendly_reminder' THEN 5
      END,
      i.amount_due DESC,
      days_past_due DESC
  `;
  return worklist;
});
```

**Testing:**
- Worklist ordered by escalation level (legal first, friendly last)
- Within same escalation level: ordered by amount descending
- Worklist includes correct days_past_due calculation
- Filter by assigned collector: shows only their accounts
- Filter by escalation level: shows only matching cases
- Paid invoices do not appear in worklist
- Customer total_overdue aggregated correctly

### Definition of Done -- Phase 4

- [ ] Dunning campaign CRUD API
- [ ] Dunning cases auto-created for overdue invoices
- [ ] Scheduled dunning step execution
- [ ] Template-based dunning emails with merge fields
- [ ] Dunning case auto-closure on payment
- [ ] Collections worklist API with priority ranking
- [ ] Manual pause/resume of dunning cases
- [ ] Dunning action history recorded in JSONB actions array
- [ ] BullMQ recurring job runs dunning scheduler every hour

---

## Phase 5: Customer Payment Portal

**Goal:** Build a self-service portal where customers can view their invoices, submit payments, flag disputes, and download PDFs. This is the buyer-facing experience.

**Duration:** 3--4 weeks

### Task 5.1: Portal Authentication (Magic Link)

**What:** Implement magic-link (passwordless email) authentication for the customer portal. Customers receive a unique link to access their invoice and payment history. No SSO dependency -- buyers should not need an account to pay invoices.

**Design:**

```typescript
// apps/web/src/app/(portal)/auth/magic-link.ts
export async function sendMagicLink(email: string, tenantId: string): Promise<void> {
  const customer = await prisma.customer.findFirst({
    where: { tenantId, billingEmail: email },
  });
  if (!customer) return; // silent fail to prevent email enumeration

  const token = crypto.randomUUID();
  await redis.set(`magic:${token}`, JSON.stringify({
    customerId: customer.id,
    tenantId,
    email,
  }), 'EX', 3600); // 1 hour expiry

  await mailer.sendMail({
    to: email,
    subject: `Your payment portal access link`,
    html: `<a href="${process.env.PORTAL_URL}/auth/verify?token=${token}">Access your invoices</a>`,
  });
}
```

**Testing:**
- Valid email sends magic link with 1-hour expiry
- Unknown email: no email sent, no error (prevents enumeration)
- Valid token: creates portal session with customer context
- Expired token: returns `401` with re-request prompt
- Used token: invalidated after first use (single-use)
- Portal session scoped to single customer (no cross-customer access)

### Task 5.2: Invoice List & Detail View

**What:** Build portal pages for customers to view their outstanding and historical invoices. Show invoice status, amount due, due date, and payment history. Provide PDF download.

**Design:**

```typescript
// apps/web/src/app/(portal)/invoices/page.tsx
export default async function PortalInvoicesPage() {
  const session = await getPortalSession();
  const invoices = await api.get(`/invoices?customerId=${session.customerId}`);

  return (
    <div>
      <h1>Your Invoices</h1>
      <Tabs defaultValue="outstanding">
        <TabsList>
          <TabsTrigger value="outstanding">Outstanding</TabsTrigger>
          <TabsTrigger value="paid">Paid</TabsTrigger>
          <TabsTrigger value="all">All</TabsTrigger>
        </TabsList>
        <TabsContent value="outstanding">
          <InvoiceTable invoices={invoices.filter(i => i.amountDue > 0)} showPayButton />
        </TabsContent>
        {/* ... */}
      </Tabs>
    </div>
  );
}
```

**Testing:**
- Portal shows only invoices for the authenticated customer
- Outstanding tab shows only unpaid/partially paid invoices
- Paid tab shows fully paid invoices
- Invoice detail page shows line items, payment history, and delivery status
- PDF download returns correct invoice PDF
- Portal does not expose internal fields (audit log, AI predictions, tenant config)

### Task 5.3: Online Payment Submission

**What:** Integrate Stripe (or payment provider abstraction) for online invoice payment. Customers can pay outstanding invoices via credit card or bank transfer from the portal. On successful payment, auto-allocate to the invoice.

**Design:**

```typescript
// apps/api/src/services/portal-payment.service.ts
export class PortalPaymentService {
  async createPaymentIntent(invoiceId: string, customerId: string): Promise<PaymentIntent> {
    const invoice = await prisma.invoice.findFirst({
      where: { id: invoiceId, customerId, amountDue: { gt: 0 } },
    });
    if (!invoice) throw new NotFoundError('Invoice not found');

    const intent = await stripe.paymentIntents.create({
      amount: Math.round(Number(invoice.amountDue) * 100), // cents
      currency: invoice.currency.toLowerCase(),
      metadata: { invoiceId: invoice.id, tenantId: invoice.tenantId },
    });

    return intent;
  }

  async handlePaymentWebhook(event: Stripe.Event): Promise<void> {
    if (event.type === 'payment_intent.succeeded') {
      const intent = event.data.object as Stripe.PaymentIntent;
      const { invoiceId, tenantId } = intent.metadata;

      // Create payment record and auto-allocate
      const payment = await paymentService.create(tenantId, {
        customerId: intent.metadata.customerId,
        amount: intent.amount / 100,
        currency: intent.currency.toUpperCase(),
        paymentMethod: 'credit_card',
        reference: intent.id,
      });

      await cashApplicationService.allocate(tenantId, payment.id, [{
        invoiceId,
        amount: intent.amount / 100,
        type: 'payment',
      }]);
    }
  }
}
```

**Testing:**
- Create payment intent for outstanding invoice: returns Stripe client secret
- Payment intent amount matches invoice amountDue (in cents)
- Successful Stripe payment: webhook creates payment record
- Successful payment: invoice auto-allocated and status transitions correctly
- Failed Stripe payment: no payment record created
- Duplicate webhook delivery: handled idempotently (no double payment)
- Partial payment: customer can choose amount to pay
- Zero-amount invoice: payment button hidden

### Task 5.4: Dispute Flagging from Portal

**What:** Allow customers to flag invoice disputes from the portal. Customer selects dispute category, enters description, and optionally attaches documents. Creates a `dispute` record visible to both the AR team and the customer.

**Design:**

```typescript
// apps/web/src/app/(portal)/invoices/[id]/dispute/page.tsx
const DisputeFormSchema = z.object({
  category: z.enum([
    'pricing_error', 'quantity_discrepancy', 'delivery_issue',
    'quality_defect', 'duplicate_invoice', 'unauthorized_charge', 'other',
  ]),
  description: z.string().min(10).max(2000),
  attachments: z.array(z.string()).optional(), // file upload references
});
```

**Testing:**
- Submit dispute with valid category and description: creates dispute record
- Dispute linked to correct invoice and customer
- Dispute status defaults to `open`
- AR team can see dispute in their dashboard
- Customer can see dispute status in portal
- Customer can add comments to existing disputes
- Attachment upload: file stored securely, reference in dispute comments JSONB
- Dispute on a paid invoice: allowed (post-payment disputes are valid in AR)

### Definition of Done -- Phase 5

- [ ] Magic-link authentication for customer portal
- [ ] Invoice list with outstanding/paid/all tabs
- [ ] Invoice detail with line items and payment history
- [ ] PDF download from portal
- [ ] Online payment via Stripe with auto-allocation
- [ ] Dispute creation from portal with category and description
- [ ] Portal scoped to authenticated customer only
- [ ] Mobile-responsive portal layout

---

## Phase 6: AI -- Payment Prediction

**Goal:** Build the ML pipeline for predicting which invoices will be paid late. Train a gradient-boosted model on historical payment data. Surface predictions in the collections worklist and AR aging report.

**Duration:** 3--4 weeks

### Task 6.1: AI Provider Abstraction Layer

**What:** Create a provider-agnostic AI interface that supports both hosted APIs (Anthropic Claude, OpenAI) and local model inference (ONNX Runtime). This abstraction is used by all subsequent AI phases (prediction, cash application, dunning generation).

**Design:**

```typescript
// packages/ai-providers/src/index.ts
export interface AIProvider {
  generateText(prompt: string, options?: GenerateOptions): Promise<string>;
  classifyText(text: string, categories: string[]): Promise<ClassificationResult>;
}

export interface MLModelRunner {
  predict(features: number[][]): Promise<number[][]>;
  getModelInfo(): ModelInfo;
}

export interface AIProviderConfig {
  textGeneration: {
    provider: 'anthropic' | 'openai' | 'local';
    model: string;
    apiKey?: string;
  };
  mlInference: {
    provider: 'onnx' | 'remote';
    modelPath?: string;
    endpoint?: string;
  };
}

// ONNX Runtime runner for local prediction models
export class OnnxModelRunner implements MLModelRunner {
  private session: ort.InferenceSession | null = null;

  async loadModel(modelPath: string): Promise<void> {
    this.session = await ort.InferenceSession.create(modelPath);
  }

  async predict(features: number[][]): Promise<number[][]> {
    const tensor = new ort.Tensor('float32', features.flat(), [features.length, features[0].length]);
    const results = await this.session!.run({ input: tensor });
    return Array.from(results.output.data as Float32Array).map(v => [v]);
  }
}
```

**Testing:**
- Anthropic provider: sends prompt, returns generated text
- OpenAI provider: sends prompt, returns generated text
- ONNX runner: loads model file, runs inference on feature vector
- Provider config selects correct provider at runtime
- Missing API key: throws configuration error on init, not at inference time
- Timeout handling: provider calls timeout after configurable duration
- Provider interface is identical regardless of backend

### Task 6.2: Feature Engineering for Payment Prediction

**What:** Build the feature extraction pipeline that computes predictive features for each invoice. Features include: customer historical average days to pay, invoice amount relative to customer average, customer payment count (last 12 months), dispute count (last 12 months), credit risk tier, days since last payment, and invoice line count.

**Design:**

```typescript
// apps/api/src/ai/features/payment-prediction.features.ts
export class PaymentPredictionFeatureExtractor {
  async extractFeatures(tenantId: string, invoiceId: string): Promise<FeatureVector> {
    const invoice = await prisma.invoice.findUniqueOrThrow({
      where: { id: invoiceId },
      include: { customer: true },
    });

    // Customer historical payment behavior
    const paymentHistory = await prisma.$queryRaw`
      SELECT
        AVG(EXTRACT(DAY FROM (p.payment_date - i.due_date))) AS avg_days_late,
        COUNT(*) AS payment_count_12m,
        STDDEV(EXTRACT(DAY FROM (p.payment_date - i.due_date))) AS stddev_days_late
      FROM payment_allocation pa
      JOIN payment p ON p.id = pa.payment_id
      JOIN invoice i ON i.id = pa.invoice_id
      WHERE i.customer_id = ${invoice.customerId}
        AND p.payment_date > NOW() - INTERVAL '12 months'
    `;

    const disputeCount = await prisma.dispute.count({
      where: { customerId: invoice.customerId, raisedAt: { gt: subMonths(new Date(), 12) } },
    });

    const lines = JSON.parse(invoice.lines as string);

    return {
      historicalAvgDaysLate: paymentHistory[0]?.avg_days_late ?? 0,
      paymentCount12m: paymentHistory[0]?.payment_count_12m ?? 0,
      stddevDaysLate: paymentHistory[0]?.stddev_days_late ?? 0,
      invoiceAmount: Number(invoice.total),
      invoiceLineCount: lines.length,
      creditRiskTier: riskTierToNumeric(invoice.customer.creditRiskTier),
      disputeCount12m: disputeCount,
      daysSinceLastPayment: invoice.customer.lastPaymentDate
        ? differenceInDays(new Date(), invoice.customer.lastPaymentDate)
        : 365,
      customerTotalOutstanding: Number(invoice.customer.totalOutstanding),
    };
  }
}
```

**Testing:**
- New customer (no history): features default to zero/neutral values
- Customer with 10 payments: avg_days_late calculated correctly
- Customer with disputes: dispute_count_12m reflects only last 12 months
- Feature vector has consistent length regardless of customer history
- Feature extraction completes in < 100ms for a single invoice
- Batch extraction for 100 invoices completes in < 5s

### Task 6.3: Model Training Pipeline

**What:** Build a training pipeline that extracts labeled training data (historical invoices with actual payment dates), trains a gradient-boosted model (XGBoost), evaluates accuracy, and exports to ONNX format for inference. Training runs as a scheduled job (weekly) or on-demand.

**Design:**

```typescript
// apps/worker/src/processors/train-payment-model.ts
export async function trainPaymentPredictionModel(tenantId: string): Promise<void> {
  // Extract training data: invoices that have been paid (known outcome)
  const trainingData = await extractTrainingData(tenantId);

  // Label: 1 = paid on time, 0 = paid late (> 5 days past due)
  const labels = trainingData.map(d => d.actualDaysLate <= 5 ? 1 : 0);
  const features = trainingData.map(d => d.featureVector);

  // Train/test split (80/20)
  const splitIdx = Math.floor(features.length * 0.8);
  const trainFeatures = features.slice(0, splitIdx);
  const trainLabels = labels.slice(0, splitIdx);
  const testFeatures = features.slice(splitIdx);
  const testLabels = labels.slice(splitIdx);

  // Train XGBoost model (via Python subprocess or xgboost-node)
  const model = await trainXGBoost(trainFeatures, trainLabels, {
    maxDepth: 6,
    eta: 0.1,
    nEstimators: 200,
    objective: 'binary:logistic',
  });

  // Evaluate
  const predictions = await model.predict(testFeatures);
  const accuracy = calculateAccuracy(predictions, testLabels);
  const auc = calculateAUC(predictions, testLabels);

  // Export to ONNX
  const onnxPath = await exportToOnnx(model, `payment-prediction-${tenantId}`);

  // Register model
  await prisma.aiModelRegistry.create({
    data: {
      tenantId,
      modelType: 'payment_prediction',
      modelVersion: `v${Date.now()}`,
      metrics: { accuracy, auc, trainingSamples: trainFeatures.length },
      modelArtifact: onnxPath,
      trainedAt: new Date(),
    },
  });
}
```

**Testing:**
- Training with 500+ labeled invoices: model trains successfully
- Training with < 50 invoices: returns warning, falls back to heuristic model
- Test accuracy > 70% on held-out test set (min viable threshold)
- ONNX export produces loadable model file
- Model version registered in ai_model_registry table
- New model does not auto-activate (requires manual promotion)
- Training job logs metrics for monitoring

### Task 6.4: Prediction Scoring & Integration

**What:** Run payment prediction scoring at invoice finalization and on a nightly batch for all open invoices. Store predictions in the `ai_predictions` JSONB field on invoices. Surface risk tier in collections worklist and aging report.

**Design:**

```typescript
// apps/api/src/ai/payment-prediction.service.ts
export class PaymentPredictionService {
  async scoreInvoice(tenantId: string, invoiceId: string): Promise<PredictionResult> {
    const features = await this.featureExtractor.extractFeatures(tenantId, invoiceId);
    const featureVector = Object.values(features);

    const activeModel = await prisma.aiModelRegistry.findFirst({
      where: { tenantId, modelType: 'payment_prediction', isActive: true },
    });

    let probability: number;
    if (activeModel) {
      const runner = new OnnxModelRunner();
      await runner.loadModel(activeModel.modelArtifact!);
      [[probability]] = await runner.predict([featureVector]);
    } else {
      // Heuristic fallback: use historical avg days late
      probability = this.heuristicScore(features);
    }

    const riskTier = this.classifyRisk(probability);

    // Store prediction on invoice
    await prisma.invoice.update({
      where: { id: invoiceId },
      data: {
        aiPredictions: {
          payment_prediction: {
            probabilityOnTime: probability,
            predictedPayDate: this.estimatePayDate(features, probability),
            riskTier,
            modelVersion: activeModel?.modelVersion || 'heuristic',
            predictedAt: new Date().toISOString(),
            features,
          },
        },
      },
    });

    return { probability, riskTier };
  }

  private classifyRisk(probability: number): string {
    if (probability >= 0.8) return 'low';
    if (probability >= 0.5) return 'medium';
    if (probability >= 0.2) return 'high';
    return 'critical';
  }
}
```

**Testing:**
- Finalized invoice: prediction scored automatically
- Prediction stored in `ai_predictions` JSONB on invoice
- Risk tier classification: probability 0.85 = `low`, 0.32 = `high`, 0.1 = `critical`
- Collections worklist includes risk tier and sorts by it
- Aging report includes prediction-based risk summary
- No active model: heuristic fallback produces reasonable scores
- Batch scoring: 1000 invoices scored in < 60 seconds
- Model version tracked with each prediction for audit

### Definition of Done -- Phase 6

- [ ] AI provider abstraction layer supporting Anthropic, OpenAI, and ONNX
- [ ] Feature extraction pipeline with 9+ predictive features
- [ ] Training pipeline: extract data, train XGBoost, evaluate, export ONNX
- [ ] Heuristic fallback when no trained model exists
- [ ] Prediction scoring at invoice finalization
- [ ] Nightly batch scoring for all open invoices
- [ ] Predictions stored in invoice `ai_predictions` JSONB
- [ ] Risk tier surfaced in collections worklist and aging report
- [ ] Model registry tracks training metrics and active model version

---

## Phase 7: AI -- Cash Application

**Goal:** Add AI-powered payment-to-invoice matching for unstructured remittances. LLM extracts invoice references from email text and PDF attachments. ML model provides fuzzy matching when deterministic rules fail.

**Duration:** 3--4 weeks

### Task 7.1: Remittance Text Extraction via LLM

**What:** Use an LLM (Claude or GPT) to extract structured payment data from unstructured remittance advice: email bodies, PDF attachments, and free-text bank statement narratives. Extract: invoice numbers, amounts, customer name, and payment references.

**Design:**

```typescript
// apps/api/src/ai/cash-application/remittance-extractor.ts
export class RemittanceExtractor {
  private ai: AIProvider;

  async extractFromText(text: string): Promise<ExtractedRemittance> {
    const prompt = `You are an accounts receivable specialist. Extract payment remittance details from the following text.

Return a JSON object with:
- invoiceReferences: array of invoice numbers mentioned (e.g., "INV-2026-0042")
- amounts: array of {reference: string, amount: number} if individual invoice amounts are specified
- totalAmount: the total payment amount if mentioned
- payerName: the name of the paying company
- paymentDate: payment date if mentioned (ISO format)
- notes: any additional relevant notes

Text:
${text}

Respond with JSON only, no explanation.`;

    const response = await this.ai.generateText(prompt, { temperature: 0 });
    return JSON.parse(response);
  }

  async extractFromPdf(pdfBuffer: Buffer): Promise<ExtractedRemittance> {
    const text = await this.pdfToText(pdfBuffer);
    return this.extractFromText(text);
  }
}
```

**Testing:**
- Email with "Please find attached payment for INV-2026-0042": extracts invoice reference
- Email with multiple invoices and amounts: extracts all references and amounts
- PDF remittance advice: text extracted and parsed correctly
- Ambiguous text: returns partial extraction with confidence indicators
- Non-English remittance (German, French): extracts correctly
- Malformed text: returns empty extraction, not an error
- LLM token usage tracked per extraction for cost monitoring

### Task 7.2: AI-Powered Fuzzy Matching

**What:** When deterministic rules (Phase 3.5) cannot match a bank entry, use the LLM-extracted remittance data combined with an ML similarity model to suggest probable matches. Present suggestions to the collector with confidence scores for review.

**Design:**

```typescript
// apps/api/src/ai/cash-application/ai-matcher.ts
export class AICashApplicationMatcher {
  async suggestMatches(tenantId: string, entryId: string): Promise<MatchSuggestion[]> {
    const entry = await prisma.bankStatementEntry.findUniqueOrThrow({ where: { id: entryId } });

    // Step 1: Extract structured data from unstructured remittance info
    const extracted = await this.remittanceExtractor.extractFromText(
      [entry.remittanceInfo, entry.debtorName].filter(Boolean).join(' ')
    );

    // Step 2: Find candidate invoices
    const candidates = await this.findCandidateInvoices(tenantId, entry, extracted);

    // Step 3: Score each candidate
    const scored = candidates.map(invoice => ({
      invoiceId: invoice.id,
      invoiceNumber: invoice.invoiceNumber,
      confidence: this.calculateMatchScore(entry, invoice, extracted),
      reasons: this.explainMatch(entry, invoice, extracted),
    }));

    return scored.sort((a, b) => b.confidence - a.confidence).slice(0, 5);
  }

  private calculateMatchScore(entry: BankStatementEntry, invoice: Invoice, extracted: ExtractedRemittance): number {
    let score = 0;
    // Reference match (from LLM extraction)
    if (extracted.invoiceReferences.includes(invoice.invoiceNumber)) score += 0.5;
    // Amount match
    if (Math.abs(entry.amount - Number(invoice.amountDue)) < 0.01) score += 0.3;
    // Customer name similarity
    if (this.nameSimilarity(entry.debtorName, invoice.customer.name) > 0.8) score += 0.15;
    // Recency (more recent invoices preferred)
    score += 0.05 * Math.max(0, 1 - differenceInDays(new Date(), invoice.dueDate) / 365);
    return Math.min(score, 1.0);
  }
}
```

**Testing:**
- Bank entry with LLM-extracted invoice reference: top suggestion matches correct invoice with confidence > 0.8
- Bank entry with partial reference (missing prefix): fuzzy match still finds correct invoice
- Bank entry matching amount but no reference: suggests invoice with correct amount
- Multiple possible matches: returns top 5 ranked by confidence
- Match explanation includes human-readable reasons
- Auto-accept threshold: matches above 0.95 confidence auto-applied (configurable)
- Below threshold: presented to collector for manual review
- Performance: suggestion generation < 3 seconds per entry

### Task 7.3: Cash Application Dashboard

**What:** Build a dashboard for collectors to review AI match suggestions, accept/reject matches, and manually allocate exceptions. Show match confidence, explanation, and alternative suggestions.

**Design:**

```typescript
// apps/web/src/app/(dashboard)/cash-application/page.tsx
// UI shows:
// - Unmatched bank entries queue (sorted by amount descending)
// - For each entry: AI-suggested matches with confidence bars
// - One-click accept for high-confidence matches
// - Manual search and allocate for exceptions
// - Statistics: auto-match rate, AI-match rate, manual rate
```

**Testing:**
- Dashboard loads unmatched entries for the tenant
- AI suggestions displayed with confidence percentage and explanation
- Accept suggestion: creates payment allocation, updates invoice
- Reject suggestion: entry remains in queue, suggestion dismissed
- Manual search: finds invoices by number, customer, or amount
- Manual allocation: creates payment allocation with `match_method = 'manual'`
- Auto-match rate statistic calculated correctly
- Dashboard refreshes without full page reload

### Definition of Done -- Phase 7

- [ ] LLM remittance extraction from email text and PDF
- [ ] AI fuzzy matching with confidence scoring and explanation
- [ ] Auto-accept for high-confidence matches (configurable threshold)
- [ ] Cash application dashboard with accept/reject/manual workflow
- [ ] Match statistics: auto rate, AI rate, manual rate
- [ ] AI match confidence and method tracked in payment_allocation
- [ ] Integration tests with sample CAMT.053 + unstructured remittances

---

## Phase 8: AI -- Dunning Personalisation

**Goal:** Replace fixed dunning templates with AI-generated, customer-specific dunning content. The LLM selects tone, adjusts messaging, and optionally offers early-payment incentives based on customer relationship history and payment prediction.

**Duration:** 2--3 weeks

### Task 8.1: AI Dunning Content Generation

**What:** Integrate the LLM (from Phase 6.1 abstraction) to generate personalised dunning emails. The prompt includes: customer payment history, relationship duration, current risk tier, invoice details, previous dunning actions and their outcomes, and the desired escalation level.

**Design:**

```typescript
// apps/api/src/ai/dunning/ai-dunning.service.ts
export class AIDunningService {
  async generateDunningMessage(dunningCase: DunningCaseWithRelations): Promise<DunningMessage> {
    const context = await this.buildContext(dunningCase);

    const prompt = `You are an accounts receivable specialist writing a collection email. Generate a professional email that is appropriate for the customer's situation.

Customer Context:
- Company: ${context.customerName}
- Contact: ${context.contactName} (${context.contactRole})
- Relationship duration: ${context.relationshipMonths} months
- Average days to pay: ${context.avgDaysToPay}
- Current risk tier: ${context.riskTier}
- Total outstanding: ${context.currency} ${context.totalOutstanding}

Invoice Details:
- Invoice: ${context.invoiceNumber}
- Amount due: ${context.currency} ${context.amountDue}
- Days past due: ${context.daysPastDue}
- Payment reference: ${context.remittanceReference}

Escalation Level: ${context.escalationLevel}
Previous Actions: ${context.previousActionsCount} reminders sent, last on ${context.lastActionDate}

Generate a JSON response with:
- subject: email subject line
- body: email body (plain text)
- tone: the tone used (friendly, firm, urgent, empathetic)
- earlyPaymentOffer: optional discount offer if appropriate (null if not)

Respond with JSON only.`;

    const response = await this.ai.generateText(prompt, { temperature: 0.3 });
    return JSON.parse(response);
  }
}
```

**Testing:**
- Friendly reminder (low risk, 5 days past due): tone is "friendly", no discount offer
- Urgent level (high risk, 45 days past due): tone is "urgent" or "firm"
- Long-term customer (36+ months, normally on-time): tone is "empathetic"
- High-value invoice (top 10% by amount): includes escalation to account manager
- Generated subject line < 100 characters
- Generated body includes invoice number, amount, and payment reference
- Content does not include internal information (risk tier, AI predictions)
- Early payment offer only suggested for medium-risk customers (not low or critical)
- Content is grammatically correct and professional

### Task 8.2: AI vs Template A/B Testing

**What:** Implement an A/B testing framework that randomly assigns dunning cases to AI-generated or template-based content. Track outcomes (payment received, response received, time to payment) to measure AI dunning effectiveness.

**Design:**

```typescript
// apps/api/src/ai/dunning/ab-test.service.ts
export class DunningABTestService {
  async assignVariant(dunningCaseId: string): Promise<'ai' | 'template'> {
    // 50/50 split by default, configurable per tenant
    const variant = Math.random() < 0.5 ? 'ai' : 'template';

    await prisma.dunningCase.update({
      where: { id: dunningCaseId },
      data: {
        metadata: { abTestVariant: variant, assignedAt: new Date().toISOString() },
      },
    });

    return variant;
  }

  async getTestResults(tenantId: string): Promise<ABTestResults> {
    // Compare payment rates, response rates, and time-to-payment
    // between AI and template variants
  }
}
```

**Testing:**
- 50/50 split verified over 100+ assignments (chi-squared test)
- AI variant: content generated via LLM
- Template variant: content from default templates
- Payment outcome tracked for both variants
- Results API returns per-variant metrics: payment rate, avg days to pay, response rate
- A/B test can be disabled (100% AI or 100% template)

### Definition of Done -- Phase 8

- [ ] AI dunning content generation with customer context
- [ ] Tone selection appropriate to escalation level and customer profile
- [ ] Early payment offer suggestions for medium-risk customers
- [ ] A/B testing framework for AI vs template dunning
- [ ] Outcome tracking (payment rate, time to payment) by variant
- [ ] AI-generated flag stored in dunning action history
- [ ] Content review queue for compliance teams (optional manual approval)

---

## Phase 9: Disputes & Deductions

**Goal:** Build structured dispute management with AI-powered classification. Track disputes from creation through resolution, including credit notes and write-offs.

**Duration:** 2--3 weeks

### Task 9.1: Dispute Management API

**What:** Full dispute lifecycle API: create, assign, classify, add comments, resolve (accept/reject/partial), and close. Support both customer-initiated (from portal, Phase 5.4) and internal disputes. Link disputes to invoices and credit notes.

**Design:**

```typescript
// apps/api/src/routes/disputes.ts
app.post('/disputes/:id/resolve', {
  preHandler: [requireRole('admin', 'ar_manager')],
}, async (request) => {
  const { outcome, amount, notes } = request.body;
  // outcome: 'accepted' | 'rejected' | 'partial'

  const dispute = await disputeService.resolve(request.tenantId, request.params.id, {
    outcome,
    amount: outcome === 'rejected' ? 0 : amount,
    notes,
    resolvedBy: request.user.id,
  });

  // If accepted or partial: create credit note linked to original invoice
  if (outcome !== 'rejected' && amount > 0) {
    await invoiceService.createCreditNote(request.tenantId, {
      originalInvoiceId: dispute.invoiceId,
      amount,
      reason: `Dispute ${dispute.disputeNumber} - ${dispute.category}`,
    });
  }

  return dispute;
});
```

**Testing:**
- Create dispute: linked to invoice and customer
- Assign dispute to collector: assignedTo updated
- Add comment from internal user: appended to comments JSONB
- Add comment from customer (via portal): appended with author_type = 'customer'
- Resolve as accepted: credit note created, invoice amount_due reduced
- Resolve as rejected: no credit note, dispute closed
- Resolve as partial: credit note for partial amount, dispute closed
- Re-open resolved dispute: status reverts to `under_review`
- Dispute analytics: count by category, average resolution time

### Task 9.2: AI Dispute Classification

**What:** Use LLM to auto-classify dispute descriptions into categories (pricing_error, quantity_discrepancy, delivery_issue, quality_defect, duplicate_invoice, unauthorized_charge). Provide classification confidence and store in `ai_classification` JSONB.

**Design:**

```typescript
// apps/api/src/ai/dispute-classification.service.ts
export class DisputeClassificationService {
  async classify(description: string): Promise<ClassificationResult> {
    const result = await this.ai.classifyText(description, [
      'pricing_error',
      'quantity_discrepancy',
      'delivery_issue',
      'quality_defect',
      'duplicate_invoice',
      'unauthorized_charge',
      'other',
    ]);

    return {
      category: result.topCategory,
      confidence: result.confidence,
      alternativeCategories: result.alternatives,
      modelVersion: this.ai.getModelInfo().version,
    };
  }
}
```

**Testing:**
- "We were quoted $145 per unit but invoiced at $150": classified as `pricing_error`
- "We only received 8 cartons, not 10": classified as `quantity_discrepancy`
- "Items arrived damaged": classified as `quality_defect`
- "This invoice was already paid last month": classified as `duplicate_invoice`
- Ambiguous description: top category confidence < 0.5, alternatives provided
- Classification stored in dispute `ai_classification` JSONB
- High-confidence classifications (> 0.85) auto-applied; lower requires human review

### Task 9.3: Dispute Pattern Analysis

**What:** Aggregate dispute data to surface systemic patterns: which product lines, customers, or regions generate the most disputes, and by which category. This turns AR data into operational intelligence.

**Design:**

```typescript
// apps/api/src/routes/analytics/dispute-patterns.ts
app.get('/analytics/dispute-patterns', async (request) => {
  const patterns = await prisma.$queryRaw`
    SELECT
      d.category,
      COUNT(*) AS dispute_count,
      SUM(d.amount) AS total_disputed,
      AVG(EXTRACT(DAY FROM (d.resolved_at - d.raised_at))) AS avg_resolution_days,
      jsonb_agg(DISTINCT c.name) FILTER (WHERE d.amount > 1000) AS top_customers
    FROM dispute d
    JOIN customer c ON c.id = d.customer_id
    WHERE d.tenant_id = ${request.tenantId}
      AND d.raised_at > NOW() - INTERVAL '12 months'
    GROUP BY d.category
    ORDER BY dispute_count DESC
  `;
  return patterns;
});
```

**Testing:**
- Pattern report shows count and total amount by dispute category
- Average resolution time calculated correctly
- Top customers by dispute volume surfaced
- 12-month rolling window filters old disputes
- Empty disputes: returns empty array, not error

### Definition of Done -- Phase 9

- [ ] Full dispute lifecycle API (create, assign, comment, resolve, close)
- [ ] Credit note generation on accepted/partial disputes
- [ ] AI dispute classification with confidence scoring
- [ ] Customer-facing dispute view in portal
- [ ] Dispute pattern analysis API
- [ ] Integration with invoice amount_due on resolution

---

## Phase 10: E-Invoicing (PEPPOL / UBL)

**Goal:** Generate and deliver UBL 2.1 e-invoices compliant with EN 16931 and PEPPOL BIS Billing 3.0. Integrate with a PEPPOL Access Point (Storecove) for delivery via the PEPPOL network.

**Duration:** 3--4 weeks

### Task 10.1: UBL 2.1 Invoice Document Generation

**What:** Generate UBL 2.1 XML invoices from internal invoice data. Map all EN 16931 mandatory business groups (BG-1 through BG-30) to UBL elements. Support country-specific extensions (XRechnung for Germany, Factur-X for France).

**Design:**

```typescript
// packages/einvoice/src/ubl-generator.ts
export class UBLInvoiceGenerator {
  generate(invoice: InvoiceWithRelations): string {
    const doc = xmlBuilder.create({
      'ubl:Invoice': {
        '@xmlns:ubl': 'urn:oasis:names:specification:ubl:schema:xsd:Invoice-2',
        '@xmlns:cac': 'urn:oasis:names:specification:ubl:schema:xsd:CommonAggregateComponents-2',
        '@xmlns:cbc': 'urn:oasis:names:specification:ubl:schema:xsd:CommonBasicComponents-2',
        'cbc:CustomizationID': 'urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:billing:3.0',
        'cbc:ProfileID': 'urn:fdc:peppol.eu:2017:poacc:billing:01:1.0',
        'cbc:ID': invoice.invoiceNumber,
        'cbc:IssueDate': invoice.issueDate,
        'cbc:DueDate': invoice.dueDate,
        'cbc:InvoiceTypeCode': '380', // Commercial invoice
        'cbc:DocumentCurrencyCode': invoice.currency,
        'cac:AccountingSupplierParty': this.buildSupplierParty(invoice.tenant),
        'cac:AccountingCustomerParty': this.buildCustomerParty(invoice.customer),
        'cac:PaymentMeans': this.buildPaymentMeans(invoice),
        'cac:TaxTotal': this.buildTaxTotal(invoice),
        'cac:LegalMonetaryTotal': this.buildMonetaryTotal(invoice),
        'cac:InvoiceLine': invoice.lines.map(line => this.buildInvoiceLine(line)),
      },
    });
    return doc.end({ prettyPrint: true });
  }
}
```

**Testing:**
- Generated UBL validates against UBL 2.1 XSD schema
- Generated UBL passes EN 16931 Schematron validation rules
- All EN 16931 mandatory fields present (BG-1 to BG-30 as applicable)
- Multi-line invoice generates correct InvoiceLine elements
- Tax breakdown calculates correctly per EN 16931 BG-23
- German XRechnung: includes BuyerReference (BT-10) and Leitweg-ID
- Currency codes follow ISO 4217
- Country codes follow ISO 3166

### Task 10.2: PEPPOL Access Point Integration (Storecove)

**What:** Integrate with Storecove's REST API to deliver UBL invoices via the PEPPOL network. Register sender and recipient PEPPOL identifiers. Track delivery status (accepted, delivered, failed).

**Design:**

```typescript
// packages/einvoice/src/peppol-delivery.ts
export class PeppolDeliveryService {
  private storecoveClient: StorecoveClient;

  async deliverInvoice(invoice: InvoiceWithRelations): Promise<PeppolDeliveryResult> {
    const ublXml = this.ublGenerator.generate(invoice);

    const response = await this.storecoveClient.sendInvoice({
      legalEntityId: invoice.tenant.config.peppol?.legalEntityId,
      document: {
        documentType: 'invoice',
        rawDocumentData: {
          document: Buffer.from(ublXml).toString('base64'),
          parseStrategy: 'ubl',
        },
      },
      routing: {
        receiverIdentifier: invoice.customer.identifiers?.peppolId,
        receiverScheme: 'iso6523-actorid-upis',
      },
    });

    // Update delivery status
    await this.updateDeliveryChannel(invoice.id, {
      channel: 'peppol',
      status: 'sent',
      peppolDocId: response.guid,
      sentAt: new Date().toISOString(),
    });

    return response;
  }
}
```

**Testing:**
- Invoice delivered to valid PEPPOL recipient: status `delivered`
- Invalid PEPPOL endpoint: status `failed` with error message
- Storecove API unavailable: retry with backoff, status remains `pending`
- Delivery receipt webhook updates status from `sent` to `delivered`
- Non-PEPPOL customer: PEPPOL delivery option not available
- PEPPOL document ID stored for reference

### Definition of Done -- Phase 10

- [ ] UBL 2.1 invoice generation passing EN 16931 validation
- [ ] PEPPOL delivery via Storecove API
- [ ] Country-specific extensions (XRechnung, Factur-X) supported
- [ ] Delivery status tracking (sent, delivered, failed)
- [ ] PEPPOL endpoint validation before sending
- [ ] Fallback to email delivery when PEPPOL fails

---

## Phase 11: ERP Connectors

**Goal:** Build bidirectional synchronization with the ERPs the mid-market uses: ERPNext, NetSuite, and QuickBooks. Sync customers, invoices, and payments.

**Duration:** 3--4 weeks

### Task 11.1: ERP Connector Interface

**What:** Define a generic ERP connector interface that all connectors implement. Connectors handle: authentication, customer sync (inbound), invoice sync (outbound), payment sync (bidirectional), and error recovery.

**Design:**

```typescript
// packages/erp-connectors/src/interface.ts
export interface ERPConnector {
  name: string;
  authenticate(config: ERPConnectionConfig): Promise<void>;
  testConnection(): Promise<{ ok: boolean; message: string }>;

  // Inbound: ERP -> AR platform
  syncCustomers(since?: Date): Promise<SyncResult<CustomerSyncRecord>>;
  syncPayments(since?: Date): Promise<SyncResult<PaymentSyncRecord>>;

  // Outbound: AR platform -> ERP
  pushInvoice(invoice: Invoice): Promise<ExternalReference>;
  pushPayment(payment: Payment): Promise<ExternalReference>;

  // Bidirectional
  reconcile(entityType: string): Promise<ReconciliationResult>;
}
```

**Testing:**
- Interface contract: all methods defined with correct signatures
- SyncResult includes success count, failure count, and error details
- ExternalReference includes ERP-side ID for cross-reference

### Task 11.2: ERPNext Connector

**What:** Implement the ERPConnector for ERPNext using its REST API (`/api/resource/`). Sync: customers, sales invoices, and payment entries.

**Testing:**
- Authenticate with ERPNext API key: connection test passes
- Sync customers: creates/updates customer records with external_id mapping
- Push invoice: creates Sales Invoice doctype in ERPNext
- Sync payment: maps ERPNext Payment Entry to local payment record
- Handle ERPNext rate limiting (429 response): retry with backoff

### Task 11.3: NetSuite Connector

**What:** Implement the ERPConnector for NetSuite using SuiteTalk REST API. Authenticate via OAuth 2.0. Sync: customers, invoices, and customer payments.

**Testing:**
- OAuth 2.0 authentication flow completes
- Sync customers via SuiteQL: `SELECT * FROM customer WHERE lastModifiedDate > :since`
- Push invoice: creates Invoice record via REST
- Handle NetSuite concurrency limits: queue and retry

### Task 11.4: QuickBooks Connector

**What:** Implement the ERPConnector for QuickBooks Online using the Intuit API. Authenticate via OAuth 2.0. Sync: customers, invoices, and payments.

**Testing:**
- OAuth 2.0 flow with QuickBooks sandbox
- Sync customers: maps QuickBooks Customer to internal format
- Push invoice: creates QuickBooks Invoice
- Webhook integration for real-time payment notifications

### Definition of Done -- Phase 11

- [ ] Generic ERPConnector interface implemented
- [ ] ERPNext connector with customer/invoice/payment sync
- [ ] NetSuite connector with OAuth and SuiteTalk REST
- [ ] QuickBooks connector with OAuth and Intuit API
- [ ] Bidirectional reconciliation for all connectors
- [ ] ERP sync log tracking success/failure per run
- [ ] Connection test API for setup validation
- [ ] Retry and error recovery for transient failures

---

## Phase 12: Analytics, Forecasting & Credit Management

**Goal:** Build cash flow forecasting, DSO trend analytics, dunning effectiveness reporting, and external credit bureau integration. This is the final phase that surfaces the full intelligence layer.

**Duration:** 3--4 weeks

### Task 12.1: Cash Flow Forecasting

**What:** Predict daily and weekly cash inflows from the AR pipeline. Combine payment prediction scores (Phase 6) with invoice amounts and due dates to generate probabilistic cash flow forecasts with confidence intervals.

**Design:**

```typescript
// apps/api/src/services/cash-forecast.service.ts
export class CashForecastService {
  async generateForecast(tenantId: string, horizonDays: number): Promise<CashForecast[]> {
    const openInvoices = await prisma.invoice.findMany({
      where: { tenantId, status: { notIn: ['draft', 'voided', 'paid', 'written_off'] }, amountDue: { gt: 0 } },
    });

    const dailyForecasts: Map<string, { expected: number; low: number; high: number }> = new Map();

    for (const invoice of openInvoices) {
      const prediction = invoice.aiPredictions?.payment_prediction;
      const predictedPayDate = prediction?.predictedPayDate || invoice.dueDate;
      const probability = prediction?.probabilityOnTime || 0.7;

      const dateKey = predictedPayDate.toISOString().split('T')[0];
      const existing = dailyForecasts.get(dateKey) || { expected: 0, low: 0, high: 0 };

      existing.expected += Number(invoice.amountDue) * probability;
      existing.low += Number(invoice.amountDue) * Math.max(0, probability - 0.2);
      existing.high += Number(invoice.amountDue) * Math.min(1, probability + 0.2);

      dailyForecasts.set(dateKey, existing);
    }

    return Array.from(dailyForecasts.entries()).map(([date, values]) => ({
      forecastDate: date,
      expectedInflow: values.expected,
      confidenceLow: values.low,
      confidenceHigh: values.high,
    }));
  }
}
```

**Testing:**
- Forecast includes all open invoices with amountDue > 0
- Invoice with high prediction probability: contributes near-full amount to expected
- Invoice with low prediction probability: contributes small amount to expected
- Confidence interval widens for low-probability invoices
- 7-day horizon: returns 7 daily forecasts
- 30-day horizon: returns 30 daily forecasts
- Forecast stored in `cash_forecast` table for historical comparison
- Forecast accuracy tracking: compare predictions to actual payments

### Task 12.2: DSO Trend & Collections Analytics

**What:** Build analytics dashboards showing: DSO trend over time (daily snapshots), dunning effectiveness (payment rate by escalation level), collector performance (accounts worked, payments secured), and aging trend (how the aging bucket distribution changes over time).

**Design:**

```typescript
// apps/api/src/routes/analytics/dso-trend.ts
app.get('/analytics/dso-trend', async (request) => {
  const snapshots = await prisma.arAgingSnapshot.findMany({
    where: {
      tenantId: request.tenantId,
      snapshotDate: { gte: request.query.from, lte: request.query.to },
    },
    orderBy: { snapshotDate: 'asc' },
  });

  return snapshots.map(s => ({
    date: s.snapshotDate,
    dso: s.data.dso,
    totalOutstanding: s.data.totals.total,
    invoiceCount: s.data.invoice_count,
  }));
});

app.get('/analytics/dunning-effectiveness', async (request) => {
  // Calculate payment rate by dunning variant (AI vs template)
  // and by escalation level
});
```

**Testing:**
- DSO trend: returns daily DSO values for the requested date range
- DSO trend: handles missing snapshot dates (interpolation or gaps)
- Dunning effectiveness: payment rate calculated per escalation level
- Dunning effectiveness: AI vs template comparison from A/B test data
- Collector performance: accounts worked and payments secured per user
- All analytics endpoints respect tenant isolation

### Task 12.3: External Credit Bureau Integration

**What:** Integrate with Dun & Bradstreet (D&B) and/or Experian B2B to pull commercial credit reports for new customer onboarding and periodic credit reassessment. Map bureau credit scores to internal risk tiers. Recommend credit limits based on bureau data.

**Design:**

```typescript
// apps/api/src/integrations/credit-bureau.service.ts
export class CreditBureauService {
  async assessCustomer(tenantId: string, customerId: string): Promise<CreditAssessment> {
    const customer = await prisma.customer.findUniqueOrThrow({ where: { id: customerId } });
    const duns = customer.identifiers?.duns;

    if (!duns) throw new BusinessError('Customer has no DUNS number for credit assessment');

    // Call D&B API (or Experian)
    const report = await this.dnbClient.getCreditReport(duns);

    const riskTier = this.mapScoreToTier(report.paymentScore);
    const recommendedLimit = this.calculateRecommendedLimit(report);

    // Update customer
    await prisma.customer.update({
      where: { id: customerId },
      data: {
        creditRiskTier: riskTier,
        creditLimit: recommendedLimit,
        creditHistory: {
          push: {
            date: new Date().toISOString(),
            limit: recommendedLimit,
            score: report.paymentScore,
            source: 'dnb',
            riskTier,
          },
        },
      },
    });

    return { riskTier, recommendedLimit, score: report.paymentScore };
  }
}
```

**Testing:**
- Valid DUNS number: credit report retrieved and parsed
- Invalid DUNS: descriptive error returned
- Score mapping: D&B PAYDEX 80+ = low risk, 50-79 = medium, < 50 = high
- Credit history appended to customer JSONB array
- Customer credit_risk_tier and credit_limit updated
- Missing DUNS: error prompts user to add DUNS number first
- API rate limiting: queues assessments and processes within rate limits

### Task 12.4: Credit Hold Automation

**What:** Automatically apply credit holds when customers exceed their credit limit or have invoices past 90 days overdue. Notify AR managers. Release holds when the condition is resolved.

**Testing:**
- Customer total_outstanding > credit_limit: credit hold applied
- Invoice 90+ days overdue: credit hold applied
- Credit hold notification sent to AR manager
- Payment received bringing balance below limit: credit hold released
- Manual credit hold: can be applied/released by credit_analyst role
- Credit hold prevents new invoice finalization for the customer

### Definition of Done -- Phase 12

- [ ] Cash flow forecasting with confidence intervals
- [ ] DSO trend analytics from daily snapshots
- [ ] Dunning effectiveness reporting (AI vs template, by escalation level)
- [ ] Collector performance metrics
- [ ] External credit bureau integration (D&B or Experian)
- [ ] Credit hold automation with threshold triggers
- [ ] All analytics respect tenant isolation
- [ ] Forecast accuracy tracking over time

---

## Summary

| Phase | Name | Duration | Depends On | Key Deliverable |
|-------|------|----------|------------|-----------------|
| 1 | Foundation & Infrastructure | 2--3 weeks | -- | Monorepo, database, auth, Docker, CI |
| 2 | Core Invoicing | 3--4 weeks | Phase 1 | Invoice CRUD, PDF, email delivery, aging report |
| 3 | Payments & Cash Application | 3--4 weeks | Phase 2 | Payment recording, bank parsers, rule-based matching |
| 4 | Dunning & Collections | 2--3 weeks | Phase 2 | Campaign config, scheduled dunning, worklist |
| 5 | Customer Payment Portal | 3--4 weeks | Phases 3, 4 | Magic-link auth, invoice view, Stripe payment, disputes |
| 6 | AI -- Payment Prediction | 3--4 weeks | Phase 3 | Feature engineering, model training, scoring |
| 7 | AI -- Cash Application | 3--4 weeks | Phase 6 | LLM remittance extraction, fuzzy matching, dashboard |
| 8 | AI -- Dunning Personalisation | 2--3 weeks | Phase 6 | AI content generation, A/B testing |
| 9 | Disputes & Deductions | 2--3 weeks | Phase 5 | Dispute lifecycle, AI classification, pattern analysis |
| 10 | E-Invoicing (PEPPOL / UBL) | 3--4 weeks | Phase 2 | UBL generation, Storecove integration |
| 11 | ERP Connectors | 3--4 weeks | Phase 3 | ERPNext, NetSuite, QuickBooks sync |
| 12 | Analytics & Credit Management | 3--4 weeks | Phase 6 | Cash forecasting, DSO trends, credit bureau integration |

**Total estimated duration:** 34--46 weeks (8--11 months) with a single team. Phases 3/4 and 9/10/11 can be parallelized to compress the timeline to 6--8 months with two development streams.
