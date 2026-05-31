# CFO in a Box — Phases 2–7 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
> **Prerequisite:** Phase 1 plan must be complete and all tests passing before starting Phase 2.

**Goal:** Deliver the full CFO in a Box feature set — cash visibility, AI classification, reports, copilot, AP/AR reconciliation, audit, and anomaly detection.

**Architecture:** Each phase builds on the scaffold from Phase 1. All pages and API route stubs already exist — each phase wires real logic into them.

**Tech Stack:** Same as Phase 1 plus Recharts (charts), react-markdown (copilot message rendering)

---

# Phase 2: Cash Visibility

**Goal:** The dashboard shows live cash, a 7-day flow chart, runway, top outlet breakdown, and alerts. The n8n daily snapshot workflow fires at 11:59pm and posts a Slack digest.

## File Map

| File | Purpose |
|---|---|
| `components/dashboard/CashPositionCard.tsx` | Large cash total + today inflows/outflows |
| `components/dashboard/RunwayIndicator.tsx` | Runway days with colour coding |
| `components/dashboard/CashFlowChart.tsx` | 7-day bar chart (Recharts) |
| `components/dashboard/AlertsFeed.tsx` | Overdue AP + unclassified transactions |
| `components/dashboard/OutletBreakdown.tsx` | Top 5 outlets by revenue today |
| `app/(dashboard)/dashboard/page.tsx` | Assembles all dashboard cards |
| `app/api/cash/alerts/route.ts` | Pending AP count + unclassified count |
| `app/api/cash/snapshots/route.ts` | 7-day snapshot series |
| `app/api/cash/outlets/route.ts` | Today's revenue by outlet |
| `n8n/workflows/02-daily-cash-snapshot.json` | Daily snapshot + Slack digest workflow |

---

### Task 16: Dashboard Alert + Snapshot + Outlet APIs

- [ ] **Step 1: Create app/api/cash/alerts/route.ts**

```ts
import { createClient } from '@/lib/supabase/server'
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  const orgId = new URL(request.url).searchParams.get('orgId')
  if (!orgId) return NextResponse.json({ error: 'orgId required' }, { status: 400 })

  const supabase = createClient()
  const today = new Date().toISOString().split('T')[0]

  const [{ count: overdueAP }, { count: unclassified }] = await Promise.all([
    supabase
      .from('invoices')
      .select('*', { count: 'exact', head: true })
      .eq('org_id', orgId)
      .eq('type', 'payable')
      .lte('due_date', today)
      .in('status', ['pending', 'approved']),
    supabase
      .from('transactions')
      .select('*', { count: 'exact', head: true })
      .eq('org_id', orgId)
      .eq('classification_status', 'pending'),
  ])

  return NextResponse.json({ overdueAP: overdueAP ?? 0, unclassified: unclassified ?? 0 })
}
```

- [ ] **Step 2: Create app/api/cash/snapshots/route.ts**

```ts
import { createClient } from '@/lib/supabase/server'
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const orgId = searchParams.get('orgId')
  const days = parseInt(searchParams.get('days') ?? '7')
  if (!orgId) return NextResponse.json({ error: 'orgId required' }, { status: 400 })

  const supabase = createClient()
  const { data, error } = await supabase
    .from('cash_snapshots')
    .select('snapshot_date, total_cash, inflows, outflows')
    .eq('org_id', orgId)
    .order('snapshot_date', { ascending: false })
    .limit(days)

  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json({ data: (data ?? []).reverse() })
}
```

- [ ] **Step 3: Create app/api/cash/outlets/route.ts**

```ts
import { createClient } from '@/lib/supabase/server'
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const orgId = searchParams.get('orgId')
  if (!orgId) return NextResponse.json({ error: 'orgId required' }, { status: 400 })

  const today = new Date().toISOString().split('T')[0]
  const supabase = createClient()

  const { data, error } = await supabase
    .from('transactions')
    .select('amount, outlets(code, short_code, name)')
    .eq('org_id', orgId)
    .eq('direction', 'inflow')
    .eq('txn_date', today)
    .not('outlet_id', 'is', null)

  if (error) return NextResponse.json({ error: error.message }, { status: 500 })

  const byOutlet: Record<string, { code: string; name: string; revenue: number }> = {}
  for (const txn of data ?? []) {
    const outlet = txn.outlets as any
    if (!outlet) continue
    const key = outlet.short_code
    if (!byOutlet[key]) byOutlet[key] = { code: outlet.short_code, name: outlet.name, revenue: 0 }
    byOutlet[key].revenue += txn.amount
  }

  const sorted = Object.values(byOutlet)
    .sort((a, b) => b.revenue - a.revenue)
    .slice(0, 5)

  return NextResponse.json({ data: sorted })
}
```

- [ ] **Step 4: Commit**

```bash
git add app/api/cash/
git commit -m "feat: add cash alerts, snapshots, and outlet revenue APIs"
```

---

### Task 17: Dashboard Components

- [ ] **Step 1: Create components/dashboard/CashPositionCard.tsx**

```tsx
'use client'

import { formatMYR } from '@/lib/utils/currency'
import type { CashPosition } from '@/types/finance'

interface Props {
  data: CashPosition | null
  loading: boolean
}

export function CashPositionCard({ data, loading }: Props) {
  if (loading) return <div className="h-36 bg-surface animate-pulse rounded-xl" />

  return (
    <div className="bg-surface border border-surface-border rounded-xl p-6">
      <p className="text-xs text-muted uppercase tracking-wider mb-1">Cash Position</p>
      <p className="text-4xl font-bold text-white tracking-tight">
        {data ? formatMYR(data.total) : '—'}
      </p>
      <div className="flex gap-6 mt-4">
        <div>
          <p className="text-xs text-muted">Today in</p>
          <p className="text-success font-medium">
            +{data ? formatMYR(data.todayInflows) : '—'}
          </p>
        </div>
        <div>
          <p className="text-xs text-muted">Today out</p>
          <p className="text-danger font-medium">
            −{data ? formatMYR(data.todayOutflows) : '—'}
          </p>
        </div>
      </div>
      {data?.byAccount && data.byAccount.length > 0 && (
        <div className="mt-4 pt-4 border-t border-surface-border space-y-1">
          {data.byAccount.map((a) => (
            <div key={a.name} className="flex justify-between text-sm">
              <span className="text-muted">{a.name}</span>
              <span className="text-white font-mono">{formatMYR(a.balance)}</span>
            </div>
          ))}
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 2: Create components/dashboard/RunwayIndicator.tsx**

```tsx
'use client'

interface Props {
  days: number | null
  loading: boolean
}

function colour(days: number) {
  if (days > 180) return 'text-success'
  if (days > 60) return 'text-warning'
  return 'text-danger'
}

export function RunwayIndicator({ days, loading }: Props) {
  if (loading) return <div className="h-36 bg-surface animate-pulse rounded-xl" />

  return (
    <div className="bg-surface border border-surface-border rounded-xl p-6 flex flex-col justify-between">
      <p className="text-xs text-muted uppercase tracking-wider">Runway</p>
      {days != null ? (
        <>
          <p className={`text-4xl font-bold tracking-tight ${colour(days)}`}>{days}d</p>
          <p className="text-xs text-muted">at current burn rate</p>
        </>
      ) : (
        <p className="text-muted text-sm">Not enough data</p>
      )}
    </div>
  )
}
```

- [ ] **Step 3: Install recharts**

```bash
npm install recharts
```

- [ ] **Step 4: Create components/dashboard/CashFlowChart.tsx**

```tsx
'use client'

import {
  BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer, Legend,
} from 'recharts'
import { formatMYR } from '@/lib/utils/currency'

interface Snapshot {
  snapshot_date: string
  inflows: number
  outflows: number
}

interface Props {
  data: Snapshot[]
  loading: boolean
}

export function CashFlowChart({ data, loading }: Props) {
  if (loading) return <div className="h-48 bg-surface animate-pulse rounded-xl" />

  const chartData = data.map((s) => ({
    date: s.snapshot_date.slice(5),
    Inflows: s.inflows,
    Outflows: s.outflows,
  }))

  return (
    <div className="bg-surface border border-surface-border rounded-xl p-6">
      <p className="text-xs text-muted uppercase tracking-wider mb-4">7-Day Cash Flow</p>
      <ResponsiveContainer width="100%" height={160}>
        <BarChart data={chartData} barGap={2}>
          <CartesianGrid strokeDasharray="3 3" stroke="#2a2d3a" vertical={false} />
          <XAxis dataKey="date" tick={{ fontSize: 11, fill: '#94a3b8' }} axisLine={false} tickLine={false} />
          <YAxis tick={{ fontSize: 11, fill: '#94a3b8' }} axisLine={false} tickLine={false} tickFormatter={(v) => `${(v / 1000).toFixed(0)}k`} />
          <Tooltip
            contentStyle={{ background: '#1a1d27', border: '1px solid #2a2d3a', borderRadius: 8 }}
            labelStyle={{ color: '#94a3b8', fontSize: 11 }}
            formatter={(value: number) => formatMYR(value)}
          />
          <Bar dataKey="Inflows" fill="#10b981" radius={[3, 3, 0, 0]} />
          <Bar dataKey="Outflows" fill="#ef4444" radius={[3, 3, 0, 0]} />
        </BarChart>
      </ResponsiveContainer>
    </div>
  )
}
```

- [ ] **Step 5: Create components/dashboard/AlertsFeed.tsx**

```tsx
'use client'

interface Props {
  overdueAP: number
  unclassified: number
  loading: boolean
}

export function AlertsFeed({ overdueAP, unclassified, loading }: Props) {
  if (loading) return <div className="h-36 bg-surface animate-pulse rounded-xl" />

  const alerts = [
    overdueAP > 0 && { type: 'danger', message: `${overdueAP} overdue payable${overdueAP > 1 ? 's' : ''}` },
    unclassified > 0 && { type: 'warning', message: `${unclassified} unclassified transaction${unclassified > 1 ? 's' : ''}` },
  ].filter(Boolean) as { type: string; message: string }[]

  return (
    <div className="bg-surface border border-surface-border rounded-xl p-6">
      <p className="text-xs text-muted uppercase tracking-wider mb-3">Alerts</p>
      {alerts.length === 0 ? (
        <p className="text-success text-sm">All clear</p>
      ) : (
        <ul className="space-y-2">
          {alerts.map((a) => (
            <li key={a.message} className={`text-sm ${a.type === 'danger' ? 'text-danger' : 'text-warning'}`}>
              {a.type === 'danger' ? '⚠ ' : '◉ '}{a.message}
            </li>
          ))}
        </ul>
      )}
    </div>
  )
}
```

- [ ] **Step 6: Create components/dashboard/OutletBreakdown.tsx**

```tsx
'use client'

import { formatMYR } from '@/lib/utils/currency'

interface OutletRow {
  code: string
  name: string
  revenue: number
}

interface Props {
  data: OutletRow[]
  loading: boolean
}

export function OutletBreakdown({ data, loading }: Props) {
  if (loading) return <div className="h-24 bg-surface animate-pulse rounded-xl" />

  const max = Math.max(...data.map((o) => o.revenue), 1)

  return (
    <div className="bg-surface border border-surface-border rounded-xl p-6">
      <p className="text-xs text-muted uppercase tracking-wider mb-4">Top Outlets — Today</p>
      {data.length === 0 ? (
        <p className="text-muted text-sm">No outlet data today</p>
      ) : (
        <div className="space-y-3">
          {data.map((o) => (
            <div key={o.code} className="flex items-center gap-4">
              <span className="text-xs font-mono text-accent w-8">{o.code}</span>
              <div className="flex-1 bg-surface-border rounded-full h-1.5">
                <div
                  className="bg-accent h-1.5 rounded-full"
                  style={{ width: `${(o.revenue / max) * 100}%` }}
                />
              </div>
              <span className="text-sm text-white font-mono w-28 text-right">{formatMYR(o.revenue)}</span>
            </div>
          ))}
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 7: Commit**

```bash
git add components/dashboard/
git commit -m "feat: add CashPositionCard, RunwayIndicator, CashFlowChart, AlertsFeed, OutletBreakdown components"
```

---

### Task 18: Wire Dashboard Page

- [ ] **Step 1: Replace app/(dashboard)/dashboard/page.tsx**

```tsx
'use client'

import { useEffect, useState } from 'react'
import { useOrg } from '@/components/shared/OrgProvider'
import { PageHeader } from '@/components/shared/PageHeader'
import { CashPositionCard } from '@/components/dashboard/CashPositionCard'
import { RunwayIndicator } from '@/components/dashboard/RunwayIndicator'
import { CashFlowChart } from '@/components/dashboard/CashFlowChart'
import { AlertsFeed } from '@/components/dashboard/AlertsFeed'
import { OutletBreakdown } from '@/components/dashboard/OutletBreakdown'
import { useCashPosition } from '@/hooks/useCashPosition'

export default function DashboardPage() {
  const { orgId } = useOrg()
  const { data: cashData, loading: cashLoading } = useCashPosition(orgId)

  const [snapshots, setSnapshots] = useState<any[]>([])
  const [snapshotsLoading, setSnapshotsLoading] = useState(true)
  const [alerts, setAlerts] = useState({ overdueAP: 0, unclassified: 0 })
  const [alertsLoading, setAlertsLoading] = useState(true)
  const [outlets, setOutlets] = useState<any[]>([])
  const [outletsLoading, setOutletsLoading] = useState(true)

  useEffect(() => {
    if (!orgId) return
    fetch(`/api/cash/snapshots?orgId=${orgId}&days=7`)
      .then((r) => r.json())
      .then((j) => { setSnapshots(j.data ?? []); setSnapshotsLoading(false) })

    fetch(`/api/cash/alerts?orgId=${orgId}`)
      .then((r) => r.json())
      .then((j) => { setAlerts(j); setAlertsLoading(false) })

    fetch(`/api/cash/outlets?orgId=${orgId}`)
      .then((r) => r.json())
      .then((j) => { setOutlets(j.data ?? []); setOutletsLoading(false) })
  }, [orgId])

  return (
    <div>
      <PageHeader title="Dashboard" />
      <div className="grid grid-cols-3 gap-4 mb-4">
        <div className="col-span-2">
          <CashPositionCard data={cashData} loading={cashLoading} />
        </div>
        <RunwayIndicator days={cashData?.runwayDays ?? null} loading={cashLoading} />
      </div>
      <div className="grid grid-cols-3 gap-4 mb-4">
        <div className="col-span-2">
          <CashFlowChart data={snapshots} loading={snapshotsLoading} />
        </div>
        <AlertsFeed
          overdueAP={alerts.overdueAP}
          unclassified={alerts.unclassified}
          loading={alertsLoading}
        />
      </div>
      <OutletBreakdown data={outlets} loading={outletsLoading} />
    </div>
  )
}
```

- [ ] **Step 2: Verify in browser**

```bash
npm run dev
```

Navigate to /dashboard. Expected: 5 cards render with skeletons then real data (or empty states if no data yet).

- [ ] **Step 3: Commit**

```bash
git add app/\(dashboard\)/dashboard/
git commit -m "feat: wire dashboard page with live cash, chart, alerts, and outlet breakdown"
```

---

### Task 19: n8n Daily Cash Snapshot Workflow

- [ ] **Step 1: Create n8n/workflows/02-daily-cash-snapshot.json**

```json
{
  "name": "02 - Daily Cash Snapshot",
  "nodes": [
    {
      "parameters": {
        "rule": { "interval": [{ "field": "cronExpression", "expression": "59 23 * * *" }] }
      },
      "id": "b2c3d4e5-0002-0002-0002-000000000001",
      "name": "Daily 11:59pm",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.2,
      "position": [250, 300]
    },
    {
      "parameters": {
        "url": "={{ $env.CFO_APP_URL }}/api/cash/position?orgId={{ $env.CFO_ORG_ID }}",
        "authentication": "none",
        "options": {}
      },
      "id": "b2c3d4e5-0002-0002-0002-000000000002",
      "name": "GET Cash Position",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [500, 300]
    },
    {
      "parameters": {
        "jsCode": "const pos = $input.first().json;\nconst today = new Date().toISOString().split('T')[0];\nconst row = {\n  org_id: $env.CFO_ORG_ID,\n  snapshot_date: today,\n  total_cash: pos.total,\n  inflows: pos.todayInflows,\n  outflows: pos.todayOutflows,\n  by_account: pos.byAccount\n};\nreturn [{ json: row }];"
      },
      "id": "b2c3d4e5-0002-0002-0002-000000000003",
      "name": "Build Snapshot Row",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [750, 300]
    },
    {
      "parameters": {
        "operation": "upsert",
        "schema": { "value": "public" },
        "table": { "value": "cash_snapshots" },
        "conflictColumns": "org_id,snapshot_date",
        "columns": { "mappingMode": "autoMapInputData" }
      },
      "id": "b2c3d4e5-0002-0002-0002-000000000004",
      "name": "Upsert Snapshot",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [1000, 300]
    },
    {
      "parameters": {
        "authentication": "webhook",
        "webhookUrl": "={{ $env.SLACK_WEBHOOK_URL }}",
        "text": "=💰 *Daily Cash Report*\nTotal: MYR {{ $('GET Cash Position').first().json.total.toLocaleString('en-MY', {minimumFractionDigits:2}) }}\nIn: +MYR {{ $('GET Cash Position').first().json.todayInflows.toLocaleString('en-MY', {minimumFractionDigits:2}) }}\nOut: -MYR {{ $('GET Cash Position').first().json.todayOutflows.toLocaleString('en-MY', {minimumFractionDigits:2}) }}\nRunway: {{ $('GET Cash Position').first().json.runwayDays ?? 'N/A' }} days"
      },
      "id": "b2c3d4e5-0002-0002-0002-000000000005",
      "name": "Slack Daily Digest",
      "type": "n8n-nodes-base.slack",
      "typeVersion": 2.2,
      "position": [1250, 300]
    }
  ],
  "connections": {
    "Daily 11:59pm": { "main": [[{ "node": "GET Cash Position", "type": "main", "index": 0 }]] },
    "GET Cash Position": { "main": [[{ "node": "Build Snapshot Row", "type": "main", "index": 0 }]] },
    "Build Snapshot Row": { "main": [[{ "node": "Upsert Snapshot", "type": "main", "index": 0 }]] },
    "Upsert Snapshot": { "main": [[{ "node": "Slack Daily Digest", "type": "main", "index": 0 }]] }
  },
  "active": false,
  "settings": { "executionOrder": "v1" }
}
```

- [ ] **Step 2: Commit**

```bash
git add n8n/workflows/02-daily-cash-snapshot.json
git commit -m "feat: add n8n daily cash snapshot workflow with Slack digest"
```

---

# Phase 3: AI Classification

**Goal:** Transactions are automatically classified against the org's chart of accounts by MiniMax. Users can confirm or reject classifications from the transaction drawer.

## File Map

| File | Purpose |
|---|---|
| `app/api/ai/classify/route.ts` | Classify a single transaction via MiniMax |
| `components/transactions/TransactionDrawer.tsx` | Side drawer: detail + AI reasoning + confirm/reject |
| `n8n/workflows/03-ai-classification-batch.json` | Batch classify every 30 min |

---

### Task 20: AI Classify Route

- [ ] **Step 1: Create app/api/ai/classify/route.ts**

```ts
import { createAdminClient } from '@/lib/supabase/admin'
import { minimax, MINIMAX_MODEL } from '@/lib/minimax'
import { NextResponse } from 'next/server'
import type { ClassificationResult } from '@/types/ai'

export async function POST(request: Request) {
  const { transactionId, description, amount, direction, source, orgId } = await request.json()
  const supabase = createAdminClient()

  const { data: accounts } = await supabase
    .from('accounts')
    .select('code, name, type')
    .eq('org_id', orgId)
    .eq('is_active', true)

  const accountList = accounts?.map((a) => `${a.code} - ${a.name} (${a.type})`).join('\n') ?? ''

  const response = await minimax.chat.completions.create({
    model: MINIMAX_MODEL,
    max_tokens: 300,
    messages: [
      {
        role: 'user',
        content: `You are a finance controller for an F&B business. Classify this transaction to the correct account.

TRANSACTION:
- Description: ${description}
- Amount: MYR ${amount}
- Direction: ${direction} (inflow = money received, outflow = money spent)
- Source: ${source}

CHART OF ACCOUNTS:
${accountList}

Respond ONLY with valid JSON, no markdown:
{"account_code":"4000","confidence":0.95,"reasoning":"One sentence explanation"}`,
      },
    ],
  })

  const raw = response.choices[0]?.message?.content ?? '{}'
  let parsed: ClassificationResult
  try {
    parsed = JSON.parse(raw.replace(/```json|```/g, '').trim())
  } catch {
    return NextResponse.json({ error: 'Failed to parse AI response' }, { status: 500 })
  }

  await supabase
    .from('transactions')
    .update({
      ai_account_code: parsed.account_code,
      ai_confidence: parsed.confidence,
      ai_reasoning: parsed.reasoning,
      classification_status: 'ai_classified',
    })
    .eq('id', transactionId)

  await supabase.from('audit_log').insert({
    org_id: orgId,
    action: 'ai_classify',
    entity_type: 'transaction',
    entity_id: transactionId,
    after_state: parsed,
  })

  return NextResponse.json(parsed)
}
```

- [ ] **Step 2: Commit**

```bash
git add app/api/ai/classify/
git commit -m "feat: add AI transaction classifier route (MiniMax → chart of accounts)"
```

---

### Task 21: Transaction Drawer (Confirm / Reject)

- [ ] **Step 1: Install Sheet component if not already added**

```bash
npx shadcn@latest add sheet select
```

- [ ] **Step 2: Create components/transactions/TransactionDrawer.tsx**

```tsx
'use client'

import { useState } from 'react'
import {
  Sheet, SheetContent, SheetHeader, SheetTitle,
} from '@/components/ui/sheet'
import { formatMYR } from '@/lib/utils/currency'
import { formatDisplayDate } from '@/lib/utils/dates'

interface Props {
  transaction: any | null
  open: boolean
  onClose: () => void
  onUpdated: () => void
}

export function TransactionDrawer({ transaction: txn, open, onClose, onUpdated }: Props) {
  const [confirming, setConfirming] = useState(false)

  async function confirm(action: 'confirmed' | 'rejected') {
    if (!txn) return
    setConfirming(true)
    await fetch(`/api/transactions/${txn.id}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ classification_status: action }),
    })
    setConfirming(false)
    onUpdated()
    onClose()
  }

  return (
    <Sheet open={open} onOpenChange={(o) => !o && onClose()}>
      <SheetContent className="bg-surface border-surface-border text-white w-[480px]">
        {txn && (
          <>
            <SheetHeader className="mb-6">
              <SheetTitle className="text-white">Transaction Detail</SheetTitle>
            </SheetHeader>

            <div className="space-y-4">
              <Row label="Date" value={formatDisplayDate(txn.txn_date)} />
              <Row label="Description" value={txn.description ?? '—'} />
              <Row label="Source" value={txn.source} />
              <Row
                label="Amount"
                value={`${txn.direction === 'inflow' ? '+' : '−'}${formatMYR(txn.amount)}`}
                valueClass={txn.direction === 'inflow' ? 'text-success' : 'text-danger'}
              />
              <Row label="Outlet" value={txn.outlets?.short_code ?? '—'} />

              {txn.ai_account_code && (
                <>
                  <div className="border-t border-surface-border pt-4">
                    <p className="text-xs text-muted uppercase mb-3">AI Classification</p>
                    <Row label="Suggested Account" value={txn.ai_account_code} />
                    <Row
                      label="Confidence"
                      value={txn.ai_confidence != null ? `${Math.round(txn.ai_confidence * 100)}%` : '—'}
                      valueClass={
                        (txn.ai_confidence ?? 0) >= 0.7 ? 'text-success' : 'text-warning'
                      }
                    />
                    {txn.ai_reasoning && (
                      <div className="mt-2">
                        <p className="text-xs text-muted mb-1">Reasoning</p>
                        <p className="text-sm text-white/80 bg-background rounded-md p-3">
                          {txn.ai_reasoning}
                        </p>
                      </div>
                    )}
                  </div>

                  {txn.classification_status === 'ai_classified' && (
                    <div className="flex gap-3 pt-2">
                      <button
                        onClick={() => confirm('confirmed')}
                        disabled={confirming}
                        className="flex-1 bg-success/20 hover:bg-success/30 text-success border border-success/30 rounded-md py-2 text-sm font-medium disabled:opacity-50 transition-colors"
                      >
                        ✓ Confirm
                      </button>
                      <button
                        onClick={() => confirm('rejected')}
                        disabled={confirming}
                        className="flex-1 bg-danger/20 hover:bg-danger/30 text-danger border border-danger/30 rounded-md py-2 text-sm font-medium disabled:opacity-50 transition-colors"
                      >
                        ✗ Reject
                      </button>
                    </div>
                  )}
                </>
              )}
            </div>
          </>
        )}
      </SheetContent>
    </Sheet>
  )
}

function Row({
  label,
  value,
  valueClass = 'text-white',
}: {
  label: string
  value: string
  valueClass?: string
}) {
  return (
    <div className="flex justify-between">
      <span className="text-sm text-muted">{label}</span>
      <span className={`text-sm font-medium ${valueClass}`}>{value}</span>
    </div>
  )
}
```

- [ ] **Step 3: Update TransactionTable to open drawer on row click**

In `components/transactions/TransactionTable.tsx`, import `TransactionDrawer` and add state:

```tsx
'use client'

import { useState } from 'react'
import { TransactionDrawer } from './TransactionDrawer'
import { formatMYR } from '@/lib/utils/currency'
import { formatDisplayDate } from '@/lib/utils/dates'
// ... rest of existing imports

export function TransactionTable({ transactions, loading, onRefresh }: Props & { onRefresh?: () => void }) {
  const [selected, setSelected] = useState<any | null>(null)

  // ... existing table JSX, but add onClick to each row:
  // onClick={() => setSelected(txn)}

  return (
    <>
      {/* existing table markup — add onClick={() => setSelected(txn)} to each <tr> */}
      <TransactionDrawer
        transaction={selected}
        open={!!selected}
        onClose={() => setSelected(null)}
        onUpdated={() => { setSelected(null); onRefresh?.() }}
      />
    </>
  )
}
```

- [ ] **Step 4: Commit**

```bash
git add components/transactions/ app/api/ai/
git commit -m "feat: add TransactionDrawer with AI reasoning display and confirm/reject flow"
```

---

### Task 22: n8n Batch Classification Workflow

- [ ] **Step 1: Create n8n/workflows/03-ai-classification-batch.json**

```json
{
  "name": "03 - AI Classification Batch",
  "nodes": [
    {
      "parameters": {
        "rule": { "interval": [{ "field": "minutes", "minutesInterval": 30 }] }
      },
      "id": "c3d4e5f6-0003-0003-0003-000000000001",
      "name": "Every 30 Min",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.2,
      "position": [250, 300]
    },
    {
      "parameters": {
        "operation": "getAll",
        "schema": { "value": "public" },
        "table": { "value": "transactions" },
        "filters": {
          "conditions": [
            { "keyName": "classification_status", "condition": "eq", "keyValue": "pending" }
          ]
        },
        "limit": 50
      },
      "id": "c3d4e5f6-0003-0003-0003-000000000002",
      "name": "Get Pending Transactions",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [500, 300]
    },
    {
      "parameters": {
        "url": "={{ $env.CFO_APP_URL }}/api/ai/classify",
        "method": "POST",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [{ "name": "Content-Type", "value": "application/json" }]
        },
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            { "name": "transactionId", "value": "={{ $json.id }}" },
            { "name": "description", "value": "={{ $json.description }}" },
            { "name": "amount", "value": "={{ $json.amount }}" },
            { "name": "direction", "value": "={{ $json.direction }}" },
            { "name": "source", "value": "={{ $json.source }}" },
            { "name": "orgId", "value": "={{ $json.org_id }}" }
          ]
        }
      },
      "id": "c3d4e5f6-0003-0003-0003-000000000003",
      "name": "Classify Each",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [750, 300]
    }
  ],
  "connections": {
    "Every 30 Min": { "main": [[{ "node": "Get Pending Transactions", "type": "main", "index": 0 }]] },
    "Get Pending Transactions": { "main": [[{ "node": "Classify Each", "type": "main", "index": 0 }]] }
  },
  "active": false,
  "settings": { "executionOrder": "v1" }
}
```

- [ ] **Step 2: Commit**

```bash
git add n8n/workflows/03-ai-classification-batch.json
git commit -m "feat: add n8n batch AI classification workflow (every 30 min)"
```

---

# Phase 4: Reports

**Goal:** P&L, Balance Sheet, and Cash Flow reports computed from journal lines, with AI-generated narrative per report. Period selector (MTD/QTD/YTD/custom).

## File Map

| File | Purpose |
|---|---|
| `lib/reports/pnl.ts` | P&L computation from journal_lines |
| `lib/reports/balance-sheet.ts` | Balance sheet computation |
| `lib/reports/cashflow.ts` | Cash flow computation |
| `app/api/reports/pnl/route.ts` | P&L API |
| `app/api/reports/balance-sheet/route.ts` | Balance sheet API |
| `app/api/reports/cashflow/route.ts` | Cash flow API |
| `app/api/ai/narrative/route.ts` | AI report narrative |
| `components/reports/PnLTable.tsx` | Expandable P&L table |
| `components/reports/BalanceSheetTable.tsx` | Balance sheet table |
| `components/reports/NarrativeBlock.tsx` | AI commentary display |
| `app/(dashboard)/reports/page.tsx` | Reports page with tabs |

---

### Task 23: Report Computation Library

- [ ] **Step 1: Write failing tests for P&L computation**

Create `lib/reports/__tests__/pnl.test.ts`:

```ts
import { computePnL } from '@/lib/reports/pnl'

const sampleLines = [
  { accounts: { code: '4000', type: 'revenue' }, debit: 0, credit: 50000 },
  { accounts: { code: '4100', type: 'revenue' }, debit: 0, credit: 30000 },
  { accounts: { code: '5000', type: 'expense', subtype: 'cogs' }, debit: 20000, credit: 0 },
  { accounts: { code: '6000', type: 'expense', subtype: 'opex' }, debit: 15000, credit: 0 },
]

describe('computePnL', () => {
  it('calculates revenue total', () => {
    const pnl = computePnL(sampleLines as any, '2026-05-01', '2026-05-31')
    expect(pnl.revenue.total).toBe(80000)
  })
  it('calculates gross profit', () => {
    const pnl = computePnL(sampleLines as any, '2026-05-01', '2026-05-31')
    expect(pnl.grossProfit).toBe(60000)
  })
  it('calculates EBITDA', () => {
    const pnl = computePnL(sampleLines as any, '2026-05-01', '2026-05-31')
    expect(pnl.ebitda).toBe(45000)
  })
  it('calculates gross margin %', () => {
    const pnl = computePnL(sampleLines as any, '2026-05-01', '2026-05-31')
    expect(pnl.grossMargin).toBeCloseTo(0.75)
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

```bash
npm test -- --testPathPattern="lib/reports"
```

Expected: FAIL — `Cannot find module '@/lib/reports/pnl'`

- [ ] **Step 3: Create lib/reports/pnl.ts**

```ts
import type { PnLReport, LineItem } from '@/types/finance'

interface JournalLineWithAccount {
  accounts: { code: string; name: string; type: string; subtype: string | null }
  debit: number
  credit: number
}

function groupByAccount(lines: JournalLineWithAccount[], filter: (a: JournalLineWithAccount['accounts']) => boolean) {
  const map: Record<string, LineItem> = {}
  for (const line of lines.filter((l) => filter(l.accounts))) {
    const code = line.accounts.code
    if (!map[code]) {
      map[code] = { accountCode: code, accountName: line.accounts.name, amount: 0, vsLastPeriod: null, vsBudget: null }
    }
    map[code].amount += line.credit - line.debit
  }
  return Object.values(map)
}

export function computePnL(
  lines: JournalLineWithAccount[],
  from: string,
  to: string
): PnLReport {
  const revenueAccounts = groupByAccount(lines, (a) => a.type === 'revenue')
  const cogsAccounts = groupByAccount(lines, (a) => a.type === 'expense' && a.subtype === 'cogs')
  const opexAccounts = groupByAccount(
    lines,
    (a) => a.type === 'expense' && a.subtype !== 'cogs'
  )

  const revenueTotal = revenueAccounts.reduce((s, a) => s + a.amount, 0)
  const cogsTotal = cogsAccounts.reduce((s, a) => s + a.amount, 0)
  const grossProfit = revenueTotal - cogsTotal
  const grossMargin = revenueTotal > 0 ? grossProfit / revenueTotal : 0
  const opexTotal = opexAccounts.reduce((s, a) => s + a.amount, 0)
  const ebitda = grossProfit - opexTotal

  return {
    period: { from, to },
    revenue: { accounts: revenueAccounts, total: revenueTotal },
    cogs: { accounts: cogsAccounts, total: cogsTotal },
    grossProfit,
    grossMargin,
    opex: { accounts: opexAccounts, total: opexTotal },
    ebitda,
    narrative: null,
    byOutlet: null,
  }
}
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
npm test -- --testPathPattern="lib/reports"
```

Expected: PASS — 4 tests passing

- [ ] **Step 5: Create lib/reports/balance-sheet.ts**

```ts
interface JournalLineWithAccount {
  accounts: { code: string; name: string; type: string; subtype: string | null }
  debit: number
  credit: number
}

export function computeBalanceSheet(lines: JournalLineWithAccount[], asOf: string) {
  const accounts: Record<string, { code: string; name: string; type: string; amount: number }> = {}

  for (const line of lines) {
    const { code, name, type } = line.accounts
    if (!accounts[code]) accounts[code] = { code, name, type, amount: 0 }
    if (type === 'asset') accounts[code].amount += line.debit - line.credit
    else accounts[code].amount += line.credit - line.debit
  }

  const all = Object.values(accounts)
  const assets = all.filter((a) => a.type === 'asset')
  const liabilities = all.filter((a) => a.type === 'liability')
  const equity = all.filter((a) => a.type === 'equity')

  return {
    asOf,
    assets: { accounts: assets, total: assets.reduce((s, a) => s + a.amount, 0) },
    liabilities: { accounts: liabilities, total: liabilities.reduce((s, a) => s + a.amount, 0) },
    equity: { accounts: equity, total: equity.reduce((s, a) => s + a.amount, 0) },
  }
}
```

- [ ] **Step 6: Create lib/reports/cashflow.ts**

```ts
export function computeCashFlow(snapshots: { snapshot_date: string; inflows: number; outflows: number }[]) {
  const netByPeriod = snapshots.map((s) => ({
    date: s.snapshot_date,
    inflows: s.inflows,
    outflows: s.outflows,
    net: s.inflows - s.outflows,
  }))
  const totalInflows = snapshots.reduce((s, r) => s + r.inflows, 0)
  const totalOutflows = snapshots.reduce((s, r) => s + r.outflows, 0)
  return { netByPeriod, totalInflows, totalOutflows, netChange: totalInflows - totalOutflows }
}
```

- [ ] **Step 7: Commit**

```bash
git add lib/reports/
git commit -m "feat: add P&L, balance sheet, and cash flow computation functions with tests"
```

---

### Task 24: Report API Routes

- [ ] **Step 1: Create app/api/reports/pnl/route.ts**

```ts
import { createClient } from '@/lib/supabase/server'
import { computePnL } from '@/lib/reports/pnl'
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const orgId = searchParams.get('orgId')
  const from = searchParams.get('from') ?? new Date().toISOString().substring(0, 7) + '-01'
  const to = searchParams.get('to') ?? new Date().toISOString().split('T')[0]
  if (!orgId) return NextResponse.json({ error: 'orgId required' }, { status: 400 })

  const supabase = createClient()
  const { data: lines, error } = await supabase
    .from('journal_lines')
    .select('debit, credit, accounts(code, name, type, subtype)')
    .gte('journal_entries.entry_date', from)
    .lte('journal_entries.entry_date', to)
    .eq('journal_entries.org_id', orgId)
    .eq('journal_entries.status', 'posted')

  if (error) return NextResponse.json({ error: error.message }, { status: 500 })

  const pnl = computePnL(lines as any ?? [], from, to)
  return NextResponse.json(pnl)
}
```

- [ ] **Step 2: Create app/api/reports/balance-sheet/route.ts**

```ts
import { createClient } from '@/lib/supabase/server'
import { computeBalanceSheet } from '@/lib/reports/balance-sheet'
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const orgId = searchParams.get('orgId')
  const asOf = searchParams.get('asOf') ?? new Date().toISOString().split('T')[0]
  if (!orgId) return NextResponse.json({ error: 'orgId required' }, { status: 400 })

  const supabase = createClient()
  const { data: lines, error } = await supabase
    .from('journal_lines')
    .select('debit, credit, accounts(code, name, type, subtype)')
    .lte('journal_entries.entry_date', asOf)
    .eq('journal_entries.org_id', orgId)
    .eq('journal_entries.status', 'posted')

  if (error) return NextResponse.json({ error: error.message }, { status: 500 })

  const bs = computeBalanceSheet(lines as any ?? [], asOf)
  return NextResponse.json(bs)
}
```

- [ ] **Step 3: Create app/api/reports/cashflow/route.ts**

```ts
import { createClient } from '@/lib/supabase/server'
import { computeCashFlow } from '@/lib/reports/cashflow'
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const orgId = searchParams.get('orgId')
  const from = searchParams.get('from') ?? new Date().toISOString().substring(0, 7) + '-01'
  const to = searchParams.get('to') ?? new Date().toISOString().split('T')[0]
  if (!orgId) return NextResponse.json({ error: 'orgId required' }, { status: 400 })

  const supabase = createClient()
  const { data, error } = await supabase
    .from('cash_snapshots')
    .select('snapshot_date, inflows, outflows')
    .eq('org_id', orgId)
    .gte('snapshot_date', from)
    .lte('snapshot_date', to)
    .order('snapshot_date')

  if (error) return NextResponse.json({ error: error.message }, { status: 500 })

  return NextResponse.json(computeCashFlow(data ?? []))
}
```

- [ ] **Step 4: Create app/api/ai/narrative/route.ts**

```ts
import { minimax, MINIMAX_MODEL } from '@/lib/minimax'
import { NextResponse } from 'next/server'

export async function POST(request: Request) {
  const { reportType, data, period } = await request.json()

  const response = await minimax.chat.completions.create({
    model: MINIMAX_MODEL,
    max_tokens: 400,
    messages: [
      {
        role: 'user',
        content: `Write a 3-4 sentence CFO commentary for this ${reportType} report for ${period}.

DATA:
${JSON.stringify(data, null, 2)}

Be specific with numbers. Highlight what's good, flag concerns, and suggest one action. No fluff. Use MYR.`,
      },
    ],
  })

  const narrative = response.choices[0]?.message?.content ?? ''
  return NextResponse.json({ narrative })
}
```

- [ ] **Step 5: Commit**

```bash
git add app/api/reports/ app/api/ai/narrative/
git commit -m "feat: add P&L, balance sheet, cash flow API routes and AI narrative endpoint"
```

---

### Task 25: Report Components + Page

- [ ] **Step 1: Create components/reports/NarrativeBlock.tsx**

```tsx
'use client'

import { useEffect, useState } from 'react'

interface Props {
  reportType: string
  data: any
  period: string
}

export function NarrativeBlock({ reportType, data, period }: Props) {
  const [narrative, setNarrative] = useState<string | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    if (!data) return
    setLoading(true)
    fetch('/api/ai/narrative', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ reportType, data, period }),
    })
      .then((r) => r.json())
      .then((j) => { setNarrative(j.narrative); setLoading(false) })
  }, [reportType, period])

  if (loading) return <div className="h-16 bg-surface animate-pulse rounded-lg" />

  return (
    <div className="bg-surface/50 border border-surface-border rounded-lg p-4 mt-4">
      <p className="text-xs text-accent uppercase mb-2">✦ AI Commentary</p>
      <p className="text-sm text-white/80 leading-relaxed">{narrative}</p>
    </div>
  )
}
```

- [ ] **Step 2: Create components/reports/PnLTable.tsx**

```tsx
'use client'

import { formatMYR } from '@/lib/utils/currency'
import { NarrativeBlock } from './NarrativeBlock'
import type { PnLReport } from '@/types/finance'

interface Props {
  data: PnLReport | null
  period: string
  loading: boolean
}

export function PnLTable({ data, period, loading }: Props) {
  if (loading) return <div className="space-y-2">{Array.from({ length: 8 }).map((_, i) => <div key={i} className="h-8 bg-surface animate-pulse rounded" />)}</div>
  if (!data) return <p className="text-muted text-sm">No data for this period.</p>

  return (
    <div>
      <table className="w-full text-sm">
        <thead>
          <tr className="border-b border-surface-border text-xs text-muted uppercase">
            <th className="text-left py-2 px-3">Account</th>
            <th className="text-right py-2 px-3">Amount</th>
          </tr>
        </thead>
        <tbody>
          <Section label="Revenue" accounts={data.revenue.accounts} total={data.revenue.total} />
          <Section label="COGS" accounts={data.cogs.accounts} total={data.cogs.total} isExpense />
          <SummaryRow label="Gross Profit" amount={data.grossProfit} highlight />
          <SummaryRow label={`Gross Margin`} amount={data.grossMargin * 100} isPercent />
          <Section label="Operating Expenses" accounts={data.opex.accounts} total={data.opex.total} isExpense />
          <SummaryRow label="EBITDA" amount={data.ebitda} highlight />
        </tbody>
      </table>
      <NarrativeBlock reportType="P&L" data={data} period={period} />
    </div>
  )
}

function Section({ label, accounts, total, isExpense = false }: { label: string; accounts: any[]; total: number; isExpense?: boolean }) {
  return (
    <>
      <tr className="bg-surface/30">
        <td colSpan={2} className="py-2 px-3 text-xs font-semibold text-muted uppercase">{label}</td>
      </tr>
      {accounts.map((a) => (
        <tr key={a.accountCode} className="border-b border-surface-border/30 hover:bg-surface/30">
          <td className="py-2 px-3 text-white pl-6">{a.accountCode} — {a.accountName}</td>
          <td className={`py-2 px-3 text-right font-mono ${isExpense ? 'text-danger' : 'text-success'}`}>
            {isExpense ? '−' : '+'}{formatMYR(Math.abs(a.amount))}
          </td>
        </tr>
      ))}
      <tr className="border-b border-surface-border">
        <td className="py-2 px-3 text-muted pl-6 text-xs">Total</td>
        <td className={`py-2 px-3 text-right font-mono font-semibold ${isExpense ? 'text-danger' : 'text-success'}`}>
          {isExpense ? '−' : '+'}{formatMYR(Math.abs(total))}
        </td>
      </tr>
    </>
  )
}

function SummaryRow({ label, amount, highlight = false, isPercent = false }: { label: string; amount: number; highlight?: boolean; isPercent?: boolean }) {
  return (
    <tr className={`border-b border-surface-border ${highlight ? 'bg-surface/50' : ''}`}>
      <td className={`py-3 px-3 font-semibold ${highlight ? 'text-white' : 'text-muted'}`}>{label}</td>
      <td className={`py-3 px-3 text-right font-mono font-bold ${amount >= 0 ? 'text-success' : 'text-danger'}`}>
        {isPercent ? `${amount.toFixed(1)}%` : formatMYR(amount)}
      </td>
    </tr>
  )
}
```

- [ ] **Step 3: Replace app/(dashboard)/reports/page.tsx**

```tsx
'use client'

import { useState, useEffect } from 'react'
import { useOrg } from '@/components/shared/OrgProvider'
import { PageHeader } from '@/components/shared/PageHeader'
import { PnLTable } from '@/components/reports/PnLTable'
import { monthStart } from '@/lib/utils/dates'

export default function ReportsPage() {
  const { orgId } = useOrg()
  const [tab, setTab] = useState<'pnl' | 'balance-sheet' | 'cashflow'>('pnl')
  const [pnl, setPnl] = useState<any>(null)
  const [loading, setLoading] = useState(true)

  const today = new Date().toISOString().split('T')[0]
  const from = monthStart(today)
  const period = `${from} to ${today}`

  useEffect(() => {
    if (!orgId || tab !== 'pnl') return
    setLoading(true)
    fetch(`/api/reports/pnl?orgId=${orgId}&from=${from}&to=${today}`)
      .then((r) => r.json())
      .then((j) => { setPnl(j); setLoading(false) })
  }, [orgId, tab])

  return (
    <div>
      <PageHeader title="Reports" description={`MTD: ${from} — ${today}`} />
      <div className="flex gap-2 mb-6">
        {(['pnl', 'balance-sheet', 'cashflow'] as const).map((t) => (
          <button
            key={t}
            onClick={() => setTab(t)}
            className={`text-sm px-4 py-2 rounded-md transition-colors ${
              tab === t ? 'bg-accent text-white' : 'bg-surface text-muted hover:text-white'
            }`}
          >
            {t === 'pnl' ? 'P&L' : t === 'balance-sheet' ? 'Balance Sheet' : 'Cash Flow'}
          </button>
        ))}
      </div>
      {tab === 'pnl' && <PnLTable data={pnl} period={period} loading={loading} />}
      {tab === 'balance-sheet' && <p className="text-muted text-sm">Balance Sheet — Phase 4 follow-up</p>}
      {tab === 'cashflow' && <p className="text-muted text-sm">Cash Flow — Phase 4 follow-up</p>}
    </div>
  )
}
```

- [ ] **Step 4: Commit**

```bash
git add components/reports/ app/\(dashboard\)/reports/
git commit -m "feat: add PnLTable, NarrativeBlock, and reports page with MTD P&L + AI commentary"
```

---

# Phase 5: CFO Copilot

**Goal:** Full streaming chat interface backed by MiniMax with live financial context injected into system prompt.

## File Map

| File | Purpose |
|---|---|
| `app/api/ai/copilot/route.ts` | Streaming MiniMax chat with financial context |
| `components/copilot/CopilotChat.tsx` | Full-page chat UI |
| `components/copilot/MessageBubble.tsx` | Individual message with markdown rendering |
| `components/copilot/SuggestedQueries.tsx` | Clickable suggested queries |
| `app/(dashboard)/copilot/page.tsx` | Copilot page |

---

### Task 26: Copilot API (Streaming)

- [ ] **Step 1: Install react-markdown**

```bash
npm install react-markdown
```

- [ ] **Step 2: Create app/api/ai/copilot/route.ts**

```ts
import { createAdminClient } from '@/lib/supabase/admin'
import { minimax, MINIMAX_MODEL } from '@/lib/minimax'
import { NextResponse } from 'next/server'

export async function POST(request: Request) {
  const { messages, orgId } = await request.json()
  const supabase = createAdminClient()

  const today = new Date().toISOString().split('T')[0]
  const monthStart = today.substring(0, 7) + '-01'

  const [{ data: cashSnap }, { data: recentTxns }, { data: pendingAP }] = await Promise.all([
    supabase
      .from('cash_snapshots')
      .select('total_cash, inflows, outflows')
      .eq('org_id', orgId)
      .order('snapshot_date', { ascending: false })
      .limit(1),
    supabase
      .from('transactions')
      .select('description, amount, direction, txn_date')
      .eq('org_id', orgId)
      .gte('txn_date', monthStart)
      .order('txn_date', { ascending: false })
      .limit(20),
    supabase
      .from('invoices')
      .select('vendor_or_customer, amount, due_date')
      .eq('org_id', orgId)
      .eq('type', 'payable')
      .eq('status', 'pending'),
  ])

  const pendingAPTotal = pendingAP?.reduce((s, i) => s + i.amount, 0) ?? 0

  const systemPrompt = `You are the CFO Copilot — a sharp, concise financial advisor with access to real-time company data.

Today: ${today}

CURRENT FINANCIAL CONTEXT:
- Cash position: MYR ${cashSnap?.[0]?.total_cash?.toFixed(2) ?? 'unknown'}
- Today inflows: MYR ${cashSnap?.[0]?.inflows?.toFixed(2) ?? '0'}
- Today outflows: MYR ${cashSnap?.[0]?.outflows?.toFixed(2) ?? '0'}
- Pending payables: ${pendingAP?.length ?? 0} invoices totalling MYR ${pendingAPTotal.toFixed(2)}

RECENT TRANSACTIONS (this month):
${
  recentTxns
    ?.map(
      (t) =>
        `${t.txn_date} | ${t.direction === 'inflow' ? '+' : '-'}MYR ${t.amount} | ${t.description}`
    )
    .join('\n') ?? 'No data'
}

Answer questions concisely. Use MYR. Cite data when relevant. Never hallucinate numbers.`

  const stream = minimax.chat.completions.stream({
    model: MINIMAX_MODEL,
    max_tokens: 1000,
    messages: [
      { role: 'system', content: systemPrompt },
      ...messages.map((m: any) => ({ role: m.role, content: m.content })),
    ],
  })

  const encoder = new TextEncoder()
  const readable = new ReadableStream({
    async start(controller) {
      for await (const chunk of stream) {
        const text = chunk.choices[0]?.delta?.content ?? ''
        if (text) controller.enqueue(encoder.encode(text))
      }
      controller.close()
    },
  })

  return new Response(readable, {
    headers: { 'Content-Type': 'text/plain; charset=utf-8' },
  })
}
```

- [ ] **Step 3: Commit**

```bash
git add app/api/ai/copilot/
git commit -m "feat: add streaming CFO copilot API with live financial context injection"
```

---

### Task 27: Copilot UI

- [ ] **Step 1: Create components/copilot/MessageBubble.tsx**

```tsx
import ReactMarkdown from 'react-markdown'
import type { CopilotMessage } from '@/types/finance'

export function MessageBubble({ message }: { message: CopilotMessage }) {
  const isUser = message.role === 'user'
  return (
    <div className={`flex ${isUser ? 'justify-end' : 'justify-start'} mb-4`}>
      <div
        className={`max-w-[80%] rounded-2xl px-4 py-3 text-sm ${
          isUser
            ? 'bg-accent text-white rounded-br-sm'
            : 'bg-surface border border-surface-border text-white rounded-bl-sm'
        }`}
      >
        {isUser ? (
          <p>{message.content}</p>
        ) : (
          <ReactMarkdown
            components={{
              p: ({ children }) => <p className="mb-2 last:mb-0">{children}</p>,
              strong: ({ children }) => <strong className="text-accent">{children}</strong>,
              code: ({ children }) => (
                <code className="bg-background rounded px-1 py-0.5 text-xs font-mono">{children}</code>
              ),
            }}
          >
            {message.content}
          </ReactMarkdown>
        )}
        <p className="text-xs opacity-50 mt-1">
          {new Date(message.timestamp).toLocaleTimeString('en-MY', { hour: '2-digit', minute: '2-digit' })}
        </p>
      </div>
    </div>
  )
}
```

- [ ] **Step 2: Create components/copilot/SuggestedQueries.tsx**

```tsx
const QUERIES = [
  "What's our cash runway?",
  'Which outlet is underperforming?',
  'How much do we owe suppliers?',
  "Summarise this month's P&L",
]

interface Props {
  onSelect: (query: string) => void
}

export function SuggestedQueries({ onSelect }: Props) {
  return (
    <div className="flex flex-wrap gap-2 px-4 pb-3">
      {QUERIES.map((q) => (
        <button
          key={q}
          onClick={() => onSelect(q)}
          className="text-xs bg-surface border border-surface-border text-muted hover:text-white hover:border-accent/50 rounded-full px-3 py-1.5 transition-colors"
        >
          {q}
        </button>
      ))}
    </div>
  )
}
```

- [ ] **Step 3: Create components/copilot/CopilotChat.tsx**

```tsx
'use client'

import { useState, useRef, useEffect } from 'react'
import { MessageBubble } from './MessageBubble'
import { SuggestedQueries } from './SuggestedQueries'
import type { CopilotMessage } from '@/types/finance'

const STORAGE_KEY = 'cfo-copilot-messages'

interface Props {
  orgId: string
}

export function CopilotChat({ orgId }: Props) {
  const [messages, setMessages] = useState<CopilotMessage[]>(() => {
    try {
      return JSON.parse(localStorage.getItem(STORAGE_KEY) ?? '[]')
    } catch { return [] }
  })
  const [input, setInput] = useState('')
  const [streaming, setStreaming] = useState(false)
  const bottomRef = useRef<HTMLDivElement>(null)

  useEffect(() => {
    bottomRef.current?.scrollIntoView({ behavior: 'smooth' })
  }, [messages])

  useEffect(() => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(messages.slice(-10)))
  }, [messages])

  async function send(content: string) {
    if (!content.trim() || streaming) return
    const userMsg: CopilotMessage = { role: 'user', content, timestamp: new Date().toISOString() }
    const history = [...messages.slice(-9), userMsg]
    setMessages(history)
    setInput('')
    setStreaming(true)

    const assistantMsg: CopilotMessage = { role: 'assistant', content: '', timestamp: new Date().toISOString() }
    setMessages([...history, assistantMsg])

    const res = await fetch('/api/ai/copilot', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ messages: history, orgId }),
    })

    const reader = res.body!.getReader()
    const decoder = new TextDecoder()
    let full = ''

    while (true) {
      const { done, value } = await reader.read()
      if (done) break
      full += decoder.decode(value, { stream: true })
      setMessages((prev) => {
        const next = [...prev]
        next[next.length - 1] = { ...assistantMsg, content: full }
        return next
      })
    }

    setStreaming(false)
  }

  return (
    <div className="flex flex-col h-full">
      <div className="flex-1 overflow-auto p-4">
        {messages.length === 0 && (
          <div className="flex items-center justify-center h-full">
            <div className="text-center">
              <p className="text-4xl mb-3">✦</p>
              <p className="text-white font-semibold mb-1">CFO Copilot</p>
              <p className="text-muted text-sm">Ask anything about your finances.</p>
            </div>
          </div>
        )}
        {messages.map((m, i) => <MessageBubble key={i} message={m} />)}
        {streaming && messages[messages.length - 1]?.role === 'assistant' && messages[messages.length - 1]?.content === '' && (
          <div className="flex justify-start mb-4">
            <div className="bg-surface border border-surface-border rounded-2xl rounded-bl-sm px-4 py-3">
              <span className="text-accent animate-pulse">●●●</span>
            </div>
          </div>
        )}
        <div ref={bottomRef} />
      </div>

      {messages.length === 0 && <SuggestedQueries onSelect={send} />}

      <div className="border-t border-surface-border p-4">
        <form
          onSubmit={(e) => { e.preventDefault(); send(input) }}
          className="flex gap-2"
        >
          <input
            value={input}
            onChange={(e) => setInput(e.target.value)}
            placeholder="Ask your CFO Copilot..."
            disabled={streaming}
            className="flex-1 bg-surface border border-surface-border rounded-lg px-4 py-2.5 text-sm text-white placeholder:text-muted focus:outline-none focus:border-accent disabled:opacity-50"
          />
          <button
            type="submit"
            disabled={!input.trim() || streaming}
            className="bg-accent hover:bg-accent/90 text-white rounded-lg px-4 py-2.5 text-sm font-medium disabled:opacity-50 transition-colors"
          >
            Send
          </button>
        </form>
      </div>
    </div>
  )
}
```

- [ ] **Step 4: Replace app/(dashboard)/copilot/page.tsx**

```tsx
'use client'

import { useOrg } from '@/components/shared/OrgProvider'
import { CopilotChat } from '@/components/copilot/CopilotChat'

export default function CopilotPage() {
  const { orgId } = useOrg()
  return (
    <div className="-m-6 h-[calc(100vh-56px)] flex flex-col">
      <div className="px-6 py-4 border-b border-surface-border flex-shrink-0">
        <h1 className="text-lg font-semibold text-white">CFO Copilot <span className="text-accent">✦</span></h1>
        <p className="text-xs text-muted">Powered by MiniMax · Live financial context</p>
      </div>
      <div className="flex-1 overflow-hidden">
        <CopilotChat orgId={orgId} />
      </div>
    </div>
  )
}
```

- [ ] **Step 5: Verify in browser**

```bash
npm run dev
```

Navigate to /copilot. Type a question. Expected: streaming response renders word by word. Suggested queries appear when chat is empty.

- [ ] **Step 6: Commit**

```bash
git add components/copilot/ app/\(dashboard\)/copilot/
git commit -m "feat: add full streaming CFO copilot chat UI with suggested queries and localStorage history"
```

---

# Phase 6: AP/AR + Reconciliation

**Goal:** Invoice upload with Supabase Storage, AP/AR list pages, basic reconciliation UI.

## File Map

| File | Purpose |
|---|---|
| `app/api/documents/upload/route.ts` | Upload to Supabase Storage + insert invoice |
| `app/api/invoices/route.ts` | GET invoices (filtered by type/status) |
| `app/api/invoices/[id]/route.ts` | PATCH invoice status |
| `app/(dashboard)/payables/page.tsx` | AP list with overdue highlighting |
| `app/(dashboard)/receivables/page.tsx` | AR list |
| `app/(dashboard)/reconciliation/page.tsx` | Two-column match UI |
| `n8n/workflows/04-ap-overdue-alerts.json` | Daily AP overdue Slack alert |

---

### Task 28: Invoice API Routes

- [ ] **Step 1: Create app/api/invoices/route.ts**

```ts
import { createClient } from '@/lib/supabase/server'
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const orgId = searchParams.get('orgId')
  const type = searchParams.get('type')
  const status = searchParams.get('status')
  if (!orgId) return NextResponse.json({ error: 'orgId required' }, { status: 400 })

  const supabase = createClient()
  let query = supabase
    .from('invoices')
    .select('*')
    .eq('org_id', orgId)
    .order('due_date', { ascending: true })

  if (type) query = query.eq('type', type)
  if (status) query = query.eq('status', status)

  const { data, error } = await query
  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json({ data })
}

export async function POST(request: Request) {
  const body = await request.json()
  const supabase = createClient()
  const { data, error } = await supabase.from('invoices').insert(body).select().single()
  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json(data, { status: 201 })
}
```

- [ ] **Step 2: Create app/api/invoices/[id]/route.ts**

```ts
import { createClient } from '@/lib/supabase/server'
import { NextResponse } from 'next/server'

export async function PATCH(req: Request, { params }: { params: { id: string } }) {
  const body = await req.json()
  const supabase = createClient()
  const { data, error } = await supabase
    .from('invoices')
    .update(body)
    .eq('id', params.id)
    .select()
    .single()
  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json(data)
}
```

- [ ] **Step 3: Create app/api/documents/upload/route.ts**

```ts
import { createClient } from '@/lib/supabase/server'
import { createAdminClient } from '@/lib/supabase/admin'
import { NextResponse } from 'next/server'

export async function POST(request: Request) {
  const formData = await request.formData()
  const file = formData.get('file') as File
  const orgId = formData.get('orgId') as string
  const invoiceData = JSON.parse(formData.get('invoiceData') as string)

  if (!file || !orgId) return NextResponse.json({ error: 'file and orgId required' }, { status: 400 })

  const adminSupabase = createAdminClient()
  const ext = file.name.split('.').pop()
  const path = `${orgId}/${Date.now()}.${ext}`

  const { error: uploadError } = await adminSupabase.storage
    .from('invoices')
    .upload(path, file, { contentType: file.type })

  if (uploadError) return NextResponse.json({ error: uploadError.message }, { status: 500 })

  const { data: { publicUrl } } = adminSupabase.storage.from('invoices').getPublicUrl(path)

  const supabase = createClient()
  const { data, error } = await supabase
    .from('invoices')
    .insert({ ...invoiceData, org_id: orgId, document_url: publicUrl })
    .select()
    .single()

  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json(data, { status: 201 })
}
```

- [ ] **Step 4: Commit**

```bash
git add app/api/invoices/ app/api/documents/
git commit -m "feat: add invoice CRUD API routes and document upload with Supabase Storage"
```

---

### Task 29: Payables + Receivables Pages

- [ ] **Step 1: Replace app/(dashboard)/payables/page.tsx**

```tsx
'use client'

import { useEffect, useState } from 'react'
import { useOrg } from '@/components/shared/OrgProvider'
import { PageHeader } from '@/components/shared/PageHeader'
import { formatMYR } from '@/lib/utils/currency'
import { formatDisplayDate } from '@/lib/utils/dates'

function statusColour(status: string, dueDate: string) {
  if (status === 'paid') return 'text-success'
  if (status === 'overdue' || new Date(dueDate) < new Date()) return 'text-danger'
  return 'text-warning'
}

export default function PayablesPage() {
  const { orgId } = useOrg()
  const [invoices, setInvoices] = useState<any[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    if (!orgId) return
    fetch(`/api/invoices?orgId=${orgId}&type=payable`)
      .then((r) => r.json())
      .then((j) => { setInvoices(j.data ?? []); setLoading(false) })
  }, [orgId])

  const total = invoices.filter((i) => i.status !== 'paid').reduce((s, i) => s + i.amount, 0)

  return (
    <div>
      <PageHeader
        title="Accounts Payable"
        description={`${invoices.filter((i) => i.status !== 'paid').length} pending · MYR ${total.toLocaleString('en-MY', { minimumFractionDigits: 2 })}`}
      />
      {loading ? (
        <div className="space-y-2">{Array.from({ length: 6 }).map((_, i) => <div key={i} className="h-12 bg-surface animate-pulse rounded-md" />)}</div>
      ) : (
        <div className="rounded-lg border border-surface-border overflow-hidden">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b border-surface-border bg-surface/50">
                {['Vendor', 'Invoice #', 'Date', 'Due', 'Amount', 'Status'].map((h) => (
                  <th key={h} className="px-4 py-3 text-left text-xs text-muted uppercase font-medium">{h}</th>
                ))}
              </tr>
            </thead>
            <tbody>
              {invoices.length === 0 ? (
                <tr><td colSpan={6} className="px-4 py-12 text-center text-muted">No payables found</td></tr>
              ) : invoices.map((inv) => (
                <tr key={inv.id} className="border-b border-surface-border/40 hover:bg-surface/50">
                  <td className="px-4 py-3 text-white">{inv.vendor_or_customer ?? '—'}</td>
                  <td className="px-4 py-3 text-muted font-mono text-xs">{inv.invoice_number ?? '—'}</td>
                  <td className="px-4 py-3 text-muted">{inv.invoice_date ? formatDisplayDate(inv.invoice_date) : '—'}</td>
                  <td className={`px-4 py-3 ${statusColour(inv.status, inv.due_date)}`}>
                    {inv.due_date ? formatDisplayDate(inv.due_date) : '—'}
                  </td>
                  <td className="px-4 py-3 text-white font-mono">{formatMYR(inv.amount)}</td>
                  <td className="px-4 py-3">
                    <span className={`text-xs rounded-full px-2 py-0.5 border ${
                      inv.status === 'paid' ? 'bg-success/20 text-success border-success/30' :
                      inv.status === 'overdue' ? 'bg-danger/20 text-danger border-danger/30' :
                      'bg-warning/20 text-warning border-warning/30'
                    }`}>{inv.status}</span>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 2: Replace app/(dashboard)/receivables/page.tsx**

Same structure as payables but with `type=receivable` and direction-appropriate styling. Replace the fetch URL and table title:

```tsx
'use client'
import { useEffect, useState } from 'react'
import { useOrg } from '@/components/shared/OrgProvider'
import { PageHeader } from '@/components/shared/PageHeader'
import { formatMYR } from '@/lib/utils/currency'
import { formatDisplayDate } from '@/lib/utils/dates'

export default function ReceivablesPage() {
  const { orgId } = useOrg()
  const [invoices, setInvoices] = useState<any[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    if (!orgId) return
    fetch(`/api/invoices?orgId=${orgId}&type=receivable`)
      .then((r) => r.json())
      .then((j) => { setInvoices(j.data ?? []); setLoading(false) })
  }, [orgId])

  const outstanding = invoices.filter((i) => i.status !== 'paid').reduce((s, i) => s + i.amount, 0)

  return (
    <div>
      <PageHeader title="Accounts Receivable" description={`Outstanding: ${formatMYR(outstanding)}`} />
      {loading ? (
        <div className="space-y-2">{Array.from({ length: 6 }).map((_, i) => <div key={i} className="h-12 bg-surface animate-pulse rounded-md" />)}</div>
      ) : (
        <div className="rounded-lg border border-surface-border overflow-hidden">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b border-surface-border bg-surface/50">
                {['Customer', 'Invoice #', 'Date', 'Due', 'Amount', 'Status'].map((h) => (
                  <th key={h} className="px-4 py-3 text-left text-xs text-muted uppercase font-medium">{h}</th>
                ))}
              </tr>
            </thead>
            <tbody>
              {invoices.length === 0 ? (
                <tr><td colSpan={6} className="px-4 py-12 text-center text-muted">No receivables found</td></tr>
              ) : invoices.map((inv) => (
                <tr key={inv.id} className="border-b border-surface-border/40 hover:bg-surface/50">
                  <td className="px-4 py-3 text-white">{inv.vendor_or_customer ?? '—'}</td>
                  <td className="px-4 py-3 text-muted font-mono text-xs">{inv.invoice_number ?? '—'}</td>
                  <td className="px-4 py-3 text-muted">{inv.invoice_date ? formatDisplayDate(inv.invoice_date) : '—'}</td>
                  <td className="px-4 py-3 text-muted">{inv.due_date ? formatDisplayDate(inv.due_date) : '—'}</td>
                  <td className="px-4 py-3 text-success font-mono">{formatMYR(inv.amount)}</td>
                  <td className="px-4 py-3">
                    <span className={`text-xs rounded-full px-2 py-0.5 border ${
                      inv.status === 'paid' ? 'bg-success/20 text-success border-success/30' :
                      inv.status === 'overdue' ? 'bg-danger/20 text-danger border-danger/30' :
                      'bg-warning/20 text-warning border-warning/30'
                    }`}>{inv.status}</span>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 3: Commit**

```bash
git add app/\(dashboard\)/payables/ app/\(dashboard\)/receivables/
git commit -m "feat: add payables and receivables pages with overdue highlighting"
```

---

### Task 30: Reconciliation Page

- [ ] **Step 1: Replace app/(dashboard)/reconciliation/page.tsx**

```tsx
'use client'

import { useEffect, useState } from 'react'
import { useOrg } from '@/components/shared/OrgProvider'
import { PageHeader } from '@/components/shared/PageHeader'
import { formatMYR } from '@/lib/utils/currency'
import { formatDisplayDate } from '@/lib/utils/dates'

export default function ReconciliationPage() {
  const { orgId } = useOrg()
  const [bankTxns, setBankTxns] = useState<any[]>([])
  const [ledgerEntries, setLedgerEntries] = useState<any[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    if (!orgId) return
    Promise.all([
      fetch(`/api/transactions?orgId=${orgId}&source=bank_feed&limit=50`).then((r) => r.json()),
      fetch(`/api/ledger?orgId=${orgId}&limit=50`).then((r) => r.json()),
    ]).then(([bank, ledger]) => {
      setBankTxns(bank.data ?? [])
      setLedgerEntries(ledger.data ?? [])
      setLoading(false)
    })
  }, [orgId])

  const reconciled = bankTxns.filter((t) => t.reconciled).length
  const score = bankTxns.length > 0 ? Math.round((reconciled / bankTxns.length) * 100) : 0

  return (
    <div>
      <PageHeader
        title="Bank Reconciliation"
        description={`${score}% reconciled · ${reconciled}/${bankTxns.length} bank transactions matched`}
      />
      {loading ? (
        <div className="h-64 bg-surface animate-pulse rounded-xl" />
      ) : (
        <div className="grid grid-cols-2 gap-4">
          <div>
            <p className="text-xs text-muted uppercase mb-3">Bank Transactions</p>
            <div className="space-y-2">
              {bankTxns.length === 0 ? (
                <p className="text-muted text-sm">No bank feed transactions</p>
              ) : bankTxns.map((t) => (
                <div
                  key={t.id}
                  className={`p-3 rounded-lg border text-sm ${
                    t.reconciled
                      ? 'border-success/30 bg-success/10'
                      : 'border-surface-border bg-surface'
                  }`}
                >
                  <div className="flex justify-between">
                    <span className="text-white truncate max-w-[60%]">{t.description ?? '—'}</span>
                    <span className={t.direction === 'inflow' ? 'text-success font-mono' : 'text-danger font-mono'}>
                      {t.direction === 'inflow' ? '+' : '−'}{formatMYR(t.amount)}
                    </span>
                  </div>
                  <p className="text-muted text-xs mt-0.5">{formatDisplayDate(t.txn_date)}</p>
                </div>
              ))}
            </div>
          </div>
          <div>
            <p className="text-xs text-muted uppercase mb-3">Journal Entries</p>
            <div className="space-y-2">
              {ledgerEntries.length === 0 ? (
                <p className="text-muted text-sm">No journal entries</p>
              ) : ledgerEntries.map((e: any) => (
                <div key={e.id} className="p-3 rounded-lg border border-surface-border bg-surface text-sm">
                  <div className="flex justify-between">
                    <span className="text-white truncate max-w-[70%]">{e.description}</span>
                    <span className="text-muted font-mono text-xs">{e.reference ?? '—'}</span>
                  </div>
                  <p className="text-muted text-xs mt-0.5">{formatDisplayDate(e.entry_date)}</p>
                </div>
              ))}
            </div>
          </div>
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 2: Create app/api/ledger/route.ts**

```ts
import { createClient } from '@/lib/supabase/server'
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const orgId = searchParams.get('orgId')
  const limit = parseInt(searchParams.get('limit') ?? '50')
  if (!orgId) return NextResponse.json({ error: 'orgId required' }, { status: 400 })

  const supabase = createClient()
  const { data, error } = await supabase
    .from('journal_entries')
    .select('id, entry_date, description, reference, source, status')
    .eq('org_id', orgId)
    .order('entry_date', { ascending: false })
    .limit(limit)

  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json({ data })
}
```

- [ ] **Step 3: Create n8n/workflows/04-ap-overdue-alerts.json**

```json
{
  "name": "04 - AP Overdue Alerts",
  "nodes": [
    {
      "parameters": {
        "rule": { "interval": [{ "field": "cronExpression", "expression": "0 9 * * *" }] }
      },
      "id": "d4e5f6g7-0004-0004-0004-000000000001",
      "name": "Daily 9am",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.2,
      "position": [250, 300]
    },
    {
      "parameters": {
        "operation": "getAll",
        "schema": { "value": "public" },
        "table": { "value": "invoices" },
        "filters": {
          "conditions": [
            { "keyName": "type", "condition": "eq", "keyValue": "payable" },
            { "keyName": "status", "condition": "in", "keyValue": "pending,approved" }
          ]
        }
      },
      "id": "d4e5f6g7-0004-0004-0004-000000000002",
      "name": "Get Pending Payables",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [500, 300]
    },
    {
      "parameters": {
        "jsCode": "const today = new Date().toISOString().split('T')[0];\nconst overdue = $input.all().filter(item => item.json.due_date && item.json.due_date <= today);\nif (overdue.length === 0) return [];\nconst lines = overdue.map(i => `• ${i.json.vendor_or_customer ?? 'Unknown'} — MYR ${i.json.amount} (due ${i.json.due_date})`).join('\\n');\nreturn [{ json: { count: overdue.length, lines, ids: overdue.map(i => i.json.id) } }];"
      },
      "id": "d4e5f6g7-0004-0004-0004-000000000003",
      "name": "Filter Overdue",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [750, 300]
    },
    {
      "parameters": {
        "authentication": "webhook",
        "webhookUrl": "={{ $env.SLACK_WEBHOOK_URL }}",
        "text": "=⚠️ *{{ $json.count }} Overdue Payable(s)*\n{{ $json.lines }}"
      },
      "id": "d4e5f6g7-0004-0004-0004-000000000004",
      "name": "Slack Alert",
      "type": "n8n-nodes-base.slack",
      "typeVersion": 2.2,
      "position": [1000, 300]
    }
  ],
  "connections": {
    "Daily 9am": { "main": [[{ "node": "Get Pending Payables", "type": "main", "index": 0 }]] },
    "Get Pending Payables": { "main": [[{ "node": "Filter Overdue", "type": "main", "index": 0 }]] },
    "Filter Overdue": { "main": [[{ "node": "Slack Alert", "type": "main", "index": 0 }]] }
  },
  "active": false,
  "settings": { "executionOrder": "v1" }
}
```

- [ ] **Step 4: Commit**

```bash
git add app/\(dashboard\)/reconciliation/ app/api/ledger/ n8n/workflows/04-ap-overdue-alerts.json
git commit -m "feat: add reconciliation UI, ledger API, AP overdue n8n workflow"
```

---

# Phase 7: Audit + Hardening

**Goal:** Immutable audit log page, role-based route protection, anomaly detection, forecasting stub, error boundaries.

## File Map

| File | Purpose |
|---|---|
| `app/(dashboard)/audit/page.tsx` | Audit log table (immutable, filtered) |
| `app/api/ai/anomaly/route.ts` | Anomaly detection via MiniMax |
| `app/(dashboard)/forecasting/page.tsx` | Forecasting page (basic) |
| `n8n/workflows/05-anomaly-detection.json` | 6-hourly anomaly detection + Slack |
| `middleware.ts` | Updated with role-based protection |

---

### Task 31: Audit Log Page

- [ ] **Step 1: Create app/api/audit/route.ts**

```ts
import { createClient } from '@/lib/supabase/server'
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const orgId = searchParams.get('orgId')
  const entityType = searchParams.get('entityType')
  const from = searchParams.get('from')
  const to = searchParams.get('to')
  const page = parseInt(searchParams.get('page') ?? '1')
  const limit = 50
  if (!orgId) return NextResponse.json({ error: 'orgId required' }, { status: 400 })

  const supabase = createClient()
  let query = supabase
    .from('audit_log')
    .select('id, action, entity_type, entity_id, before_state, after_state, created_at, user_id', { count: 'exact' })
    .eq('org_id', orgId)
    .order('created_at', { ascending: false })
    .range((page - 1) * limit, page * limit - 1)

  if (entityType) query = query.eq('entity_type', entityType)
  if (from) query = query.gte('created_at', from)
  if (to) query = query.lte('created_at', to)

  const { data, count, error } = await query
  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json({ data, count })
}
```

- [ ] **Step 2: Replace app/(dashboard)/audit/page.tsx**

```tsx
'use client'

import { useEffect, useState } from 'react'
import { useOrg } from '@/components/shared/OrgProvider'
import { PageHeader } from '@/components/shared/PageHeader'

export default function AuditPage() {
  const { orgId } = useOrg()
  const [logs, setLogs] = useState<any[]>([])
  const [count, setCount] = useState(0)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    if (!orgId) return
    fetch(`/api/audit?orgId=${orgId}`)
      .then((r) => r.json())
      .then((j) => { setLogs(j.data ?? []); setCount(j.count ?? 0); setLoading(false) })
  }, [orgId])

  return (
    <div>
      <PageHeader title="Audit Trail" description={`${count} entries`} />
      {loading ? (
        <div className="space-y-2">{Array.from({ length: 10 }).map((_, i) => <div key={i} className="h-10 bg-surface animate-pulse rounded-md" />)}</div>
      ) : (
        <div className="rounded-lg border border-surface-border overflow-hidden">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b border-surface-border bg-surface/50">
                {['Timestamp', 'Action', 'Entity Type', 'Entity ID'].map((h) => (
                  <th key={h} className="px-4 py-3 text-left text-xs text-muted uppercase font-medium">{h}</th>
                ))}
              </tr>
            </thead>
            <tbody>
              {logs.length === 0 ? (
                <tr><td colSpan={4} className="px-4 py-12 text-center text-muted">No audit entries</td></tr>
              ) : logs.map((log) => (
                <tr key={log.id} className="border-b border-surface-border/40 hover:bg-surface/50">
                  <td className="px-4 py-3 text-muted text-xs font-mono">
                    {new Date(log.created_at).toLocaleString('en-MY')}
                  </td>
                  <td className="px-4 py-3">
                    <span className="text-xs bg-accent/20 text-accent border border-accent/30 rounded px-2 py-0.5">
                      {log.action}
                    </span>
                  </td>
                  <td className="px-4 py-3 text-muted">{log.entity_type}</td>
                  <td className="px-4 py-3 text-muted text-xs font-mono truncate max-w-xs">{log.entity_id}</td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 3: Commit**

```bash
git add app/api/audit/ app/\(dashboard\)/audit/
git commit -m "feat: add audit log API and page"
```

---

### Task 32: Anomaly Detection + n8n Workflow

- [ ] **Step 1: Create app/api/ai/anomaly/route.ts**

```ts
import { createAdminClient } from '@/lib/supabase/admin'
import { minimax, MINIMAX_MODEL } from '@/lib/minimax'
import { NextResponse } from 'next/server'

export async function POST(request: Request) {
  const { orgId } = await request.json()
  const supabase = createAdminClient()

  const today = new Date().toISOString().split('T')[0]
  const thirtyDaysAgo = new Date(Date.now() - 30 * 24 * 60 * 60 * 1000).toISOString().split('T')[0]

  const { data: transactions } = await supabase
    .from('transactions')
    .select('id, description, amount, direction, txn_date, source')
    .eq('org_id', orgId)
    .gte('txn_date', thirtyDaysAgo)
    .order('txn_date', { ascending: false })

  if (!transactions || transactions.length < 5) {
    return NextResponse.json({ anomalies: [] })
  }

  const byDirection = {
    inflow: transactions.filter((t) => t.direction === 'inflow').map((t) => t.amount),
    outflow: transactions.filter((t) => t.direction === 'outflow').map((t) => t.amount),
  }

  function stats(arr: number[]) {
    const mean = arr.reduce((s, v) => s + v, 0) / arr.length
    const variance = arr.reduce((s, v) => s + Math.pow(v - mean, 2), 0) / arr.length
    return { mean, stdDev: Math.sqrt(variance) }
  }

  const inflowStats = stats(byDirection.inflow)
  const outflowStats = stats(byDirection.outflow)

  const recentTxns = transactions.slice(0, 20)
  const anomalies = recentTxns.filter((t) => {
    const s = t.direction === 'inflow' ? inflowStats : outflowStats
    return Math.abs(t.amount - s.mean) > 2 * s.stdDev
  })

  if (anomalies.length === 0) return NextResponse.json({ anomalies: [] })

  const response = await minimax.chat.completions.create({
    model: MINIMAX_MODEL,
    max_tokens: 400,
    messages: [{
      role: 'user',
      content: `You are a financial fraud/anomaly analyst. Review these unusual transactions and explain why they are anomalous.

ANOMALOUS TRANSACTIONS:
${anomalies.map((t) => `${t.txn_date} | ${t.direction} | MYR ${t.amount} | ${t.description}`).join('\n')}

CONTEXT: 30-day averages — Inflow mean: MYR ${inflowStats.mean.toFixed(0)}, Outflow mean: MYR ${outflowStats.mean.toFixed(0)}

Respond with valid JSON only:
{"anomalies":[{"id":"...","description":"...","severity":"low|medium|high","reason":"..."}]}`
    }],
  })

  let result
  try {
    const raw = response.choices[0]?.message?.content ?? '{"anomalies":[]}'
    result = JSON.parse(raw.replace(/```json|```/g, '').trim())
  } catch {
    result = { anomalies: anomalies.map((t) => ({ id: t.id, description: t.description, severity: 'medium', reason: 'Statistical outlier' })) }
  }

  return NextResponse.json(result)
}
```

- [ ] **Step 2: Create n8n/workflows/05-anomaly-detection.json**

```json
{
  "name": "05 - Anomaly Detection",
  "nodes": [
    {
      "parameters": {
        "rule": { "interval": [{ "field": "hours", "hoursInterval": 6 }] }
      },
      "id": "e5f6g7h8-0005-0005-0005-000000000001",
      "name": "Every 6 Hours",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.2,
      "position": [250, 300]
    },
    {
      "parameters": {
        "url": "={{ $env.CFO_APP_URL }}/api/ai/anomaly",
        "method": "POST",
        "sendHeaders": true,
        "headerParameters": { "parameters": [{ "name": "Content-Type", "value": "application/json" }] },
        "sendBody": true,
        "bodyParameters": { "parameters": [{ "name": "orgId", "value": "={{ $env.CFO_ORG_ID }}" }] }
      },
      "id": "e5f6g7h8-0005-0005-0005-000000000002",
      "name": "Run Anomaly Detection",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [500, 300]
    },
    {
      "parameters": {
        "conditions": {
          "conditions": [{ "leftValue": "={{ $json.anomalies.length }}", "rightValue": 0, "operator": { "type": "number", "operation": "gt" } }]
        }
      },
      "id": "e5f6g7h8-0005-0005-0005-000000000003",
      "name": "Has Anomalies?",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2,
      "position": [750, 300]
    },
    {
      "parameters": {
        "authentication": "webhook",
        "webhookUrl": "={{ $env.SLACK_WEBHOOK_URL }}",
        "text": "=🚨 *{{ $('Run Anomaly Detection').first().json.anomalies.length }} Anomalous Transaction(s) Detected*\n{{ $('Run Anomaly Detection').first().json.anomalies.map(a => `• ${a.description} — ${a.severity} severity: ${a.reason}`).join('\\n') }}"
      },
      "id": "e5f6g7h8-0005-0005-0005-000000000004",
      "name": "Slack Anomaly Alert",
      "type": "n8n-nodes-base.slack",
      "typeVersion": 2.2,
      "position": [1000, 250]
    }
  ],
  "connections": {
    "Every 6 Hours": { "main": [[{ "node": "Run Anomaly Detection", "type": "main", "index": 0 }]] },
    "Run Anomaly Detection": { "main": [[{ "node": "Has Anomalies?", "type": "main", "index": 0 }]] },
    "Has Anomalies?": { "main": [[{ "node": "Slack Anomaly Alert", "type": "main", "index": 0 }], []] }
  },
  "active": false,
  "settings": { "executionOrder": "v1" }
}
```

- [ ] **Step 3: Commit**

```bash
git add app/api/ai/anomaly/ n8n/workflows/05-anomaly-detection.json
git commit -m "feat: add anomaly detection API (statistical + MiniMax) and n8n 6-hourly workflow"
```

---

### Task 33: Role-Based Middleware + Forecasting Page

- [ ] **Step 1: Update middleware.ts with role-based protection**

```ts
import { createServerClient } from '@supabase/ssr'
import { NextResponse, type NextRequest } from 'next/server'

const ROLE_REQUIRED: Record<string, string[]> = {
  '/settings': ['owner'],
  '/audit': ['owner', 'cfo', 'auditor'],
  '/reports': ['owner', 'cfo', 'finance', 'auditor'],
}

export async function middleware(request: NextRequest) {
  let supabaseResponse = NextResponse.next({ request })

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() { return request.cookies.getAll() },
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

  if (user) {
    for (const [route, roles] of Object.entries(ROLE_REQUIRED)) {
      if (pathname.startsWith(route)) {
        const { data: membership } = await supabase
          .from('org_members')
          .select('role')
          .eq('user_id', user.id)
          .single()
        if (!membership || !roles.includes(membership.role)) {
          return NextResponse.redirect(new URL('/dashboard', request.url))
        }
        break
      }
    }
  }

  return supabaseResponse
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)'],
}
```

- [ ] **Step 2: Replace app/(dashboard)/forecasting/page.tsx**

```tsx
'use client'

import { useEffect, useState } from 'react'
import { useOrg } from '@/components/shared/OrgProvider'
import { PageHeader } from '@/components/shared/PageHeader'
import { formatMYR } from '@/lib/utils/currency'
import {
  LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer,
} from 'recharts'

export default function ForecastingPage() {
  const { orgId } = useOrg()
  const [snapshots, setSnapshots] = useState<any[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    if (!orgId) return
    fetch(`/api/cash/snapshots?orgId=${orgId}&days=30`)
      .then((r) => r.json())
      .then((j) => { setSnapshots(j.data ?? []); setLoading(false) })
  }, [orgId])

  const chartData = snapshots.map((s) => ({
    date: s.snapshot_date.slice(5),
    Cash: s.total_cash,
  }))

  return (
    <div>
      <PageHeader title="Forecasting" description="30-day cash trend · AI forecasting coming soon" />
      {loading ? (
        <div className="h-64 bg-surface animate-pulse rounded-xl" />
      ) : (
        <div className="bg-surface border border-surface-border rounded-xl p-6">
          <p className="text-xs text-muted uppercase mb-4">Cash Balance — Last 30 Days</p>
          {chartData.length === 0 ? (
            <p className="text-muted text-sm">No snapshot data yet. Snapshots are recorded daily at 11:59pm via n8n.</p>
          ) : (
            <ResponsiveContainer width="100%" height={220}>
              <LineChart data={chartData}>
                <CartesianGrid strokeDasharray="3 3" stroke="#2a2d3a" vertical={false} />
                <XAxis dataKey="date" tick={{ fontSize: 11, fill: '#94a3b8' }} axisLine={false} tickLine={false} />
                <YAxis
                  tick={{ fontSize: 11, fill: '#94a3b8' }}
                  axisLine={false}
                  tickLine={false}
                  tickFormatter={(v) => `${(v / 1000).toFixed(0)}k`}
                />
                <Tooltip
                  contentStyle={{ background: '#1a1d27', border: '1px solid #2a2d3a', borderRadius: 8 }}
                  formatter={(v: number) => formatMYR(v)}
                />
                <Line
                  type="monotone"
                  dataKey="Cash"
                  stroke="#6366f1"
                  strokeWidth={2}
                  dot={false}
                />
              </LineChart>
            </ResponsiveContainer>
          )}
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 3: Add error boundaries to dashboard page**

Create `components/shared/ErrorBoundary.tsx`:

```tsx
'use client'

import { Component, type ReactNode } from 'react'

interface Props { children: ReactNode; fallback?: ReactNode }
interface State { hasError: boolean }

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props)
    this.state = { hasError: false }
  }
  static getDerivedStateFromError() { return { hasError: true } }
  render() {
    if (this.state.hasError) {
      return this.props.fallback ?? (
        <div className="p-4 bg-danger/10 border border-danger/30 rounded-lg text-danger text-sm">
          Something went wrong loading this component.
        </div>
      )
    }
    return this.props.children
  }
}
```

Wrap each card in `app/(dashboard)/dashboard/page.tsx` with `<ErrorBoundary>`.

- [ ] **Step 4: Final commit**

```bash
git add middleware.ts app/\(dashboard\)/forecasting/ app/\(dashboard\)/audit/ components/shared/ErrorBoundary.tsx
git commit -m "feat: add role-based middleware, forecasting trend chart, anomaly detection, and error boundaries"
```

---

## All Phases Complete ✓

```bash
git push origin main
npm test
```

**Expected:** All tests pass. Full app running at http://localhost:3000 with:
- ✓ Auth (login + magic link)
- ✓ Dashboard (cash, runway, chart, alerts, outlets)
- ✓ Transactions (table, drawer, AI classification badges)
- ✓ Reports (P&L with AI narrative)
- ✓ Copilot (streaming MiniMax chat)
- ✓ Payables + Receivables
- ✓ Reconciliation (two-column UI)
- ✓ Audit log
- ✓ Forecasting (30-day trend)
- ✓ 5 n8n workflows importable
- ✓ Role-based access control
