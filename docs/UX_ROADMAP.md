# BAYA — UX and Product Roadmap

This roadmap is based on the current repository prototype and its documented limitations. It is intentionally incremental: existing member data and localStorage keys must remain intact.

## Shipped in the UX branch

- Premium midnight visual layer with restrained teal, violet, and warm-gold accents.
- Responsive sizing for mobile controls and readable form fields.
- Visible keyboard focus and reduced-motion support.
- Global in-app command palette that finds visible sections and actions.
- `Ctrl+K` / `/` shortcuts for quick navigation.
- Persian quick-start guide available from every screen.
- No changes to the existing quest/task data model or XP calculations.

## Product principles

1. A member should understand the next useful action immediately.
2. Common actions should take one or two steps, not a tour through multiple screens.
3. Never silently discard a form, completion, or backup operation.
4. Keep Main Quest, Daily Tasks, and Side Quests distinct and explain their relationship.
5. Do not invent progress, XP, streaks, or activity data.
6. Keep existing browser data compatible during every migration.
7. Do not present the creator PIN as secure authentication.
8. Do not enable multi-member/cloud features until Auth and RLS are verified.

## Proposed implementation backlog

### Workflow simplification
- [ ] A single "Today's plan" view combining the existing task list and relevant quest context.
- [ ] One-step task completion with clear undo and duplicate-award protection.
- [ ] Quick-add task flow with sensible defaults and optional details.
- [ ] Inline editing for task title, date, and activity type.
- [ ] Clear filters: today, upcoming, completed, and all.
- [ ] A compact weekly planner with drag-free rescheduling.
- [ ] Contextual empty states that explain the next action instead of showing blank panels.

### Motivation and feedback
- [ ] A weekly review that summarizes only real recorded activity.
- [ ] A calendar heatmap based on actual completed tasks and activity logs.
- [ ] Milestones tied to the Main Quest, not arbitrary engagement.
- [ ] A gentle consistency indicator that never shames missed days.
- [ ] Optional focus sessions linked to a chosen task.
- [ ] A personal reflection journal with export and deletion controls.

### Visual and accessibility
- [ ] User-selectable compact / comfortable density.
- [ ] Light theme with contrast-tested semantic colors.
- [ ] Consistent iconography and empty/loading/error states across all sections.
- [ ] Charts with text summaries and accessible labels.
- [ ] Better mobile navigation with a clear active-section indicator.

### Reliability and data safety
- [ ] Automatic local backup reminders and export validation.
- [ ] Import preview, duplicate detection, and a rollback point before restore.
- [ ] Storage quota and persistence diagnostics with clear recovery guidance.
- [ ] Automated tests for XP idempotency, task completion, import/export, and date handling.
- [ ] Supabase Auth, Postgres, and RLS only after the actual BAYA project is identified and schema/permissions are reviewed.

## Safe implementation order

1. Stabilize the visual layer and command palette.
2. Refactor the app into small, testable UI modules without changing data contracts.
3. Simplify the task and quest flows and add undo/validation.
4. Add review, calendar, and focus features using real local data.
5. Add data backup/restore safeguards.
6. Integrate Supabase only after confirming the correct project and applying reviewed RLS policies.

## Important backend finding

The repository documentation says BAYA currently uses browser-local `localStorage`, has no configured Supabase project, and uses a client-side creator PIN that is not a security boundary. The connected Supabase accounts currently expose projects named `farhangnama`, `riwayat-mandegar`, `kaveh-avenger`, `rahe-talabegi-app`, and `naqsh-negar`; none is clearly BAYA. No database was changed as part of this UX work.
