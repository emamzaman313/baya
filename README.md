# BAYA — Personal Development System

BAYA is a Persian-first, RTL personal-development dashboard that organizes growth into a **Main Quest**, daily **Tasks**, and **Side Quests**, with XP, levels, activity logs, and progress statistics.

## Current application

The `ux/simplify-interface` branch also contains an opt-in BAYA Next workspace:
- `baya-next.js` — a separately namespaced RTL workspace with dedicated page views and local workflows.
- New workspace records use the `baya.next.v1` localStorage namespace; the legacy prototype remains available.
- The new workspace is a local-first implementation foundation. It is not yet a cloud-synced or production-authenticated system.

The current deliverable is a self-contained HTML prototype:

- `index.html` — GitHub Pages entry point; it decodes the bundled compressed original HTML at runtime
- Persian interface with right-to-left layout
- Dashboard, Main Quest, Tasks, Side Quests, Fitness, Study, Sleep, Statistics, Member Profile, Creator Panel, and Settings
- Local browser persistence using `localStorage`
- JSON backup/export
- Responsive layout for desktop and mobile

## Run locally

Open `index.html` in a modern browser. The app currently runs as a static client-side prototype; no build step is required.

## Important current limitations

- Data is stored in the current browser using `localStorage`. It is not yet shared between devices or members.
- The creator-panel PIN in this prototype is a client-side convenience gate, **not real authentication or a security boundary**.
- XP rules and sample defaults are prototype settings. A production deployment must enforce scoring and permissions on the server.
- Do not store passwords, API secrets, Supabase service-role keys, or other credentials in this repository or in browser code.

## Planned Supabase integration

See [docs/SUPABASE_SETUP.md](docs/SUPABASE_SETUP.md) for a safe backend integration plan covering:

- Supabase Auth for member identity
- Postgres tables for profiles, quests, tasks, side quests, activity logs, and XP ledger
- Row Level Security (RLS) policies
- Server-side enforcement of creator-only XP/rule changes
- Environment variable handling and deployment preparation

The Supabase integration is **not configured or connected yet**. No project URL or keys are included.

## Suggested next milestones

1. Confirm the final product rules: XP values, level thresholds, member roles, and creator permissions.
2. Implement Supabase schema and RLS policies.
3. Replace local-only persistence with authenticated database access.
4. Add automated tests for authorization, scoring, and data integrity.
5. Deploy the static frontend and configure environment variables securely.

## Repository structure

```text
.
├── index.html
├── README.md
├── .gitignore
└── docs/
    └── SUPABASE_SETUP.md
```

## Language

The user interface is currently Persian (Farsi) and RTL. Documentation is written in English for maintainability.


## انتشار سایت با GitHub Pages

نسخهٔ ایستا برای میزبانی مستقیم GitHub Pages در شاخهٔ `gh-pages` آماده شده است.

- نشانی نهایی: https://emamzaman313.github.io/baya/
- فایل ورودی: `index.html`
- فایل برنامهٔ جدید: `baya-next.js`
- پردازش Jekyll با `.nojekyll` غیرفعال شده است.
- برنامه بدون سرور و بک‌اند اجرا می‌شود و داده‌های محیط جدید را در مرورگر ذخیره می‌کند.

### فعال‌سازی اولیهٔ میزبانی

در مخزن GitHub به مسیر Settings → Pages برو و در بخش Build and deployment:
1. گزینهٔ Source را روی **Deploy from a branch** قرار بده.
2. Branch را روی **gh-pages** و پوشه را روی **/(root)** بگذار.
3. Save را بزن و پس از پایان انتشار، نشانی بالا را باز کن.

هر commit جدید روی شاخهٔ `gh-pages` به‌صورت خودکار توسط GitHub Pages منتشر می‌شود. این تنظیم اولیه از طریق ابزار متصل GitHub در این نشست قابل تغییر نبود؛ بنابراین تا انجام آن، نشانی بالا هنوز تضمین‌شده و فعال‌شده نیست.
