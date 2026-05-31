# CFO in a Box — Phase 1: Scaffold + Foundation

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bootstrap the full Next.js project skeleton with auth, database migrations, and live Zeoniq POS data flowing into the transactions table.

**Architecture:** Scaffold-first — initialize the full app shell (all pages stubbed, all API routes implemented), then wire Phase 1 data flows. End state: authenticated users can view a transaction list populated by real POS data via n8n webhook.

**Tech Stack:** Next.js 14 (App Router), TypeScript, Tailwind CSS, shadcn/ui, Supabase (PostgreSQL + Auth + SSR), OpenAI SDK (MiniMax), n8n

---

## File Map

| File | Purpose |
|---|---|
| `package.json` | Next.js 14 + all deps |
| `tailwind.config.ts` | Dark mode + custom colors |
| `app/globals.css` | shadcn CSS variables for dark theme |
| `jest.config.ts` + `jest.setup.ts` | Test infrastructure |
| `supabase/migrations/001_core_schema.sql` | Orgs, members, accounts, outlets, bank accounts, invitations |
| `supabase/migrations/002_ledger.sql` | Journal entries, lines, transactions, invoices |
| `supabase/migrations/003_forecasting.sql` | Cash snapshots, forecasts, budgets |
| `supabase/migrations/004_audit.sql` | Audit log + RLS on all tables |
| `supabase/seed.sql` | Sample org, outlets, chart of accounts |
| `lib/supabase/client.ts` | Browser Supabase client |
| `lib/supabase/server.ts` | Server RSC Supabase client |
| `lib/supabase/admin.ts` | Service role client for API routes |
| `lib/minimax.ts` | MiniMax API client (OpenAI-compatible) |
| `lib/utils/currency.ts` | MYR formatting |
| `lib/utils/dates.ts` | Date helpers |
| `lib/utils/outlets.ts` | Outlet short code (first 3 chars) |
| `lib/utils/__tests__/currency.test.ts` | Currency util tests |
| `lib/utils/__tests__/outlets.test.ts` | Outlet util tests |
| `types/finance.ts` | Core domain types |
| `types/ai.ts` | AI response types |
| `components/shared/Sidebar.tsx` | Icon sidebar (48px collapsed, 220px expanded) |
| `components/shared/Topbar.tsx` | Top bar with org name + user menu |
| `components/shared/PageHeader.tsx` | Reusable page title + actions slot |
| `components/shared/StatusPill.tsx` | Coloured status badge |
| `components/shared/OrgProvider.tsx` | React context for orgId + role |
| `app/(auth)/layout.tsx` | Auth layout (no sidebar) |
| `app/(auth)/login/page.tsx` | Login form (email/password + magic link) |
| `app/(dashboard)/layout.tsx` | Dashboard shell (sidebar + topbar) |
| `app/page.tsx` | Root redirect to /dashboard |
| `app/(dashboard)/dashboard/page.tsx` | Dashboard stub |
| `app/(dashboard)/transactions/page.tsx` | Transactions page (wired) |
| `app/(dashboard)/reports/page.tsx` | Reports stub |
| `app/(dashboard)/payables/page.tsx` | Payables stub |
| `app/(dashboard)/receivables/page.tsx` | Receivables stub |
| `app/(dashboard)/copilot/page.tsx` | Copilot stub |
| `app/(dashboard)/reconciliation/page.tsx` | Reconciliation stub |
| `app/(dashboard)/documents/page.tsx` | Documents stub |
| `app/(dashboard)/audit/page.tsx` | Audit stub |
| `app/(dashboard)/forecasting/page.tsx` | Forecasting stub |
| `app/(dashboard)/settings/page.tsx` | Settings stub |
| `app/(dashboard)/ledger/page.tsx` | Ledger stub |
| `middleware.ts` | Auth guard — unauthenticated → /login |
| `app/api/webhooks/n8n/route.ts` | Zeoniq POS + bank feed ingestion |
| `app/api/transactions/route.ts` | GET (paginated, filtered) + POST |
| `app/api/transactions/[id]/route.ts` | GET + PATCH + DELETE |
| `app/api/cash/position/route.ts` | Real-time cash position |
| `components/transactions/TransactionTable.tsx` | Transaction list with classifier badges |
| `hooks/useTransactions.ts` | Client-side transaction fetching |
| `hooks/useCashPosition.ts` | Client-side cash position polling |
| `n8n/code-nodes/zeoniq-pos-sync.js` | Code node JS for n8n POS sync |
| `n8n/workflows/01-zeoniq-pos-sync.json` | Importable n8n workflow |

---

## Task 1: Initialize Next.js Project

**Files:** `package.json`, `tsconfig.json`, `next.config.ts`, `tailwind.config.ts`, `jest.config.ts`, `jest.setup.ts`, `.env.local.example`

- [ ] **Step 1: Run create-next-app in existing repo directory**

```bash
cd /Users/aaronfoo/CFOinabox
npx create-next-app@latest . --typescript --tailwind --eslint --app --no-src-dir --import-alias='@/*' --yes
```

Expected: creates `app/`, `public/`, `package.json`, `tsconfig.json`, `next.config.ts`, `tailwind.config.ts`. Existing `docs/` and `.git/` are untouched.

- [ ] **Step 2: Install additional dependencies**

```bash
npm install @supabase/supabase-js @supabase/ssr openai recharts
npm install --save-dev jest jest-environment-jsdom @testing-library/react @testing-library/jest-dom @types/jest
```

- [ ] **Step 3: Configure Tailwind for dark mode + custom colors**

Replace the contents of `tailwind.config.ts`:

```ts
import type { Config } from 'tailwindcss'

const config: Config = {
  darkMode: ['class'],
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        background: '#0f1117',
        surface: '#1a1d27',
        'surface-border': '#2a2d3a',
        muted: '#94a3b8',
        accent: '#6366f1',
        success: '#10b981',
        warning: '#f59e0b',
        danger: '#ef4444',
      },
      borderRadius: {
        lg: '0.5rem',
        md: '0.375rem',
        sm: '0.25rem',
      },
    },
  },
  plugins: [],
}
export default config
```

- [ ] **Step 4: Create jest.config.ts**

```ts
import type { Config } from 'jest'
import nextJest from 'next/jest.js'

const createJestConfig = nextJest({ dir: './' })

const config: Config = {
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/$1',
  },
}

export default createJestConfig(config)
```

- [ ] **Step 5: Create jest.setup.ts**

```ts
import '@testing-library/jest-dom'
```

- [ ] **Step 6: Add test scripts to package.json**

In `package.json`, ensure scripts includes:
```json
"test": "jest",
"test:watch": "jest --watch"
```

- [ ] **Step 7: Create .env.local.example**

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
MINIMAX_API_KEY=
MINIMAX_GROUP_ID=
N8N_WEBHOOK_SECRET=
SLACK_WEBHOOK_URL=
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

- [ ] **Step 8: Add dark class to html and verify .gitignore includes .superpowers/**

In `app/layout.tsx`, set `<html lang="en" className="dark">`.

In `.gitignore`, confirm `.superpowers/` is present (add if create-next-app overwrote the file).

- [ ] **Step 9: Commit**

```bash
git add -A
git commit -m "feat: initialize Next.js 14 project with Tailwind dark mode, Supabase, MiniMax, Jest"
```

---

## Task 2: Database Migrations

**Files:** `supabase/migrations/001_core_schema.sql`, `002_ledger.sql`, `003_forecasting.sql`, `004_audit.sql`, `supabase/seed.sql`

- [ ] **Step 1: Create supabase/migrations/001_core_schema.sql**

```sql
create table organisations (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  industry text default 'fnb',
  currency text default 'MYR',
  fiscal_year_start int default 1,
  created_at timestamptz default now()
);

create table org_members (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organisations(id) on delete cascade,
  user_id uuid references auth.users(id) on delete cascade,
  role text default 'viewer',
  created_at timestamptz default now(),
  unique(org_id, user_id)
);

create table accounts (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organisations(id) on delete cascade,
  code text not null,
  name text not null,
  type text not null,
  subtype text,
  parent_code text,
  is_active boolean default true,
  created_at timestamptz default now(),
  unique(org_id, code)
);

create table outlets (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organisations(id) on delete cascade,
  code text not null,
  short_code text generated always as (left(code, 3)) stored,
  name text not null,
  is_active boolean default true,
  created_at timestamptz default now()
);

create table bank_accounts (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organisations(id) on delete cascade,
  name text not null,
  bank_name text,
  account_number text,
  currency text default 'MYR',
  current_balance numeric(15,2) default 0,
  last_synced_at timestamptz,
  is_active boolean default true,
  created_at timestamptz default now()
);

create table invitations (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organisations(id) on delete cascade,
  email text not null,
  role text default 'viewer',
  token uuid default gen_random_uuid(),
  accepted_at timestamptz,
  expires_at timestamptz default (now() + interval '7 days'),
  created_by uuid references auth.users(id),
  created_at timestamptz default now(),
  unique(org_id, email)
);
```

- [ ] **Step 2: Create supabase/migrations/002_ledger.sql**

```sql
create table journal_entries (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organisations(id) on delete cascade,
  entry_date date not null,
  description text not null,
  reference text,
  source text default 'manual',
  status text default 'posted',
  created_by uuid references auth.users(id),
  created_at timestamptz default now()
);

create table journal_lines (
  id uuid primary key default gen_random_uuid(),
  journal_entry_id uuid references journal_entries(id) on delete cascade,
  account_id uuid references accounts(id),
  outlet_id uuid references outlets(id),
  debit numeric(15,2) default 0,
  credit numeric(15,2) default 0,
  description text,
  constraint debit_or_credit check (
    (debit > 0 and credit = 0) or (credit > 0 and debit = 0)
  )
);

create table transactions (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organisations(id) on delete cascade,
  external_id text,
  source text not null,
  txn_date date not null,
  biz_date date,
  description text,
  amount numeric(15,2) not null,
  direction text not null,
  outlet_id uuid references outlets(id),
  bank_account_id uuid references bank_accounts(id),
  ai_account_code text,
  ai_confidence numeric(3,2),
  ai_reasoning text,
  classification_status text default 'pending',
  confirmed_account_id uuid references accounts(id),
  confirmed_by uuid references auth.users(id),
  confirmed_at timestamptz,
  reconciled boolean default false,
  journal_entry_id uuid references journal_entries(id),
  raw_payload jsonb,
  created_at timestamptz default now(),
  unique(org_id, external_id, source)
);

create table invoices (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organisations(id) on delete cascade,
  type text not null,
  invoice_number text,
  vendor_or_customer text,
  invoice_date date,
  due_date date,
  amount numeric(15,2) not null,
  tax_amount numeric(15,2) default 0,
  status text default 'pending',
  document_url text,
  ai_extracted boolean default false,
  ai_extracted_data jsonb,
  outlet_id uuid references outlets(id),
  journal_entry_id uuid references journal_entries(id),
  created_by uuid references auth.users(id),
  created_at timestamptz default now()
);
```

- [ ] **Step 3: Create supabase/migrations/003_forecasting.sql**

```sql
create table cash_snapshots (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organisations(id) on delete cascade,
  snapshot_date date not null,
  total_cash numeric(15,2) not null,
  inflows numeric(15,2) default 0,
  outflows numeric(15,2) default 0,
  by_account jsonb,
  created_at timestamptz default now(),
  unique(org_id, snapshot_date)
);

create table cash_forecasts (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organisations(id) on delete cascade,
  forecast_date date not null,
  forecast_for_date date not null,
  predicted_cash numeric(15,2),
  predicted_inflows numeric(15,2),
  predicted_outflows numeric(15,2),
  confidence_low numeric(15,2),
  confidence_high numeric(15,2),
  model_version text,
  created_at timestamptz default now()
);

create table budgets (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organisations(id) on delete cascade,
  account_id uuid references accounts(id),
  outlet_id uuid references outlets(id),
  period_year int not null,
  period_month int not null,
  budgeted_amount numeric(15,2) not null,
  created_by uuid references auth.users(id),
  created_at timestamptz default now(),
  unique(org_id, account_id, outlet_id, period_year, period_month)
);
```

- [ ] **Step 4: Create supabase/migrations/004_audit.sql**

```sql
create table audit_log (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organisations(id) on delete cascade,
  user_id uuid references auth.users(id),
  action text not null,
  entity_type text not null,
  entity_id uuid not null,
  before_state jsonb,
  after_state jsonb,
  ip_address text,
  created_at timestamptz default now()
);

alter table organisations enable row level security;
alter table org_members enable row level security;
alter table accounts enable row level security;
alter table outlets enable row level security;
alter table bank_accounts enable row level security;
alter table journal_entries enable row level security;
alter table journal_lines enable row level security;
alter table transactions enable row level security;
alter table invoices enable row level security;
alter table cash_snapshots enable row level security;
alter table cash_forecasts enable row level security;
alter table budgets enable row level security;
alter table audit_log enable row level security;
alter table invitations enable row level security;

create policy "org_member_access" on organisations for all using (
  id in (select org_id from org_members where user_id = auth.uid())
);
create policy "org_member_access" on org_members for all using (
  org_id in (select org_id from org_members where user_id = auth.uid())
);
create policy "org_member_access" on accounts for all using (
  org_id in (select org_id from org_members where user_id = auth.uid())
);
create policy "org_member_access" on outlets for all using (
  org_id in (select org_id from org_members where user_id = auth.uid())
);
create policy "org_member_access" on bank_accounts for all using (
  org_id in (select org_id from org_members where user_id = auth.uid())
);
create policy "org_member_access" on journal_entries for all using (
  org_id in (select org_id from org_members where user_id = auth.uid())
);
create policy "org_member_access" on journal_lines for all using (
  journal_entry_id in (select id from journal_entries where org_id in (
    select org_id from org_members where user_id = auth.uid()
  ))
);
create policy "org_member_access" on transactions for all using (
  org_id in (select org_id from org_members where user_id = auth.uid())
);
create policy "org_member_access" on invoices for all using (
  org_id in (select org_id from org_members where user_id = auth.uid())
);
create policy "org_member_access" on cash_snapshots for all using (
  org_id in (select org_id from org_members where user_id = auth.uid())
);
create policy "org_member_access" on cash_forecasts for all using (
  org_id in (select org_id from org_members where user_id = auth.uid())
);
create policy "org_member_access" on budgets for all using (
  org_id in (select org_id from org_members where user_id = auth.uid())
);
create policy "org_member_access" on audit_log for all using (
  org_id in (select org_id from org_members where user_id = auth.uid())
);
create policy "org_member_access" on invitations for all using (
  org_id in (select org_id from org_members where user_id = auth.uid())
);
```

- [ ] **Step 5: Create supabase/seed.sql**

```sql
insert into organisations (id, name, industry, currency, fiscal_year_start)
values ('00000000-0000-0000-0000-000000000001', 'Koppiku Coffee', 'fnb', 'MYR', 1);

insert into outlets (org_id, code, name) values
  ('00000000-0000-0000-0000-000000000001', 'UOA-KUL-042', 'UOA Damansara'),
  ('00000000-0000-0000-0000-000000000001', 'KLC-KUL-001', 'KLCC Tower 2'),
  ('00000000-0000-0000-0000-000000000001', 'GTW-SHA-007', 'Gateway Kota Kinabalu');

insert into bank_accounts (org_id, name, bank_name, account_number, currency, current_balance)
values ('00000000-0000-0000-0000-000000000001', 'Main Operating Account', 'Maybank', '5141-2345-6789', 'MYR', 248500.00);

insert into accounts (org_id, code, name, type, subtype) values
  ('00000000-0000-0000-0000-000000000001', '1000', 'Cash and Cash Equivalents', 'asset', 'current_asset'),
  ('00000000-0000-0000-0000-000000000001', '1100', 'Accounts Receivable', 'asset', 'current_asset'),
  ('00000000-0000-0000-0000-000000000001', '2000', 'Accounts Payable', 'liability', 'current_liability'),
  ('00000000-0000-0000-0000-000000000001', '2100', 'Accrued Expenses', 'liability', 'current_liability'),
  ('00000000-0000-0000-0000-000000000001', '3000', 'Owner Equity', 'equity', null),
  ('00000000-0000-0000-0000-000000000001', '4000', 'Revenue - Food', 'revenue', null),
  ('00000000-0000-0000-0000-000000000001', '4100', 'Revenue - Beverages', 'revenue', null),
  ('00000000-0000-0000-0000-000000000001', '4200', 'Revenue - Other', 'revenue', null),
  ('00000000-0000-0000-0000-000000000001', '5000', 'COGS - Food', 'expense', 'cogs'),
  ('00000000-0000-0000-0000-000000000001', '5100', 'COGS - Beverages', 'expense', 'cogs'),
  ('00000000-0000-0000-0000-000000000001', '6000', 'Staff Wages', 'expense', 'opex'),
  ('00000000-0000-0000-0000-000000000001', '6100', 'Rental Expense', 'expense', 'opex'),
  ('00000000-0000-0000-0000-000000000001', '6200', 'Utilities', 'expense', 'opex'),
  ('00000000-0000-0000-0000-000000000001', '6300', 'Marketing and Promotions', 'expense', 'opex'),
  ('00000000-0000-0000-0000-000000000001', '6400', 'Packaging and Supplies', 'expense', 'opex'),
  ('00000000-0000-0000-0000-000000000001', '6500', 'Delivery and Logistics', 'expense', 'opex'),
  ('00000000-0000-0000-0000-000000000001', '6900', 'General and Administrative', 'expense', 'opex');
```

- [ ] **Step 6: Commit**

```bash
git add supabase/
git commit -m "feat: add Supabase migrations (schema, ledger, forecasting, audit, RLS) and seed data"
```

---

## Task 3: Supabase Clients

**Files:** `lib/supabase/client.ts`, `lib/supabase/server.ts`, `lib/supabase/admin.ts`

- [ ] **Step 1: Create lib/supabase/client.ts**

```ts
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}
```

- [ ] **Step 2: Create lib/supabase/server.ts**

```ts
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

export function createClient() {
  const cookieStore = cookies()
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() { return cookieStore.getAll() },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            )
          } catch {}
        }
      }
    }
  )
}
```

- [ ] **Step 3: Create lib/supabase/admin.ts**

```ts
import { createClient } from '@supabase/supabase-js'

export function createAdminClient() {
  return createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,
    { auth: { autoRefreshToken: false, persistSession: false } }
  )
}
```

- [ ] **Step 4: Commit**

```bash
git add lib/supabase/
git commit -m "feat: add Supabase browser, server, and admin clients"
```

---

## Task 4: Core Types

**Files:** `types/finance.ts`, `types/ai.ts`

- [ ] **Step 1: Create types/finance.ts**

```ts
export type AccountType = 'asset' | 'liability' | 'equity' | 'revenue' | 'expense'
export type TransactionSource = 'zeoniq_pos' | 'bank_feed' | 'manual' | 'aggregator'
export type ClassificationStatus = 'pending' | 'ai_classified' | 'confirmed' | 'rejected'
export type InvoiceType = 'payable' | 'receivable'
export type InvoiceStatus = 'pending' | 'approved' | 'paid' | 'overdue' | 'cancelled'
export type OrgRole = 'owner' | 'cfo' | 'finance' | 'auditor' | 'viewer'

export interface Organisation {
  id: string
  name: string
  industry: string
  currency: string
  fiscalYearStart: number
}

export interface Transaction {
  id: string
  externalId: string | null
  source: TransactionSource
  txnDate: string
  bizDate: string | null
  description: string | null
  amount: number
  direction: 'inflow' | 'outflow'
  outletId: string | null
  outletShortCode: string | null
  aiAccountCode: string | null
  aiConfidence: number | null
  aiReasoning: string | null
  classificationStatus: ClassificationStatus
  confirmedAccountId: string | null
  reconciled: boolean
  createdAt: string
}

export interface CashPosition {
  total: number
  byAccount: { name: string; balance: number; lastSynced: string | null }[]
  todayInflows: number
  todayOutflows: number
  runwayDays: number | null
  asOf: string
}

export interface LineItem {
  accountCode: string
  accountName: string
  amount: number
  vsLastPeriod: number | null
  vsBudget: number | null
}

export interface PnLReport {
  period: { from: string; to: string }
  revenue: { accounts: LineItem[]; total: number }
  cogs: { accounts: LineItem[]; total: number }
  grossProfit: number
  grossMargin: number
  opex: { accounts: LineItem[]; total: number }
  ebitda: number
  narrative: string | null
  byOutlet: OutletPnL[] | null
}

export interface OutletPnL {
  outletCode: string
  outletName: string
  revenue: number
  cogs: number
  grossProfit: number
  grossMargin: number
}

export interface CopilotMessage {
  role: 'user' | 'assistant'
  content: string
  timestamp: string
}

export interface Invoice {
  id: string
  type: InvoiceType
  invoiceNumber: string | null
  vendorOrCustomer: string | null
  invoiceDate: string | null
  dueDate: string | null
  amount: number
  taxAmount: number
  status: InvoiceStatus
  documentUrl: string | null
  createdAt: string
}
```

- [ ] **Step 2: Create types/ai.ts**

```ts
export interface ClassificationResult {
  account_code: string
  confidence: number
  reasoning: string
}

export interface NarrativeResult {
  narrative: string
}

export interface AnomalyResult {
  anomalies: {
    transactionId: string
    description: string
    amount: number
    expectedRange: { low: number; high: number }
    severity: 'low' | 'medium' | 'high'
  }[]
}
```

- [ ] **Step 3: Commit**

```bash
git add types/
git commit -m "feat: add core finance and AI types"
```

---

## Task 5: Utils with Tests

**Files:** `lib/utils/currency.ts`, `lib/utils/dates.ts`, `lib/utils/outlets.ts` + test files

- [ ] **Step 1: Write failing tests**

Create `lib/utils/__tests__/currency.test.ts`:
```ts
import { formatMYR } from '@/lib/utils/currency'

describe('formatMYR', () => {
  it('formats positive amount', () => {
    expect(formatMYR(1234.56)).toBe('MYR 1,234.56')
  })
  it('formats zero', () => {
    expect(formatMYR(0)).toBe('MYR 0.00')
  })
  it('formats large amount', () => {
    expect(formatMYR(1000000)).toBe('MYR 1,000,000.00')
  })
})
```

Create `lib/utils/__tests__/outlets.test.ts`:
```ts
import { getShortCode } from '@/lib/utils/outlets'

describe('getShortCode', () => {
  it('returns first 3 chars of full outlet code', () => {
    expect(getShortCode('UOA-KUL-042')).toBe('UOA')
  })
  it('returns full string when shorter than 3 chars', () => {
    expect(getShortCode('AB')).toBe('AB')
  })
  it('handles exact 3 chars', () => {
    expect(getShortCode('KLC')).toBe('KLC')
  })
})
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
npm test -- --testPathPattern="lib/utils"
```

Expected: FAIL — `Cannot find module '@/lib/utils/currency'`

- [ ] **Step 3: Implement utility functions**

Create `lib/utils/currency.ts`:
```ts
export function formatMYR(amount: number): string {
  return `MYR ${amount.toLocaleString('en-MY', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  })}`
}
```

Create `lib/utils/outlets.ts`:
```ts
export function getShortCode(outletCode: string): string {
  return outletCode.substring(0, 3)
}
```

Create `lib/utils/dates.ts`:
```ts
export function toISODate(date: Date): string {
  return date.toISOString().split('T')[0]
}

export function formatDisplayDate(isoDate: string): string {
  return new Date(isoDate + 'T00:00:00').toLocaleDateString('en-MY', {
    day: '2-digit',
    month: 'short',
    year: 'numeric',
  })
}

export function monthStart(isoDate: string): string {
  return isoDate.substring(0, 7) + '-01'
}
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
npm test -- --testPathPattern="lib/utils"
```

Expected: PASS — 6 tests passing

- [ ] **Step 5: Commit**

```bash
git add lib/utils/
git commit -m "feat: add currency, dates, outlets utils with tests"
```

---

## Task 6: MiniMax Client

**Files:** `lib/minimax.ts`

- [ ] **Step 1: Create lib/minimax.ts**

```ts
import OpenAI from 'openai'

export const minimax = new OpenAI({
  apiKey: process.env.MINIMAX_API_KEY!,
  baseURL: 'https://api.minimax.chat/v1',
  defaultHeaders: {
    'MM-GroupId': process.env.MINIMAX_GROUP_ID ?? '',
  },
})

export const MINIMAX_MODEL = 'MiniMax-Text-01'
```

- [ ] **Step 2: Commit**

```bash
git add lib/minimax.ts
git commit -m "feat: add MiniMax API client (OpenAI-compatible)"
```

---

## Task 7: shadcn/ui Init + Shared Components

**Files:** `app/globals.css`, `lib/utils.ts`, `components/shared/Sidebar.tsx`, `components/shared/Topbar.tsx`, `components/shared/PageHeader.tsx`, `components/shared/StatusPill.tsx`, `components/shared/OrgProvider.tsx`

- [ ] **Step 1: Initialize shadcn/ui**

```bash
npx shadcn@latest init --defaults
```

When prompted for style: select **Default**. Base color: **Slate**. CSS variables: **Yes**.

This creates `components/ui/`, `lib/utils.ts`, and updates `app/globals.css` and `tailwind.config.ts`.

- [ ] **Step 2: Install shadcn components needed for Phase 1**

```bash
npx shadcn@latest add card button badge sheet skeleton separator scroll-area table
```

- [ ] **Step 3: Override app/globals.css to use CFO dark theme**

Replace the `:root` block in `app/globals.css` with:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --background: 220 13% 7%;
    --foreground: 213 31% 91%;
    --card: 225 14% 12%;
    --card-foreground: 213 31% 91%;
    --popover: 225 14% 12%;
    --popover-foreground: 213 31% 91%;
    --primary: 239 84% 67%;
    --primary-foreground: 0 0% 100%;
    --secondary: 225 12% 18%;
    --secondary-foreground: 213 31% 91%;
    --muted: 225 12% 18%;
    --muted-foreground: 215 20% 65%;
    --accent: 225 12% 18%;
    --accent-foreground: 213 31% 91%;
    --destructive: 0 84% 60%;
    --destructive-foreground: 0 0% 100%;
    --border: 225 12% 18%;
    --input: 225 12% 18%;
    --ring: 239 84% 67%;
    --radius: 0.5rem;
  }
}

body {
  @apply bg-background text-foreground;
}
```

- [ ] **Step 4: Create components/shared/OrgProvider.tsx**

```tsx
'use client'

import { createContext, useContext } from 'react'
import type { OrgRole } from '@/types/finance'

interface OrgContextValue {
  orgId: string
  role: OrgRole
}

const OrgContext = createContext<OrgContextValue>({ orgId: '', role: 'viewer' })

export function OrgProvider({
  orgId,
  role,
  children,
}: OrgContextValue & { children: React.ReactNode }) {
  return <OrgContext.Provider value={{ orgId, role }}>{children}</OrgContext.Provider>
}

export function useOrg() {
  return useContext(OrgContext)
}
```

- [ ] **Step 5: Create components/shared/Sidebar.tsx**

```tsx
'use client'

import { useState } from 'react'
import Link from 'next/link'
import { usePathname } from 'next/navigation'
import {
  LayoutDashboard, ArrowLeftRight, BarChart3, CreditCard,
  Users, MessageSquareDot, GitMerge, FileText, Shield,
  TrendingUp, Settings, BookOpen,
} from 'lucide-react'
import { cn } from '@/lib/utils'

const NAV = [
  { href: '/dashboard', icon: LayoutDashboard, label: 'Dashboard' },
  { href: '/transactions', icon: ArrowLeftRight, label: 'Transactions' },
  { href: '/reports', icon: BarChart3, label: 'Reports' },
  { href: '/payables', icon: CreditCard, label: 'Payables' },
  { href: '/receivables', icon: Users, label: 'Receivables' },
  { href: '/copilot', icon: MessageSquareDot, label: 'Copilot' },
  { href: '/reconciliation', icon: GitMerge, label: 'Reconciliation' },
  { href: '/documents', icon: FileText, label: 'Documents' },
  { href: '/audit', icon: Shield, label: 'Audit' },
  { href: '/forecasting', icon: TrendingUp, label: 'Forecasting' },
  { href: '/ledger', icon: BookOpen, label: 'Ledger' },
  { href: '/settings', icon: Settings, label: 'Settings' },
]

export function Sidebar() {
  const [expanded, setExpanded] = useState(false)
  const pathname = usePathname()

  return (
    <aside
      onMouseEnter={() => setExpanded(true)}
      onMouseLeave={() => setExpanded(false)}
      className={cn(
        'flex flex-col h-screen bg-surface border-r border-surface-border transition-all duration-200 z-50 flex-shrink-0',
        expanded ? 'w-[220px]' : 'w-[48px]'
      )}
    >
      <div className="flex items-center h-14 px-3 border-b border-surface-border">
        <div className="w-7 h-7 bg-accent rounded-md flex-shrink-0 flex items-center justify-center text-white text-xs font-bold">
          C
        </div>
        {expanded && (
          <span className="ml-3 text-sm font-semibold text-white truncate">CFO in a Box</span>
        )}
      </div>
      <nav className="flex-1 py-3 overflow-hidden">
        {NAV.map(({ href, icon: Icon, label }) => {
          const active = pathname === href || pathname.startsWith(href + '/')
          return (
            <Link
              key={href}
              href={href}
              className={cn(
                'flex items-center h-9 px-3 mx-1 rounded-md mb-0.5 transition-colors text-sm',
                active
                  ? 'bg-accent/20 text-accent'
                  : 'text-muted hover:text-white hover:bg-white/5'
              )}
            >
              <Icon className="w-[18px] h-[18px] flex-shrink-0" />
              {expanded && <span className="ml-3 truncate">{label}</span>}
            </Link>
          )
        })}
      </nav>
    </aside>
  )
}
```

- [ ] **Step 6: Create components/shared/Topbar.tsx**

```tsx
'use client'

import { createClient } from '@/lib/supabase/client'
import { useRouter } from 'next/navigation'

interface Props {
  orgName: string
}

export function Topbar({ orgName }: Props) {
  const router = useRouter()
  const supabase = createClient()

  async function signOut() {
    await supabase.auth.signOut()
    router.push('/login')
  }

  return (
    <header className="h-14 flex items-center justify-between px-6 border-b border-surface-border bg-background flex-shrink-0">
      <span className="text-sm text-muted">{orgName}</span>
      <button
        onClick={signOut}
        className="text-xs text-muted hover:text-white transition-colors"
      >
        Sign out
      </button>
    </header>
  )
}
```

- [ ] **Step 7: Create components/shared/PageHeader.tsx**

```tsx
interface Props {
  title: string
  description?: string
  actions?: React.ReactNode
}

export function PageHeader({ title, description, actions }: Props) {
  return (
    <div className="flex items-start justify-between mb-6">
      <div>
        <h1 className="text-xl font-semibold text-white">{title}</h1>
        {description && <p className="text-sm text-muted mt-0.5">{description}</p>}
      </div>
      {actions && <div className="flex items-center gap-2">{actions}</div>}
    </div>
  )
}
```

- [ ] **Step 8: Create components/shared/StatusPill.tsx**

```tsx
import { cn } from '@/lib/utils'

type Variant = 'success' | 'warning' | 'danger' | 'info' | 'muted'

const VARIANTS: Record<Variant, string> = {
  success: 'bg-success/20 text-success border-success/30',
  warning: 'bg-warning/20 text-warning border-warning/30',
  danger: 'bg-danger/20 text-danger border-danger/30',
  info: 'bg-accent/20 text-accent border-accent/30',
  muted: 'bg-surface text-muted border-surface-border',
}

interface Props {
  label: string
  variant: Variant
  className?: string
}

export function StatusPill({ label, variant, className }: Props) {
  return (
    <span
      className={cn(
        'inline-flex items-center text-xs rounded-full px-2 py-0.5 border',
        VARIANTS[variant],
        className
      )}
    >
      {label}
    </span>
  )
}
```

- [ ] **Step 9: Commit**

```bash
git add app/globals.css components/shared/ lib/utils.ts
git commit -m "feat: add shadcn/ui, dark theme CSS, and shared Sidebar/Topbar/PageHeader/StatusPill components"
```

---

## Task 8: Auth — Login Page

**Files:** `app/(auth)/layout.tsx`, `app/(auth)/login/page.tsx`

- [ ] **Step 1: Create app/(auth)/layout.tsx**

```tsx
export default function AuthLayout({ children }: { children: React.ReactNode }) {
  return <div className="min-h-screen bg-background">{children}</div>
}
```

- [ ] **Step 2: Create app/(auth)/login/page.tsx**

```tsx
'use client'

import { useState } from 'react'
import { useRouter } from 'next/navigation'
import { createClient } from '@/lib/supabase/client'

export default function LoginPage() {
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [mode, setMode] = useState<'password' | 'magic'>('password')
  const [loading, setLoading] = useState(false)
  const [message, setMessage] = useState<string | null>(null)
  const [error, setError] = useState<string | null>(null)
  const router = useRouter()
  const supabase = createClient()

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault()
    setLoading(true)
    setError(null)
    setMessage(null)

    if (mode === 'magic') {
      const { error } = await supabase.auth.signInWithOtp({ email })
      if (error) setError(error.message)
      else setMessage('Check your email for a login link.')
    } else {
      const { error } = await supabase.auth.signInWithPassword({ email, password })
      if (error) setError(error.message)
      else router.push('/dashboard')
    }
    setLoading(false)
  }

  return (
    <div className="flex min-h-screen items-center justify-center p-4">
      <div className="w-full max-w-sm">
        <div className="flex items-center gap-3 mb-8">
          <div className="w-9 h-9 bg-accent rounded-lg flex items-center justify-center text-white font-bold text-sm">
            C
          </div>
          <span className="text-xl font-semibold text-white">CFO in a Box</span>
        </div>

        <h1 className="text-2xl font-bold text-white mb-1">Sign in</h1>
        <p className="text-muted text-sm mb-6">Welcome back.</p>

        <form onSubmit={handleSubmit} className="space-y-4">
          <div>
            <label className="block text-sm text-muted mb-1.5">Email</label>
            <input
              type="email"
              value={email}
              onChange={(e) => setEmail(e.target.value)}
              required
              className="w-full bg-surface border border-surface-border rounded-md px-3 py-2 text-white text-sm focus:outline-none focus:border-accent"
            />
          </div>

          {mode === 'password' && (
            <div>
              <label className="block text-sm text-muted mb-1.5">Password</label>
              <input
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                required
                className="w-full bg-surface border border-surface-border rounded-md px-3 py-2 text-white text-sm focus:outline-none focus:border-accent"
              />
            </div>
          )}

          {error && <p className="text-danger text-sm">{error}</p>}
          {message && <p className="text-success text-sm">{message}</p>}

          <button
            type="submit"
            disabled={loading}
            className="w-full bg-accent hover:bg-accent/90 text-white rounded-md py-2 text-sm font-medium disabled:opacity-50 transition-colors"
          >
            {loading ? 'Please wait...' : mode === 'magic' ? 'Send magic link' : 'Sign in'}
          </button>
        </form>

        <button
          onClick={() => setMode((m) => (m === 'password' ? 'magic' : 'password'))}
          className="mt-4 text-sm text-muted hover:text-white w-full text-center transition-colors"
        >
          {mode === 'password' ? 'Use magic link instead' : 'Use password instead'}
        </button>
      </div>
    </div>
  )
}
```

- [ ] **Step 3: Commit**

```bash
git add app/\(auth\)/
git commit -m "feat: add auth layout and login page (email/password + magic link)"
```

---

## Task 9: Middleware

**Files:** `middleware.ts`

- [ ] **Step 1: Create middleware.ts**

```ts
import { createServerClient } from '@supabase/ssr'
import { NextResponse, type NextRequest } from 'next/server'

export async function middleware(request: NextRequest) {
  let supabaseResponse = NextResponse.next({ request })

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll()
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value }) => request.cookies.set(name, value))
          supabaseResponse = NextResponse.next({ request })
          cookiesToSet.forEach(({ name, value, options }) =>
            supabaseResponse.cookies.set(name, value, options)
          )
        },
      },
    }
  )

  const { data: { user } } = await supabase.auth.getUser()
  const { pathname } = request.nextUrl

  const isPublic = pathname.startsWith('/login') || pathname.startsWith('/api')

  if (!user && !isPublic) {
    return NextResponse.redirect(new URL('/login', request.url))
  }

  if (user && pathname === '/login') {
    return NextResponse.redirect(new URL('/dashboard', request.url))
  }

  return supabaseResponse
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)'],
}
```

- [ ] **Step 2: Commit**

```bash
git add middleware.ts
git commit -m "feat: add auth middleware — unauthenticated requests redirected to /login"
```

---

## Task 10: Dashboard Layout + All Stub Pages

**Files:** `app/page.tsx`, `app/(dashboard)/layout.tsx`, all dashboard page stubs

- [ ] **Step 1: Create app/page.tsx**

```tsx
import { redirect } from 'next/navigation'

export default function RootPage() {
  redirect('/dashboard')
}
```

- [ ] **Step 2: Create app/(dashboard)/layout.tsx**

```tsx
import { redirect } from 'next/navigation'
import { createClient } from '@/lib/supabase/server'
import { Sidebar } from '@/components/shared/Sidebar'
import { Topbar } from '@/components/shared/Topbar'
import { OrgProvider } from '@/components/shared/OrgProvider'
import type { OrgRole } from '@/types/finance'

export default async function DashboardLayout({ children }: { children: React.ReactNode }) {
  const supabase = createClient()
  const { data: { user } } = await supabase.auth.getUser()

  if (!user) redirect('/login')

  const { data: membership } = await supabase
    .from('org_members')
    .select('org_id, role, organisations(id, name)')
    .eq('user_id', user.id)
    .single()

  if (!membership) redirect('/login')

  const orgName = (membership.organisations as any)?.name ?? 'My Organisation'

  return (
    <OrgProvider orgId={membership.org_id} role={membership.role as OrgRole}>
      <div className="flex h-screen bg-background overflow-hidden">
        <Sidebar />
        <div className="flex-1 flex flex-col min-w-0 overflow-hidden">
          <Topbar orgName={orgName} />
          <main className="flex-1 overflow-auto p-6">{children}</main>
        </div>
      </div>
    </OrgProvider>
  )
}
```

- [ ] **Step 3: Create all stub pages**

Create each of these files with the matching stub content. Replace `[Title]` and `[href]` with the actual values from the table below.

Template:
```tsx
import { PageHeader } from '@/components/shared/PageHeader'

export default function [Name]Page() {
  return (
    <div>
      <PageHeader title="[Title]" />
      <p className="text-muted text-sm">Coming soon.</p>
    </div>
  )
}
```

| File | Name | Title |
|---|---|---|
| `app/(dashboard)/dashboard/page.tsx` | `Dashboard` | `Dashboard` |
| `app/(dashboard)/reports/page.tsx` | `Reports` | `Reports` |
| `app/(dashboard)/payables/page.tsx` | `Payables` | `Accounts Payable` |
| `app/(dashboard)/receivables/page.tsx` | `Receivables` | `Accounts Receivable` |
| `app/(dashboard)/copilot/page.tsx` | `Copilot` | `CFO Copilot` |
| `app/(dashboard)/reconciliation/page.tsx` | `Reconciliation` | `Bank Reconciliation` |
| `app/(dashboard)/documents/page.tsx` | `Documents` | `Document Vault` |
| `app/(dashboard)/audit/page.tsx` | `Audit` | `Audit Trail` |
| `app/(dashboard)/forecasting/page.tsx` | `Forecasting` | `Forecasting` |
| `app/(dashboard)/ledger/page.tsx` | `Ledger` | `General Ledger` |
| `app/(dashboard)/settings/page.tsx` | `Settings` | `Settings` |

- [ ] **Step 4: Verify dev server loads**

```bash
npm run dev
```

Open http://localhost:3000. Expected: redirected to /login. Sign in with Supabase credentials. Expected: redirected to /dashboard showing sidebar + "Dashboard / Coming soon."

- [ ] **Step 5: Commit**

```bash
git add app/
git commit -m "feat: add dashboard layout with OrgProvider, root redirect, and all stub pages"
```

---

## Task 11: Webhook Receiver (n8n → Zeoniq POS)

**Files:** `app/api/webhooks/n8n/route.ts`, `app/api/webhooks/n8n/__tests__/route.test.ts`

- [ ] **Step 1: Write the failing test**

Create `app/api/webhooks/n8n/__tests__/route.test.ts`:

```ts
import { POST } from '../route'
import { NextRequest } from 'next/server'

jest.mock('@/lib/supabase/admin', () => ({
  createAdminClient: () => ({
    from: () => ({
      upsert: jest.fn().mockResolvedValue({ error: null }),
      update: jest.fn().mockReturnThis(),
      eq: jest.fn().mockResolvedValue({ error: null }),
    }),
  }),
}))

function makeRequest(body: object, secret = 'test-secret') {
  return new NextRequest('http://localhost/api/webhooks/n8n', {
    method: 'POST',
    headers: { 'x-n8n-secret': secret, 'Content-Type': 'application/json' },
    body: JSON.stringify(body),
  })
}

describe('POST /api/webhooks/n8n', () => {
  const OLD_ENV = process.env
  beforeEach(() => { process.env = { ...OLD_ENV, N8N_WEBHOOK_SECRET: 'test-secret' } })
  afterEach(() => { process.env = OLD_ENV })

  it('returns 401 with wrong secret', async () => {
    const req = makeRequest({}, 'wrong')
    const res = await POST(req)
    expect(res.status).toBe(401)
  })

  it('processes zeoniq_pos records and filters StatusFlag !== A', async () => {
    const req = makeRequest({
      type: 'zeoniq_pos',
      orgId: 'org-1',
      records: [
        { StatusFlag: 'A', ReceiptNo: 'R001', BizDate: '2026-05-31', NetAmt: 100, TaxAmtInc: 6, OutletCode: 'UOA' },
        { StatusFlag: 'V', ReceiptNo: 'R002', BizDate: '2026-05-31', NetAmt: 50, TaxAmtInc: 3, OutletCode: 'UOA' },
      ],
    })
    const res = await POST(req)
    const json = await res.json()
    expect(res.status).toBe(200)
    expect(json.inserted).toBe(1)
  })

  it('returns 400 for unknown type', async () => {
    const req = makeRequest({ type: 'unknown', orgId: 'org-1', records: [] })
    const res = await POST(req)
    expect(res.status).toBe(400)
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

```bash
npm test -- --testPathPattern="webhooks/n8n"
```

Expected: FAIL — `Cannot find module '../route'`

- [ ] **Step 3: Create app/api/webhooks/n8n/route.ts**

```ts
import { createAdminClient } from '@/lib/supabase/admin'
import { NextResponse } from 'next/server'

export async function POST(request: Request) {
  const secret = request.headers.get('x-n8n-secret')
  if (secret !== process.env.N8N_WEBHOOK_SECRET) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }

  const body = await request.json()
  const { type, orgId, records } = body
  const supabase = createAdminClient()

  if (type === 'zeoniq_pos') {
    const txns = (records as any[])
      .filter((r) => r.StatusFlag === 'A')
      .map((r) => ({
        org_id: orgId,
        external_id: r.ReceiptNo,
        source: 'zeoniq_pos',
        txn_date: r.BizDate,
        biz_date: r.BizDate,
        description: r.Description ?? `POS Sale - ${r.OutletCode}`,
        amount: r.NetAmt - r.TaxAmtInc,
        direction: 'inflow',
        raw_payload: r,
      }))

    if (txns.length === 0) return NextResponse.json({ inserted: 0 })

    const { error } = await supabase
      .from('transactions')
      .upsert(txns, { onConflict: 'org_id,external_id,source', ignoreDuplicates: true })

    if (error) return NextResponse.json({ error: error.message }, { status: 500 })
    return NextResponse.json({ inserted: txns.length })
  }

  if (type === 'bank_feed') {
    const txns = (records as any[]).map((r) => ({
      org_id: orgId,
      external_id: r.reference,
      source: 'bank_feed',
      txn_date: r.date,
      description: r.description,
      amount: Math.abs(r.amount),
      direction: r.amount > 0 ? 'inflow' : 'outflow',
      bank_account_id: r.bankAccountId,
      raw_payload: r,
    }))

    await supabase
      .from('transactions')
      .upsert(txns, { onConflict: 'org_id,external_id,source', ignoreDuplicates: true })

    if (records.length > 0) {
      await supabase
        .from('bank_accounts')
        .update({
          current_balance: records[records.length - 1].runningBalance,
          last_synced_at: new Date().toISOString(),
        })
        .eq('id', records[0].bankAccountId)
    }

    return NextResponse.json({ inserted: txns.length })
  }

  return NextResponse.json({ error: 'Unknown type' }, { status: 400 })
}
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
npm test -- --testPathPattern="webhooks/n8n"
```

Expected: PASS — 3 tests passing

- [ ] **Step 5: Commit**

```bash
git add app/api/webhooks/
git commit -m "feat: add n8n webhook receiver for Zeoniq POS and bank feed ingestion"
```

---

## Task 12: Transactions API

**Files:** `app/api/transactions/route.ts`, `app/api/transactions/[id]/route.ts`

- [ ] **Step 1: Create app/api/transactions/route.ts**

```ts
import { createClient } from '@/lib/supabase/server'
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const orgId = searchParams.get('orgId')
  if (!orgId) return NextResponse.json({ error: 'orgId required' }, { status: 400 })

  const page = parseInt(searchParams.get('page') ?? '1')
  const limit = parseInt(searchParams.get('limit') ?? '50')
  const status = searchParams.get('status')
  const source = searchParams.get('source')
  const direction = searchParams.get('direction')
  const from = searchParams.get('from')
  const to = searchParams.get('to')

  const supabase = createClient()
  let query = supabase
    .from('transactions')
    .select(
      `id, external_id, source, txn_date, biz_date, description,
       amount, direction, ai_account_code, ai_confidence, ai_reasoning,
       classification_status, reconciled, created_at,
       outlet_id, outlets(code, short_code, name),
       confirmed_account_id`,
      { count: 'exact' }
    )
    .eq('org_id', orgId)
    .order('txn_date', { ascending: false })
    .order('created_at', { ascending: false })
    .range((page - 1) * limit, page * limit - 1)

  if (status) query = query.eq('classification_status', status)
  if (source) query = query.eq('source', source)
  if (direction) query = query.eq('direction', direction)
  if (from) query = query.gte('txn_date', from)
  if (to) query = query.lte('txn_date', to)

  const { data, count, error } = await query
  if (error) return NextResponse.json({ error: error.message }, { status: 500 })

  return NextResponse.json({ data, count, page, limit })
}

export async function POST(request: Request) {
  const body = await request.json()
  const supabase = createClient()
  const { data, error } = await supabase.from('transactions').insert(body).select().single()
  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json(data, { status: 201 })
}
```

- [ ] **Step 2: Create app/api/transactions/[id]/route.ts**

```ts
import { createClient } from '@/lib/supabase/server'
import { NextResponse } from 'next/server'

export async function GET(_req: Request, { params }: { params: { id: string } }) {
  const supabase = createClient()
  const { data, error } = await supabase
    .from('transactions')
    .select('*, outlets(*), accounts!confirmed_account_id(*)')
    .eq('id', params.id)
    .single()
  if (error) return NextResponse.json({ error: error.message }, { status: 404 })
  return NextResponse.json(data)
}

export async function PATCH(req: Request, { params }: { params: { id: string } }) {
  const body = await req.json()
  const supabase = createClient()
  const { data, error } = await supabase
    .from('transactions')
    .update(body)
    .eq('id', params.id)
    .select()
    .single()
  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json(data)
}

export async function DELETE(_req: Request, { params }: { params: { id: string } }) {
  const supabase = createClient()
  const { error } = await supabase.from('transactions').delete().eq('id', params.id)
  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return new Response(null, { status: 204 })
}
```

- [ ] **Step 3: Commit**

```bash
git add app/api/transactions/
git commit -m "feat: add transactions CRUD API routes (GET paginated+filtered, POST, PATCH, DELETE)"
```

---

## Task 13: TransactionTable + Transactions Page

**Files:** `components/transactions/TransactionTable.tsx`, `hooks/useTransactions.ts`, `app/(dashboard)/transactions/page.tsx`

- [ ] **Step 1: Create hooks/useTransactions.ts**

```ts
'use client'

import { useState, useEffect } from 'react'

interface Options {
  orgId: string
  status?: string
  source?: string
  direction?: string
  from?: string
  to?: string
  page?: number
}

export function useTransactions(options: Options) {
  const [data, setData] = useState<any[]>([])
  const [count, setCount] = useState(0)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    if (!options.orgId) return
    setLoading(true)
    const params = new URLSearchParams({ orgId: options.orgId })
    if (options.status) params.set('status', options.status)
    if (options.source) params.set('source', options.source)
    if (options.direction) params.set('direction', options.direction)
    if (options.from) params.set('from', options.from)
    if (options.to) params.set('to', options.to)
    if (options.page) params.set('page', String(options.page))

    fetch(`/api/transactions?${params}`)
      .then((r) => r.json())
      .then((json) => {
        setData(json.data ?? [])
        setCount(json.count ?? 0)
        setLoading(false)
      })
      .catch((e) => {
        setError(e.message)
        setLoading(false)
      })
  }, [JSON.stringify(options)])

  return { data, count, loading, error }
}
```

- [ ] **Step 2: Create components/transactions/TransactionTable.tsx**

```tsx
import { formatMYR } from '@/lib/utils/currency'
import { formatDisplayDate } from '@/lib/utils/dates'

const SOURCE_LABELS: Record<string, string> = {
  zeoniq_pos: 'POS',
  bank_feed: 'Bank',
  manual: 'Manual',
  aggregator: 'Aggregator',
}

interface Props {
  transactions: any[]
  loading?: boolean
}

export function TransactionTable({ transactions, loading }: Props) {
  if (loading) {
    return (
      <div className="space-y-2">
        {Array.from({ length: 8 }).map((_, i) => (
          <div key={i} className="h-10 bg-surface animate-pulse rounded-md" />
        ))}
      </div>
    )
  }

  return (
    <div className="overflow-x-auto rounded-lg border border-surface-border">
      <table className="w-full text-sm text-left">
        <thead>
          <tr className="border-b border-surface-border bg-surface/50">
            {['Date', 'Description', 'Source', 'Amount', 'Outlet', 'AI Account', 'Status'].map((h) => (
              <th key={h} className="px-4 py-3 text-xs uppercase text-muted font-medium">
                {h}
              </th>
            ))}
          </tr>
        </thead>
        <tbody>
          {transactions.length === 0 ? (
            <tr>
              <td colSpan={7} className="px-4 py-12 text-center text-muted">
                No transactions found
              </td>
            </tr>
          ) : (
            transactions.map((txn) => (
              <tr
                key={txn.id}
                className="border-b border-surface-border/40 hover:bg-surface/50 transition-colors"
              >
                <td className="px-4 py-3 text-muted whitespace-nowrap">
                  {formatDisplayDate(txn.txn_date)}
                </td>
                <td className="px-4 py-3 text-white max-w-xs truncate">
                  {txn.description ?? '—'}
                </td>
                <td className="px-4 py-3">
                  <span className="text-xs bg-surface border border-surface-border rounded px-2 py-0.5 text-muted">
                    {SOURCE_LABELS[txn.source] ?? txn.source}
                  </span>
                </td>
                <td
                  className={`px-4 py-3 font-mono font-medium whitespace-nowrap ${
                    txn.direction === 'inflow' ? 'text-success' : 'text-danger'
                  }`}
                >
                  {txn.direction === 'inflow' ? '+' : '−'}
                  {formatMYR(txn.amount)}
                </td>
                <td className="px-4 py-3 text-muted">
                  {txn.outlets?.short_code ?? '—'}
                </td>
                <td className="px-4 py-3 text-muted">
                  {txn.ai_account_code ?? '—'}
                </td>
                <td className="px-4 py-3">
                  <ClassifierBadge
                    status={txn.classification_status}
                    confidence={txn.ai_confidence}
                  />
                </td>
              </tr>
            ))
          )}
        </tbody>
      </table>
    </div>
  )
}

function ClassifierBadge({
  status,
  confidence,
}: {
  status: string
  confidence: number | null
}) {
  if (status === 'pending')
    return (
      <span className="text-xs bg-surface border border-surface-border text-muted rounded-full px-2 py-0.5">
        Pending
      </span>
    )
  if (status === 'ai_classified')
    return (
      <span className="text-xs bg-accent/20 border border-accent/30 text-accent rounded-full px-2 py-0.5">
        {confidence != null ? `${Math.round(confidence * 100)}%` : 'AI'}
      </span>
    )
  if (status === 'confirmed')
    return (
      <span className="text-xs bg-success/20 border border-success/30 text-success rounded-full px-2 py-0.5">
        Confirmed
      </span>
    )
  if (status === 'rejected')
    return (
      <span className="text-xs bg-danger/20 border border-danger/30 text-danger rounded-full px-2 py-0.5">
        Rejected
      </span>
    )
  return null
}
```

- [ ] **Step 3: Replace app/(dashboard)/transactions/page.tsx**

```tsx
'use client'

import { useOrg } from '@/components/shared/OrgProvider'
import { PageHeader } from '@/components/shared/PageHeader'
import { TransactionTable } from '@/components/transactions/TransactionTable'
import { useTransactions } from '@/hooks/useTransactions'

export default function TransactionsPage() {
  const { orgId } = useOrg()
  const { data, count, loading } = useTransactions({ orgId })

  return (
    <div>
      <PageHeader
        title="Transactions"
        description={count ? `${count} transactions` : undefined}
      />
      <TransactionTable transactions={data} loading={loading} />
    </div>
  )
}
```

- [ ] **Step 4: Verify in browser**

```bash
npm run dev
```

Navigate to http://localhost:3000/transactions. Expected: table renders with loading skeletons, then "No transactions found" (until n8n workflow sends data).

- [ ] **Step 5: Commit**

```bash
git add components/transactions/ hooks/useTransactions.ts app/\(dashboard\)/transactions/
git commit -m "feat: add TransactionTable component, useTransactions hook, and wired transactions page"
```

---

## Task 14: Cash Position API + Hook

**Files:** `app/api/cash/position/route.ts`, `hooks/useCashPosition.ts`

- [ ] **Step 1: Create app/api/cash/position/route.ts**

```ts
import { createClient } from '@/lib/supabase/server'
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const orgId = searchParams.get('orgId')
  if (!orgId) return NextResponse.json({ error: 'orgId required' }, { status: 400 })

  const supabase = createClient()
  const today = new Date().toISOString().split('T')[0]

  const [{ data: accounts }, { data: todayTxns }, { data: recentSnapshots }] =
    await Promise.all([
      supabase
        .from('bank_accounts')
        .select('name, current_balance, last_synced_at')
        .eq('org_id', orgId)
        .eq('is_active', true),
      supabase
        .from('transactions')
        .select('amount, direction')
        .eq('org_id', orgId)
        .eq('txn_date', today),
      supabase
        .from('cash_snapshots')
        .select('outflows')
        .eq('org_id', orgId)
        .order('snapshot_date', { ascending: false })
        .limit(30),
    ])

  const total = accounts?.reduce((s, a) => s + a.current_balance, 0) ?? 0
  const todayInflows =
    todayTxns?.filter((t) => t.direction === 'inflow').reduce((s, t) => s + t.amount, 0) ?? 0
  const todayOutflows =
    todayTxns?.filter((t) => t.direction === 'outflow').reduce((s, t) => s + t.amount, 0) ?? 0

  const avgDailyOutflow =
    recentSnapshots && recentSnapshots.length > 0
      ? recentSnapshots.reduce((s, r) => s + r.outflows, 0) / recentSnapshots.length
      : null

  const runwayDays =
    avgDailyOutflow && avgDailyOutflow > 0 ? Math.floor(total / avgDailyOutflow) : null

  return NextResponse.json({
    total,
    byAccount:
      accounts?.map((a) => ({
        name: a.name,
        balance: a.current_balance,
        lastSynced: a.last_synced_at,
      })) ?? [],
    todayInflows,
    todayOutflows,
    runwayDays,
    asOf: new Date().toISOString(),
  })
}
```

- [ ] **Step 2: Create hooks/useCashPosition.ts**

```ts
'use client'

import { useState, useEffect, useCallback } from 'react'
import type { CashPosition } from '@/types/finance'

export function useCashPosition(orgId: string) {
  const [data, setData] = useState<CashPosition | null>(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  const fetch = useCallback(() => {
    if (!orgId) return
    setLoading(true)
    window
      .fetch(`/api/cash/position?orgId=${orgId}`)
      .then((r) => r.json())
      .then((json) => {
        setData(json)
        setLoading(false)
      })
      .catch((e) => {
        setError(e.message)
        setLoading(false)
      })
  }, [orgId])

  useEffect(() => {
    fetch()
    const interval = setInterval(fetch, 5 * 60 * 1000)
    return () => clearInterval(interval)
  }, [fetch])

  return { data, loading, error, refetch: fetch }
}
```

- [ ] **Step 3: Commit**

```bash
git add app/api/cash/ hooks/useCashPosition.ts
git commit -m "feat: add cash position API route and useCashPosition hook (5-min polling)"
```

---

## Task 15: n8n Zeoniq POS Sync Workflow

**Files:** `n8n/code-nodes/zeoniq-pos-sync.js`, `n8n/workflows/01-zeoniq-pos-sync.json`

- [ ] **Step 1: Create n8n/code-nodes/zeoniq-pos-sync.js**

Paste this as the Code node content in n8n. It handles paginated Zeoniq API fetching with `LastRowVersion`:

```js
// n8n Code node — runs after Schedule Trigger
// Inputs: none (reads from env/config)
// Outputs: array of transformed POS records

const ZEONIQ_BASE_URL = $env.ZEONIQ_API_URL; // e.g. https://api.zeoniq.com
const ZEONIQ_API_KEY = $env.ZEONIQ_API_KEY;
const ORG_ID = $env.CFO_ORG_ID;
const WEBHOOK_URL = $env.CFO_WEBHOOK_URL; // https://your-app.vercel.app/api/webhooks/n8n
const WEBHOOK_SECRET = $env.N8N_WEBHOOK_SECRET;

// Fetch last processed row version from a persisted n8n variable or start from 0
let lastRowVersion = $vars.LAST_ROW_VERSION ? parseInt($vars.LAST_ROW_VERSION) : 0;
let allRecords = [];
let hasMore = true;

while (hasMore) {
  const response = await $http.request({
    method: 'GET',
    url: `${ZEONIQ_BASE_URL}/sales`,
    headers: { 'Authorization': `Bearer ${ZEONIQ_API_KEY}` },
    qs: { LastRowVersion: lastRowVersion, PageSize: 200 }
  });

  const records = response.Data ?? response.data ?? [];
  if (records.length === 0) { hasMore = false; break; }

  allRecords = allRecords.concat(records);
  lastRowVersion = Math.max(...records.map(r => r.RowVersion ?? 0));

  if (records.length < 200) hasMore = false;
}

if (allRecords.length === 0) {
  return [{ json: { message: 'No new records', inserted: 0 } }];
}

// POST to CFO webhook
const result = await $http.request({
  method: 'POST',
  url: WEBHOOK_URL,
  headers: {
    'Content-Type': 'application/json',
    'x-n8n-secret': WEBHOOK_SECRET
  },
  body: JSON.stringify({ type: 'zeoniq_pos', orgId: ORG_ID, records: allRecords })
});

// Persist last row version for next run
await $execution.setVariable('LAST_ROW_VERSION', String(lastRowVersion));

return [{ json: { inserted: result.inserted, lastRowVersion } }];
```

- [ ] **Step 2: Create n8n/workflows/01-zeoniq-pos-sync.json**

```json
{
  "name": "01 - Zeoniq POS Sync",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [{ "field": "hours", "hoursInterval": 1 }]
        }
      },
      "id": "a1b2c3d4-0001-0001-0001-000000000001",
      "name": "Every 1 Hour",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.2,
      "position": [250, 300]
    },
    {
      "parameters": {
        "jsCode": "// Paste contents of n8n/code-nodes/zeoniq-pos-sync.js here"
      },
      "id": "a1b2c3d4-0001-0001-0001-000000000002",
      "name": "Fetch & Push POS Data",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [500, 300]
    },
    {
      "parameters": {
        "conditions": {
          "options": { "caseSensitive": true },
          "conditions": [
            {
              "leftValue": "={{ $json.inserted }}",
              "rightValue": 0,
              "operator": { "type": "number", "operation": "gt" }
            }
          ]
        }
      },
      "id": "a1b2c3d4-0001-0001-0001-000000000003",
      "name": "Has New Records?",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2,
      "position": [750, 300]
    },
    {
      "parameters": {
        "authentication": "webhook",
        "webhookUrl": "={{ $env.SLACK_WEBHOOK_URL }}",
        "text": "=❌ Zeoniq POS Sync failed: {{ $json.error ?? 'Unknown error' }}"
      },
      "id": "a1b2c3d4-0001-0001-0001-000000000004",
      "name": "Slack Error Alert",
      "type": "n8n-nodes-base.slack",
      "typeVersion": 2.2,
      "position": [1000, 400]
    }
  ],
  "connections": {
    "Every 1 Hour": {
      "main": [[{ "node": "Fetch & Push POS Data", "type": "main", "index": 0 }]]
    },
    "Fetch & Push POS Data": {
      "main": [[{ "node": "Has New Records?", "type": "main", "index": 0 }]]
    },
    "Has New Records?": {
      "main": [[], [{ "node": "Slack Error Alert", "type": "main", "index": 0 }]]
    }
  },
  "active": false,
  "settings": { "executionOrder": "v1" }
}
```

**Import instructions:** In n8n → Workflows → Import from JSON → paste this file. Set n8n variables: `ZEONIQ_API_URL`, `ZEONIQ_API_KEY`, `CFO_ORG_ID`, `CFO_WEBHOOK_URL`, `N8N_WEBHOOK_SECRET`, `SLACK_WEBHOOK_URL`.

- [ ] **Step 3: Commit**

```bash
git add n8n/
git commit -m "feat: add n8n Zeoniq POS sync workflow and code node"
```

---

## Phase 1 Complete ✓

Push to GitHub:
```bash
git push origin main
```

**Verify end-to-end:**
1. Run Supabase migrations in the SQL editor (001 → 002 → 003 → 004 → seed)
2. `npm run dev` — sign in, see sidebar + stub pages
3. Import n8n workflow, configure env vars, run manually
4. Check `/transactions` page — new POS records should appear
5. `npm test` — all tests pass

---

*Phase 2 plan (Cash Visibility) is at `docs/superpowers/plans/2026-05-31-cfo-in-a-box-phase2.md`*
