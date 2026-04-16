# PDCA Performance Dashboard — PRD

**Version:** 1.0 | **Date:** April 2026 | **Author:** Akash (Developer)
**Stack:** Next.js · TypeScript · SQLite · shadcn/ui · Recharts · Geist

---

## 1. Overview

Internal web app to track engineer, sub-team, and overall PDCA team performance. Replaces manual Excel reporting. Admin enters data once a month; all metrics are computed on the fly.

**Hierarchy:**
- Level 1 — PDCA Overall (all 8 sub-teams combined)
- Level 2 — Sub-Team (one of 8)
- Level 3 — Engineer (individual profile)

---

## 2. Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Database | SQLite via better-sqlite3 |
| ORM | Drizzle ORM |
| UI Components | shadcn/ui (required) |
| Styling | Tailwind CSS |
| Charts | Recharts |
| Font | Geist |
| Auth | next-auth v5 (credentials) |
| Export | react-to-pdf + docx npm package |
| AI Summary | Anthropic Claude API (claude-sonnet-4-20250514) |
| Icons | Lucide React |

All open-source. Runs locally. Deploy by cloning repo, placing `pdca_performance.db` in project root, and running `npm run build && npm start`.

---

## 3. Design System

**Primary color:** `#066CF4` (blue)
**Background:** `#FFFFFF` (white)

| Token | Hex | Usage |
|---|---|---|
| `--primary` | `#066CF4` | Buttons, links, active states, chart primary line |
| `--primary-dark` | `#0451C4` | Hover on primary |
| `--primary-light` | `#EFF6FF` | Card backgrounds, badge fills, table alternates |
| `--foreground` | `#0A0A0A` | Body text, headings |
| `--muted` | `#6B7280` | Secondary text, labels |
| `--border` | `#DBEAFE` | Card/table borders |
| `--success` | `#10B981` | Positive productivity (green) |
| `--danger` | `#EF4444` | Negative productivity (red) |
| `--warning` | `#F59E0B` | Near-baseline values |
| `--sidebar` | `#F8FAFF` | Left sidebar background |

**Typography:** Geist throughout. Large KPI numbers 32–40px bold. Body 14px. Sidebar labels 13px.

**Cards:** white bg, 1px `#DBEAFE` border, border-radius 12px, subtle shadow.

**Gradients:** allowed on hero KPI cards (e.g. `#066CF4` → `#0451C4` with white text).

**Sidebar active item:** `#EFF6FF` bg + 3px `#066CF4` left border.

**Productivity badges:** green pill ≥ 0%, red pill < 0%, amber within ±5% of baseline.

---

## 4. Authentication & Access Control

| Role | Access | Creation |
|---|---|---|
| Developer | Full access — all data, settings, invite code mgmt | Hardcoded: `akash@eaton.com` / `admin123` |
| Admin | Data entry, all dashboards, export, AI summary, manage engineers | Via 6-digit invite code |
| Viewer | Read-only (future v2, not in v1) | — |

**Pre-seeded invite codes (hardcoded in source, single-use):**

| Code | Label |
|---|---|
| `EATON-A1B2C3` | Admin Slot 1 |
| `EATON-D4E5F6` | Admin Slot 2 |
| `EATON-G7H8I9` | Admin Slot 3 |
| `EATON-J0K1L2` | Admin Slot 4 |

Developer can view/regenerate/deactivate codes from Settings > Access Control.

---

## 5. Database Schema

SQLite file: `pdca_performance.db` — placed in project root. Accessed server-side only via better-sqlite3. **All metrics computed at runtime, never stored.**

| Table | Purpose |
|---|---|
| `sub_teams` | name, baseline, goal, improvement_goal, year |
| `employees` | name, sub_team_id, active, year |
| `employee_targets` | baseline, ytd_goal, total_yearly_goal, jan–dec monthly targets per employee per year |
| `monthly_employee_actuals` | orders_done per employee per month (admin input) |
| `monthly_subteam_actuals` | tenrox_hours + orders_done per sub-team per month (admin input) |
| `employee_month_notes` | reason_codes (JSON array), free_text, ai_summary — per engineer per month |
| `users` | email, hashed password, role, invite_code_used |
| `invite_codes` | code, label, used bool, used_by, used_at |

---

## 6. Sub-Team Reference Data (2026, fixed)

| Sub-Team | Baseline | Goal | Improvement Goal |
|---|---|---|---|
| MVA WD | 70 | 73 | 5% |
| MCC-WD | 66 | 69 | 4% |
| MCC-AM | 74 | 80 | 8% |
| MCC-COE | 73 | 80 | 10% |
| LVA WD | 72 | 75 | 4% |
| LVA COE | 69 | 74 | 7% |
| MVCA | 63 | 67 | 6% |
| MVS COE | 80 | 92 | 15% |

**PDCA Overall:** Baseline = 67 | Goal = 70 | Improvement Goal = 5%
**Constant:** 1 FTE = 150.75 hours

---

## 7. Calculated Metrics (never stored, always computed)

### Engineer Level

| Metric | Formula |
|---|---|
| YTD Orders/Month | `SUM(orders Jan→current) ÷ months elapsed` |
| Productivity vs Baseline | `(YTD orders/month − baseline) ÷ baseline × 100` |
| Progress vs 2026 Goal | `SUM(orders Jan→current) ÷ total_yearly_goal × 100` |
| Monthly Productivity (month M) | `(orders_done[M] − month_target[M]) ÷ month_target[M] × 100` |

### Sub-Team Level

| Metric | Formula |
|---|---|
| FTE (month M) | `tenrox_hours[M] ÷ 150.75` |
| Orders/FTE/Month (month M) | `orders_done[M] ÷ FTE[M]` |
| YTD Orders/FTE/Month | `AVG(Orders/FTE for each month Jan→current)` |
| Productivity vs Baseline | `(YTD Orders/FTE − sub_team.baseline) ÷ sub_team.baseline × 100` |
| Progress vs Goal | YTD Orders/FTE/Month vs sub_team.goal |

### PDCA Overall Level

| Metric | Formula |
|---|---|
| Total FTE (month M) | `SUM(all 8 sub-team tenrox_hours, month M) ÷ 150.75` |
| Total Orders (month M) | `SUM(all 8 sub-team orders_done, month M)` |
| Orders/FTE/Month (month M) | `Total Orders[M] ÷ Total FTE[M]` |
| YTD Orders/FTE/Month | `AVG(PDCA Orders/FTE for each month Jan→current)` |
| Productivity vs Baseline | `(YTD Orders/FTE − 67) ÷ 67 × 100` |
| Progress vs Goal | YTD Orders/FTE/Month vs 70 |

---

## 8. Pages & Routes

| Route | Page | Access |
|---|---|---|
| `/login` | Login | Public |
| `/register` | Register with invite code | Public |
| `/dashboard` | PDCA Overall (Level 1) | All roles |
| `/dashboard/subteam/[name]` | Sub-Team Dashboard (Level 2) | All roles |
| `/dashboard/engineer/[id]` | Engineer Profile (Level 3) | All roles |
| `/admin/data-entry` | Monthly Data Entry | Admin + Developer |
| `/admin/engineers` | Manage Engineers | Admin + Developer |
| `/settings` | App Settings, Invite Codes, Year Setup | Developer only |

---

## 9. Layout

Fixed left sidebar (240px) + main content area. No top navbar.

**Sidebar:**
- App logo / "PDCA Dashboard"
- Overview → `/dashboard`
- Sub-Teams → collapsible list of all 8
- Engineers → searchable list
- Data Entry (admin/dev only)
- Settings (dev only)
- Bottom: user avatar, name, role badge, logout

**Main content:** breadcrumb → KPI card row → charts → table → export button (top-right).

Sidebar collapses to icon-only (60px) on toggle.

---

## 10. Page Specifications

### `/dashboard` — PDCA Overall

**KPI Cards:**
- Current Month Orders/FTE + delta vs last month
- YTD Orders/FTE/Month + vs baseline (67)
- Total FTE this month
- YTD Productivity vs Baseline (% badge)

**Charts:**
- Line chart: Orders/FTE/Month trend (Jan→current) with baseline (67) and goal (70) reference lines
- Bar chart: All 8 sub-teams current month Orders/FTE — colored by above/below baseline

**Sub-Team Table:**
Columns: Sub-Team | Baseline | Goal | FTE (current month) | Orders/FTE YTD | Productivity % | Improvement Goal
Row click → navigates to sub-team page.

---

### `/dashboard/subteam/[name]` — Sub-Team

**KPI Cards:** Current Month FTE | Current Month Orders/FTE | YTD Orders/FTE vs Baseline vs Goal | YTD Productivity %

**Charts:**
- Line chart: Monthly Orders/FTE trend with baseline + goal reference lines
- Bar chart: Tenrox Hours per month

**Engineers Table:**
Columns: Engineer | YTD Orders/Month | Productivity vs Baseline | Progress vs Goal | Latest Month Orders
Row click → engineer profile.

---

### `/dashboard/engineer/[id]` — Engineer Profile

**Profile Header:** Name, sub-team badge, baseline, YTD goal, yearly goal, initials avatar.

**KPI Cards:** YTD Orders/Month | Progress vs 2026 Goal (%) | Current Month Productivity (%) | Total Orders YTD

**Charts:**
- Bar chart: Monthly orders done vs monthly target side-by-side (Jan→current)
- Line chart: Running YTD Orders/Month vs baseline reference line

**Monthly Breakdown Table:**
Columns: Month | Target | Orders Done | Monthly Productivity % | Reason Codes

**Reason Codes & AI Summary (per month, on engineer profile only):**
- Admin selects reason code pills for a specific month (H1–H5 or L1–L10)
- Optional free-text note
- "Generate AI Summary" button → calls API → 2–3 paragraph narrative → stored
- If summary exists: shows in styled card with regenerate option

---

### `/admin/data-entry` — Monthly Data Entry

1. Select Year + Month
2. Enter orders done per engineer — table grouped by sub-team, editable orders column
3. Enter Tenrox hours per sub-team — 8 rows
4. Validation — app checks sub-team orders ≈ sum of engineer orders, shows warnings
5. Confirm & Save — upserts to `monthly_employee_actuals` and `monthly_subteam_actuals`

Admin can re-open any past month to edit.

---

## 11. Reason Codes (Engineer Profile only)

### High Productivity

| Code | Reason |
|---|---|
| H1 | Orders higher than goal but Tenrox hours not updated |
| H2 | Request from plant to expedite jobs |
| H3 | Estimation higher compared to execution |
| H4 | Old/experienced resources working during spike |
| H5 | Process inefficiency |

### Low Productivity

| Code | Reason | Detail |
|---|---|---|
| L1 | Training & onboarding | Initial ramp-up phase |
| L2 | New hires | ~6 weeks training + ~4 months to full productivity |
| L3 | Carry-over jobs | Previous backlog impacts current performance |
| L4 | Cross pollination | Resource shifting between tasks |
| L5 | Less order flow | Reduced incoming work |
| L6 | Mentoring & coaching | Senior time spent on support |
| L7 | In-progress orders | Work not yet completed |
| L8 | Plant travel | Time spent off execution |
| L9 | ETO global assignment | External project allocation |
| L10 | DA assignment | Other internal assignments |

Codes render as small clickable pills. Admin selects one or more per engineer per month. Stored as JSON array in `employee_month_notes.reason_codes`.

---

## 12. AI Summary

Triggered manually via "Generate AI Summary" button on engineer profile for a specific month.

**Input to AI:**
- Engineer name, sub-team, month/year
- Orders done, monthly target, monthly productivity %, YTD orders/month, productivity vs baseline
- Selected reason codes (full labels)
- Admin free-text note (if any)

**Output:** 2–3 paragraph narrative. Stored in `employee_month_notes.ai_summary`.

**API route:** `POST /api/ai/summary`
**Model:** `claude-sonnet-4-20250514`
**Key:** `ANTHROPIC_API_KEY` in `.env.local`

---

## 13. Export

Available at every dashboard level via button top-right.

| Level | Exports |
|---|---|
| PDCA Overall | KPI cards + trend chart + sub-team table → PDF / Word |
| Sub-Team | KPI cards + trend chart + engineers table → PDF / Word |
| Engineer | Full profile: KPIs + charts + monthly table + AI summaries → PDF / Word |

PDF via `react-to-pdf`. Word via `docx` npm package.

---

## 14. Project File Structure

```
pdca-dashboard/
├── pdca_performance.db          ← SQLite file (place here)
├── .env.local
├── app/
│   ├── (auth)/login/page.tsx
│   ├── (auth)/register/page.tsx
│   ├── dashboard/page.tsx
│   ├── dashboard/subteam/[name]/page.tsx
│   ├── dashboard/engineer/[id]/page.tsx
│   ├── admin/data-entry/page.tsx
│   ├── admin/engineers/page.tsx
│   └── settings/page.tsx
├── components/
│   ├── ui/                      ← shadcn components
│   ├── charts/                  ← Recharts wrappers
│   ├── dashboard/               ← KPI cards, tables, export btn
│   └── layout/                  ← Sidebar, Shell, Breadcrumb
├── lib/
│   ├── db.ts                    ← better-sqlite3 connection
│   ├── queries/                 ← all DB query functions
│   ├── calculations.ts          ← all formula logic (pure functions)
│   └── auth.ts                  ← next-auth config
└── app/api/
    ├── ai/summary/route.ts
    └── data/
```

---

## 15. Environment Variables

```
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=<random 32-char string>
ANTHROPIC_API_KEY=sk-ant-...
DB_PATH=./pdca_performance.db
```

---

## 16. Setup

**Development:**
```bash
git clone <repo> && cd pdca-dashboard
# place pdca_performance.db in root
cp .env.example .env.local  # fill values
npm install
npm run dev
# → http://localhost:3000
# Login: akash@eaton.com / admin123
```

**Production (24/7 PC):**
```bash
git clone <repo> && cd pdca-dashboard
# place pdca_performance.db in root
# fill .env.local with server IP
npm install && npm run build && npm start
# optional: pm2 start npm -- start
```

---

## 17. Multi-Year Support (2027+)

All tables have a `year` column. 2026 data untouched when setting up 2027.

Settings > New Year Setup: admin enters new sub-team baselines/goals + new engineer targets. Can clone from prior year with one click. Year switcher in sidebar lets you view any historical year.

---

## 18. Out of Scope for v1

- Viewer role (read-only accounts)
- Mobile layout (desktop-first in v1)
- Bulk Excel import for data entry
- Email notifications
- Dark mode
- PBI team (currently blank in source data)
