# CFO in a Box — Design Spec
> Date: 2026-05-31
> Status: Approved

---

## Overview

A full-stack, AI-powered finance system for SaaS deployment targeting F&B multi-outlet businesses and startups. Replaces manual Excel/accountant workflows with real-time cash visibility, AI-assisted transaction classification, and a CFO copilot chat interface.

**Primary value props:**
- Real-time cash position across all bank accounts
- AI transaction classification (batch, low-friction)
- CFO copilot chat with live financial context
- Multi-outlet P&L breakdown for F&B businesses
- Fast month-end close via AI-assisted reconciliation

---

## Decisions Made

| Decision | Choice | Reason |
|---|---|---|
| Build scope | Full stack (all 7 phases) | User wants complete system |
| Starting point | From scratch | No existing CFO codebase |
| Tenancy | Full multi-tenant (SaaS) | Multiple F&B clients per deployment |
| LLM provider | MiniMax API | User preference over Anthropic |
| Dashboard style | Icon sidebar + full dark mode | Option A — compact, max content area |
| Build approach | Scaffold-first | Full skeleton upfront, fill in phase by phase |
| POS integration | Zeoniq (real API access) | Client has credentials |

---

## Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 (App Router) + Tailwind CSS + shadcn/ui |
| Backend | Next.js API Routes |
| Database | Supabase (PostgreSQL) |
| Auth | Supabase Auth (email/password + magic link) |
| AI / LLM | MiniMax API (`MiniMax-Text-01`) |
| Automation | n8n (external — connects via webhooks + Supabase) |
| Deployment | Vercel (frontend) + Supabase (DB + storage) |

---

## Project Structure

Single repository at `CFOinabox/`:

```
CFOinabox/
├── app/
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   └── layout.tsx
│   └── (dashboard)/
│       ├── layout.tsx                  # Sidebar + topbar shell
│       ├── page.tsx                    # Redirect to /dashboard
│       ├── dashboard/page.tsx
│       ├── ledger/page.tsx
│       ├── transactions/page.tsx
│       ├── payables/page.tsx
│       ├── receivables/page.tsx
│       ├── reports/page.tsx
│       ├── forecasting/page.tsx
│       ├── reconciliation/page.tsx
│       ├── documents/page.tsx
│       ├── audit/page.tsx
│       ├── copilot/page.tsx
│       └── settings/page.tsx
├── app/api/
│   ├── ai/classify/route.ts
│   ├── ai/narrative/route.ts
│   ├── ai/copilot/route.ts
│   ├── ai/anomaly/route.ts
│   ├── transactions/route.ts
│   ├── transactions/[id]/route.ts
│   ├── ledger/route.ts
│   ├── reports/pnl/route.ts
│   ├── reports/balance-sheet/route.ts
│   ├── reports/cashflow/route.ts
│   ├── cash/position/route.ts
│   ├── webhooks/n8n/route.ts
│   ├── webhooks/bank/route.ts
│   └── documents/upload/route.ts
├── components/
│   ├── ui/                             # shadcn/ui components
│   ├── dashboard/
│   │   ├── CashPositionCard.tsx
│   │   ├── CashFlowChart.tsx
│   │   ├── OutletBreakdown.tsx
│   │   ├── RunwayIndicator.tsx
│   │   └── AlertsFeed.tsx
│   ├── transactions/
│   │   ├── TransactionTable.tsx
│   │   ├── ClassifierBadge.tsx
│   │   └── TransactionDrawer.tsx
│   ├── copilot/
│   │   ├── CopilotChat.tsx
│   │   ├── MessageBubble.tsx
│   │   └── SuggestedQueries.tsx
│   ├── reports/
│   │   ├── PnLTable.tsx
│   │   ├── BalanceSheetTable.tsx
│   │   └── NarrativeBlock.tsx
│   └── shared/
│       ├── Sidebar.tsx                 # Icon-only collapsed, hover to expand
│       ├── Topbar.tsx
│       ├── PageHeader.tsx
│       └── StatusPill.tsx
├── lib/
│   ├── supabase/
│   │   ├── client.ts                   # Browser client
│   │   ├── server.ts                   # Server client (RSC)
│   │   └── admin.ts                    # Service role client (API routes)
│   ├── minimax.ts                      # MiniMax API client (replaces anthropic.ts)
│   ├── classifiers/transaction.ts
│   ├── reports/
│   │   ├── pnl.ts
│   │   ├── balance-sheet.ts
│   │   └── cashflow.ts
│   └── utils/
│       ├── currency.ts                 # MYR formatting
│       ├── dates.ts
│       └── outlets.ts                  # Outlet short code (first 3 chars)
├── types/
│   ├── finance.ts
│   ├── database.ts
│   └── ai.ts
├── hooks/
│   ├── useCashPosition.ts
│   ├── useTransactions.ts
│   └── useCopilot.ts
├── supabase/
│   ├── migrations/
│   │   ├── 001_core_schema.sql
│   │   ├── 002_ledger.sql
│   │   ├── 003_forecasting.sql
│   │   └── 004_audit.sql
│   └── seed.sql                        # Sample org, 3 outlets, chart of accounts
├── n8n/
│   ├── workflows/
│   │   ├── 01-zeoniq-pos-sync.json
│   │   ├── 02-daily-cash-snapshot.json
│   │   ├── 03-ai-classification-batch.json
│   │   ├── 04-ap-overdue-alerts.json
│   │   └── 05-anomaly-detection.json
│   └── code-nodes/                     # JavaScript for n8n Code nodes
├── docs/
│   └── superpowers/specs/
├── middleware.ts                       # Auth + role enforcement
├── .env.local.example
└── .gitignore                          # includes .superpowers/
```

---

## Database Schema

Four migrations run in order:

### 001 — Core Schema
- `organisations` — multi-tenant root (id, name, industry, currency, fiscal_year_start)
- `org_members` — user↔org with roles: `owner | cfo | finance | auditor | viewer`
- `accounts` — chart of accounts (code, name, type, subtype, parent_code)
- `outlets` — F&B outlets with `short_code` generated column (first 3 chars of code)
- `bank_accounts` — per-org bank accounts with `current_balance`
- `invitations` — SaaS onboarding: invite by email before signup *(addition to spec)*; fields: id, org_id, email, role, token (uuid), accepted_at, expires_at, created_by

### 002 — Ledger & Transactions
- `journal_entries` — double-entry core (date, description, reference, source, status)
- `journal_lines` — debit/credit legs with constraint: exactly one of debit/credit > 0
- `transactions` — raw staging table with AI classification fields
- `invoices` — AP/AR with document_url (Supabase Storage) and AI OCR fields

### 003 — Cash & Forecasting
- `cash_snapshots` — daily cash snapshots for trend charts
- `cash_forecasts` — AI-generated forward projections with confidence bands
- `budgets` — monthly budget by account + outlet

### 004 — Audit & RLS
- `audit_log` — immutable, append-only
- RLS enabled on all tables
- Single policy pattern: `org_id IN (SELECT org_id FROM org_members WHERE user_id = auth.uid())`
- Seed file (`seed.sql`): sample org, 3 outlets, full chart of accounts for development

---

## AI Strategy

All LLM calls use **MiniMax API** (`MiniMax-Text-01`). Single `lib/minimax.ts` client initialized at module level.

**Environment variables:**
```
MINIMAX_API_KEY=your-key
MINIMAX_GROUP_ID=your-group-id
```

### Four AI touchpoints

**1. Transaction Classifier** (`/api/ai/classify`)
- Triggered by n8n every 30 min (Workflow 3)
- Fetches `pending` transactions in batches of 50
- Prompt: org's chart of accounts + transaction description/amount/direction
- Updates: `ai_account_code`, `ai_confidence`, `ai_reasoning`, `classification_status → ai_classified`
- Flags: confidence < 0.7 → remains in review queue
- Never blocks data ingestion path

**2. CFO Copilot** (`/api/ai/copilot`)
- User-triggered, streaming response
- System prompt injects: today's cash position, last 20 transactions this month, pending AP count + total
- Keeps last 10 messages in component state per session (localStorage per session)
- Uses MiniMax streaming API → `ReadableStream` response
- Suggested queries: "What's our cash runway?", "Which outlet is underperforming?", "How much do we owe suppliers?", "Summarise this month's P&L"

**3. Report Narratives** (`/api/ai/narrative`)
- On-demand, triggered when a report page renders
- Returns 3–4 sentence CFO commentary
- Not persisted — regenerates on each visit
- Input: report type + computed data + period

**4. Anomaly Detection** (`/api/ai/anomaly`)
- Triggered by n8n every 6 hours (Workflow 5)
- Compares current transactions against 30-day rolling average
- Flags outliers > 2 standard deviations
- Result: Slack alert with anomaly details

---

## Dashboard Design

**Option A — Icon sidebar, full dark mode**

- Left: collapsed icon-only sidebar (48px), hover/click expands to 220px with labels
- Sidebar nav order: Dashboard · Transactions · Reports · Payables · Receivables · Copilot ✦ · Reconciliation · Documents · Audit · Forecasting · Settings
- Background: `#0f1117`, cards: `#1a1d27`, borders: `#2a2d3a`
- Accent: indigo (`#6366f1`), success: `#10b981`, warning: `#f59e0b`, danger: `#ef4444`

**Dashboard page layout (top → bottom):**
1. Row 1: `CashPositionCard` (2/3 width) + `RunwayIndicator` (1/3 width)
2. Row 2: `CashFlowChart` 7-day bars (2/3 width) + `AlertsFeed` (1/3 width)
3. Row 3: `OutletBreakdown` — top 5 outlets by revenue today (full width)

Auto-refreshes every 5 minutes. Loading skeletons (not spinners) on all cards.

---

## Auth & Roles

Supabase Auth with email/password + magic link. After login, fetch `org_members` for role.

| Role | Access |
|---|---|
| `owner` | Everything including settings + user management |
| `cfo` | Everything except user management |
| `finance` | Dashboard, transactions, reports, copilot — no settings |
| `auditor` | Read-only: reports, audit log, documents |
| `viewer` | Dashboard only |

`middleware.ts` checks Supabase session + role from `org_members` on every request to `(dashboard)` routes.

---

## n8n Workflows (5 total)

All workflows POST to `/api/webhooks/n8n` with header `x-n8n-secret`.

| # | Name | Schedule | Purpose |
|---|---|---|---|
| 1 | Zeoniq POS Sync | Every hour | Paginated pull via `LastRowVersion`, filter `StatusFlag=A`, compute `NetSales = NetAmt - TaxAmtInc` |
| 2 | Daily Cash Snapshot | 11:59pm daily | GET `/api/cash/position` → INSERT `cash_snapshots` → Slack digest |
| 3 | AI Classification Batch | Every 30 min | SELECT 50 pending transactions → POST `/api/ai/classify` each |
| 4 | AP Overdue Alerts | 9am daily | SELECT overdue invoices → Slack alert → UPDATE status to `overdue` |
| 5 | Anomaly Detection | Every 6 hours | POST `/api/ai/anomaly` → Slack alert if anomalies found |

---

## Scaffold-First Build Order

**Fully built in scaffold pass:**
- All 4 Supabase migrations + seed data
- All 5 n8n workflow JSONs (importable)
- Next.js project init with full auth + middleware + sidebar shell
- All API routes with real implementations
- All pages with real routing

**Stubbed until data flows:**
- `CashFlowChart` — mock data until Zeoniq sync running
- `OutletBreakdown` — placeholder until POS data flows
- `ReconciliationPage` — UI shell, matching logic Phase 6
- `ForecastingPage` — page exists, computation is placeholder

**Execution sequence:**
1. Supabase migrations + seed
2. Next.js init + auth + sidebar shell
3. API routes (cash position → transactions → AI → reports)
4. Pages (dashboard → transactions → reports → copilot → payables → receivables → reconciliation → documents → audit → forecasting → settings)
5. n8n workflows (after webhook routes are live)

---

## Environment Variables

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# MiniMax
MINIMAX_API_KEY=
MINIMAX_GROUP_ID=

# n8n
N8N_WEBHOOK_SECRET=

# Slack
SLACK_WEBHOOK_URL=

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

---

## Key Implementation Notes

- All monetary values: `numeric(15,2)` — never float
- Net Sales formula (Zeoniq): `NetAmt - TaxAmtInc`
- Outlet short code: always first 3 chars (`UOA-KUL-042` → `UOA`)
- Only process Zeoniq rows where `StatusFlag = 'A'`
- BizDate format from Zeoniq: `YYYY-MM-DD`
- Currency display: always `MYR` prefix, 2 decimal places
- Supabase upsert with `ignoreDuplicates: true` for all POS ingestion
- n8n uses Code nodes (not Set nodes) for data transformation
- Dashboard auto-refresh: 5 min interval via `setInterval` + `useEffect`
- Error boundaries on all data-fetching components
- Loading skeletons on all cards (not spinners)
- `.superpowers/` added to `.gitignore`
