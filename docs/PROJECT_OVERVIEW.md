# BAYA Feature Inventory

## Product concept

BAYA is a personal-development system organized around a member's long-term objective and the repeatable activities that support it.

## Current prototype sections

1. **Main dashboard** — level, XP balance, completed tasks, active side quests, main-quest progress, today's tasks, and activity overview.
2. **Main Quest** — final objective, description, execution path, target date, and progress percentage.
3. **Daily Tasks** — task title, completion criteria, activity type, date, and relation to the Main Quest.
4. **Side Quests** — independent goals with a success criterion, activity plan, category, and completion state.
5. **Fitness** — activity and duration logs.
6. **Study** — topic and duration logs.
7. **Sleep** — sleep and wake-time records with a target.
8. **Statistics** — completion rate, XP history chart, and activity totals.
9. **Member Profile** — display name, member identifier, and personal vision.
10. **Creator Panel** — prototype controls for central task XP, side-quest XP, and level thresholds.
11. **Settings and backup** — JSON export and import.

## Product rules captured so far

- Every member has an independent personal path.
- Main Quest, tasks, and Side Quests are distinct concepts.
- Side Quests are intended to be closed when their goal is achieved, not casually deleted.
- Activity forms may evolve as the member's execution plan changes.
- Central XP and reward rules are intended to be controlled by the creator.
- These permissions must be enforced by a trusted backend before a multi-member production release.

## Prototype defaults (not final product decisions)

- Task completion: 10 XP.
- Side Quest completion: 50 XP.
- Level threshold: 100 XP.

These values are editable prototype defaults and must be confirmed before production.

## Current technical state

- Static HTML, CSS, and JavaScript.
- Persian (Farsi) interface with RTL layout.
- Browser-local persistence through localStorage.
- No real multi-user authentication.
- No cloud synchronization.
- No connected Supabase backend.
- The creator PIN is a client-side prototype gate, not security.
- The repository entry point decodes the bundled compressed original HTML at runtime; this avoids altering the supplied prototype source while keeping the GitHub Pages entry point self-contained.
