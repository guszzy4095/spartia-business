# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **Important:** This project uses **Next.js 16.2.1** with **React 19** and **Tailwind CSS v4** — all of which have breaking changes from prior versions. Before writing code, check `node_modules/next/dist/docs/` for current APIs. Heed any deprecation notices.

## Commands

```bash
npm run dev       # Start dev server at http://localhost:3000
npm run build     # Production build (also runs TypeScript type-check)
npm run lint      # ESLint
npm run start     # Start production server (requires build first)
```

Node.js must be on PATH. If `npx`/`npm` is not found, add it: `export PATH="$PATH:/c/Program Files/nodejs"`.

TypeScript errors surface only during `npm run build` — there is no standalone `tsc` watch script. Run the build to catch type issues.

## Architecture

**Framework:** Next.js 16 App Router (`src/app/`), TypeScript strict mode, Tailwind CSS v4, Framer Motion, Recharts, Lucide React.

**Path alias:** `@/` maps to `src/`.

### State management

All app state lives in two React Contexts (`src/contexts/`):

- **`AppContext`** — transactions, assets, goals, sidebar collapsed state. Exposes mutation helpers (`addTransaction`, `addAsset`, `addGoal`, `updateGoal`, `toggleSidebar`). Seeded from mock data on mount.
- **`SpartyContext`** — Sparty's mood (`SpartyMoodType`), current phrase, chat messages, typing indicator. Mood drives the avatar expression and greeting phrase.

Both providers wrap the entire app in `src/app/layout.tsx`.

### Data layer

All data is mock/in-memory — no backend or persistence. Source of truth:

- `src/data/mockTransactions.ts` — 25 sample transactions (3 months: Jan–Mar 2026)
- `src/data/mockPortfolio.ts` — 12 assets (B3, BDR, FII, Crypto) + `getPortfolioTotal()` / `getAllocationData()` helpers
- `src/data/mockGoals.ts` — 4 goals (Emergência, Japão, Apartamento, MBA)
- `src/data/spartyPhrases.ts` — phrases keyed by `SpartyMoodType`; use `getSpartyPhrase(mood)` to pick a random one
- `src/data/categories.ts` — 12 expense categories with icon, color, and optional budget cap (alimentação, transporte, moradia, lazer, saúde, educação, roupas, tecnologia, salário, freelance, investimentos, outros)

### Types

All shared TypeScript types are in `src/types/index.ts`:

**Interfaces:** `Transaction`, `Asset`, `Goal`, `Category`, `ChatMessage`, `UserProfile`, `Achievement`

**Enums / union types:**
- `TransactionType` = `'receita' | 'despesa'`
- `AssetType` = `'acao_b3' | 'bdr' | 'fii' | 'crypto' | 'nft' | 'renda_fixa'`
- `GoalStatus` = `'active' | 'completed' | 'overdue'`
- `SpartyMoodType` = `'greeting' | 'victory' | 'alert' | 'strategic' | 'protector' | 'motivator' | 'sleepy'`

### Utilities (`src/utils/`)

- `formatters.ts` — `formatCurrency`, `formatPercent`, `formatDate`, `formatShortDate`, `formatCompact`, `getDaysUntil`
- `calculations.ts` — `getTotalBalance`, `getMonthExpenses`, `getMonthIncome`, `getPortfolioValue`, `getPortfolioCost`, `getPortfolioReturn`, `getGoalProgress`, `getCategoryExpenses`
- `spartyLogic.ts` — `determineMood(budgetUsagePercent, hasRecentGoalCompleted, streakDays)` → `SpartyMoodType`

### Design system

Dark-first. Key color tokens (use as Tailwind arbitrary values):

| Token | Hex |
|---|---|
| Background | `#1A1A2E` |
| Card | `#2A2A42` |
| Gold (primary CTA) | `#D4A44C` |
| Orange (Sparty/gamification) | `#E8873A` |
| Success | `#00D68F` |
| Danger | `#FF4757` |
| Border | `#3A3A5A` |
| Text primary | `#E8E0D0` |
| Text secondary | `#A0A0B8` |
| Text muted | `#6A6A8A` |

**Card pattern:** `bg-[#2A2A42] border border-[#3A3A5A] rounded-2xl p-6 hover:border-[#D4A44C]/30 transition-all duration-300`

**CTA button:** `bg-gradient-to-r from-[#D4A44C] to-[#C47A2E] text-[#1A1A2E] font-bold rounded-xl`

Reusable primitives in `src/components/ui/`: `Card`, `Button` (variants: `cta`, `secondary`, `ghost`, `danger`), `Modal` (glassmorphism), `Badge`, `ProgressBar`, `AnimatedNumber`, `Skeleton`, `EmptyState`, `ConfettiEffect`.

### Recharts tooltip formatter typing

Recharts v3 does not export `ValueType`. Type tooltip formatters as `(v: unknown)` and cast inside:

```tsx
formatter={(v: unknown) => [`R$ ${Number(v).toFixed(2)}`, 'Label']}
```

### Layout

`src/app/layout.tsx` renders:
- `<Sidebar>` — fixed left, 280px (collapsible to 80px via `AppContext.toggleSidebar`), hidden on mobile
- `<TopBar>` — sticky top bar with greeting from `SpartyContext.currentPhrase`
- `<MobileNav>` — fixed bottom nav, visible only on mobile (`lg:hidden`)
- Main content offset with `lg:ml-[280px]` and bottom padding `pb-20 lg:pb-0`

The root `/` page redirects immediately to `/dashboard`.

### Pages / Routes

| Route | File | Description |
|---|---|---|
| `/` | `src/app/page.tsx` | Redirect → `/dashboard` |
| `/dashboard` | `src/app/dashboard/page.tsx` | Balance, quick stats, charts, recent transactions, goal progress |
| `/gastos` | `src/app/gastos/page.tsx` | Budget cards, spending breakdown, recurring alerts, transaction list |
| `/carteira` | `src/app/carteira/page.tsx` | Portfolio summary, allocation chart, performance chart, asset list |
| `/metas` | `src/app/metas/page.tsx` | Rank badge, goal cards, goal simulation, achievements, confetti |
| `/perfil` | `src/app/perfil/page.tsx` | User warrior card, XP, streak, stats, settings toggles |
| `/sparty-ia` | `src/app/sparty-ia/page.tsx` | Sparty AI chat with avatar and mood display |

### Components (`src/components/`)

**dashboard/** — `BalanceCard`, `GoalProgress`, `PortfolioChart`, `QuickStats`, `SpartyGreeting`, `SpendingChart`

**gastos/** — `AddTransaction` (modal form), `BudgetCards`, `RecurringAlert`, `SpendingBreakdown`, `TransactionList`

**carteira/** — `AddAsset` (modal form), `AllocationChart`, `AssetCard`, `AssetList`, `PerformanceChart`, `PortfolioSummary`

**metas/** — `Achievements`, `AddGoal` (modal form), `GoalCard`, `GoalSimulation` (what-if calculator), `RankBadge`

**sparty/** — `ChatBubble`, `SpartyAvatar` (dynamic emoji by mood), `SpartyChat`, `SpartyMood`

**layout/** — `MobileNav`, `Sidebar`, `TopBar`

**ui/** — `AnimatedNumber`, `Badge`, `Button`, `Card`, `ConfettiEffect`, `EmptyState`, `Modal`, `ProgressBar`, `Skeleton`

### Sparty chat (`/sparty-ia`)

`SpartyChat` in `src/components/sparty/SpartyChat.tsx` simulates AI responses locally via `generateResponse()` — reads live `transactions` and `assets` from `AppContext` to give contextual answers. No external API call. Includes 4 preset quick-suggestion chips. Fake 1.2s delay simulates AI thinking.

### Gamification system

Located primarily in `/perfil` and `/metas`:
- **UserProfile** — name, rank (e.g. "Soldado", "Guerreiro"), XP, xpToNext, streak (days), memberSince, avatar
- **Achievement** — id, name, description, icon, unlocked, unlockedAt
- `RankBadge` renders the current rank with visual indicator
- `Achievements` renders the achievement badges grid
- `ConfettiEffect` triggers on goal completion
- Settings toggles in `/perfil` (notifications, theme) are UI-only, not wired to state
