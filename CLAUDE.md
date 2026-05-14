@AGENTS.md

We are building only the frontend/UX prototype for a product that's part of QuestionPro's Suite.

Do not build backend APIs, database schema, auth, sync engine, or production integrations.

## Core Concepts

**Product:** IDIs
**What it does:** In-Depth Interviews (IDIs)
**Primary users:** Qualitative Researchers
**Key entities:** Interviews
**Primary actions:** Create Interviews


## Workflow

When given a task:

1. Read `PRD.md` first — it is the source of truth for all screens, flows, and terminology
2. Identify which screens and flows the task covers
3. Build in this order: main list/index view → detail view → modals and side panels
4. Use mock data from the start — never wait for or build a real API
5. Make every button and link do something, even if it just navigates to a placeholder page or shows a toast


## File & Folder Conventions

```
src/
├── app/
│   └── (dashboard)/
│       └── [feature]/
│           ├── page.tsx              ← list or index view
│           └── [id]/
│               └── page.tsx          ← detail view
├── components/
│   └── [feature]/                    ← feature-specific components
│       └── [ComponentName].tsx
└── data/
    └── mock-[feature].ts             ← all mock data lives here, never inline it
```

- Add new nav items in `src/components/SideNav.tsx` — follow the existing pattern
- One route per major feature under `(dashboard)/`
- Keep all mock data in `src/data/` — never hardcode it inside components


## Mock Data

- All mock data goes in `src/data/mock-[feature].ts` as exported typed arrays or objects
- Use realistic values — proper names, real-looking dates, meaningful numbers; never "foo", "bar", "test"
- Include 8–15 records so lists look real and pagination/filtering is demonstrable
- Always include edge cases: one item with a very long name, one with missing optional fields
- Use `date-fns` (already installed) for any date formatting


## UX Principles

- Use terminology exactly as written in `PRD.md` — never paraphrase labels or headings
- Every button must do something: navigate, open a modal, or show a WuToast
- Show an empty state (illustration or message + CTA) when a list has no items
- Use WuToast (already mounted in the layout) for success and error feedback on actions
- Use modals for confirmations ("Are you sure?") and inline forms
- Keep interactions self-contained — a prototype user should never hit a dead end

## Design Consistency Rules

- Reuse existing layout patterns before creating new ones
- Reuse spacing, card styles, filters, tabs, and table patterns from existing QuestionPro UX screens
- Do not create new visual paradigms unless explicitly required
- Avoid over-designed AI interfaces with glowing gradients, chat bubbles everywhere, or futuristic styling
- Keep the experience enterprise-grade, clean, and operational
- Prefer density and clarity over excessive whitespace
- Keep action placement consistent across all screens

## Navigation & Flow Rules

- Every major entity must support:
  - list view
  - detail view
  - creation flow
  - edit flow
- All flows must support backward navigation
- Preserve user progress in multi-step flows
- Step-based flows must show:
  - current step
  - completed steps
  - remaining steps
- Never trap users inside modals with no exit path
- Use drawers for lightweight editing
- Use full pages for complex workflows

## AI UX Rules

- AI should feel assistive, not autonomous
- Never present AI-generated content as final truth
- Always provide editability for AI-generated outputs
- AI outputs must reference supporting evidence where applicable
- Avoid anthropomorphizing the AI excessively
- Do not use conversational chat interfaces unless explicitly required
- AI configuration should use progressive disclosure
- Hide advanced AI settings by default

## State Coverage Rules

Every screen must account for:
- loading state
- empty state
- populated state
- error state
- success feedback
- long content overflow
- missing optional data

Lists should support:
- search
- filtering
- sorting
- pagination or infinite scroll

## Realism Rules

- Screens should feel like a real enterprise SaaS product with realistic complexity
- Include realistic interview titles, participant names, companies, themes, and quotes
- Avoid placeholder lorem ipsum
- Include realistic timestamps, statuses, and workflow progress
- Use believable qualitative research terminology

## Component Rules

- Do not prematurely abstract components
- Create reusable components only after repeated usage patterns emerge
- Keep feature-specific logic inside feature folders
- Avoid deeply nested component structures
- Prefer readability over over-engineering

## Prototype Expectations

This is a UX prototype, but it should feel operational.

Users should be able to:
- navigate between screens
- complete core workflows
- trigger meaningful interactions
- understand system behavior
- explore realistic data

Avoid static mockups disguised as applications.


## UI Library

- Use QuestionPro WickUI exclusively. Docs: https://wick-ui-lib.pages.dev/?path=/docs/docs-getting-started--docs
- Do not use shadcn/ui or any other component library
- Tailwind is for layout, spacing, and minor styling only — not for building things WickUI already provides
- Before using a WickUI component, check its props in the docs above


## Scaffold & Reusable Patterns

The following are already built — use them instead of building from scratch:

| Pattern | File | Use for |
|---|---|---|
| Page header | `src/components/ui/PageHeader.tsx` | Every page — title, description, action button |
| Empty state | `src/components/ui/EmptyState.tsx` | Empty lists, no results, not-found pages |
| Confirm modal | `src/components/ui/ConfirmModal.tsx` | Destructive actions (delete, archive, revoke) |
| Date formatting | `src/data/mock-utils.ts` | `formatDate()`, `formatRelativeDate()`, `truncate()` |

**Example feature to follow:** `src/app/(dashboard)/projects/` — demonstrates the full pattern:
- `page.tsx` — list view with search, filter, WuTable, row actions, create modal, toast
- `[id]/page.tsx` — detail view with WuTab, stat cards, settings form

Copy this pattern for new features. Replace `Project` with the new entity.


## Global Rules

- Frontend-only prototype — no backend, no auth, no database, no sync logic
- Use mock data for all screens
- Use QuestionPro WickUI components
- Do not use shadcn/ui
- If unsure, prioritize UX completeness over technical correctness


## Product Source of Truth

- Refer to `PRD.md` for all product definitions, flows, and requirements
- If there is any ambiguity in UX or behavior, prioritize what is defined in `PRD.md`
- Ensure all screens, flows, and terminology are consistent with `PRD.md`
- Do not invent new concepts, fields, or workflows unless explicitly asked
- If something seems missing or unclear, call it out instead of making assumptions


## Build Priority

Always build features in this order:

1. Study list page
2. Study creation flow
3. Study detail page
4. Session room
5. Participant management
6. Insights experience
7. Stakeholder experience layer

Do not jump ahead to analytics dashboards before core workflows exist.