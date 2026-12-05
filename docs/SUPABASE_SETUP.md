# Supabase Integration Plan

This document describes the intended backend integration. **No Supabase project is connected yet.**

## 1. Target architecture

- Frontend: the current Persian RTL BAYA HTML application.
- Identity: Supabase Auth.
- Data: Supabase Postgres.
- Authorization: Row Level Security (RLS) on every user-facing table.
- Privileged operations: server-side Edge Functions or trusted backend only.

The browser must never receive a Supabase service-role key. A publishable/anon key may be used in the frontend only after RLS policies are correctly enabled and tested.

## 2. Suggested data model

Use UUID primary keys and created_at / updated_at timestamps.

### profiles
- id uuid primary key references auth.users(id)
- display_name text not null
- role text not null default 'member' — constrain to 'member' or 'creator'
- vision text
- created_at timestamptz not null default now()

### main_quests
- id uuid primary key default gen_random_uuid()
- user_id uuid not null references profiles(id)
- title text not null
- description text
- path text
- target_date date
- progress integer not null default 0 check (progress between 0 and 100)
- timestamps

### tasks
- id uuid primary key default gen_random_uuid()
- user_id uuid not null references profiles(id)
- title text not null
- description text
- activity_type text
- task_date date
- main_quest_id uuid references main_quests(id)
- completed boolean not null default false
- completed_at timestamptz
- timestamps

### side_quests
- id uuid primary key default gen_random_uuid()
- user_id uuid not null references profiles(id)
- title text not null
- goal text
- activity_plan text
- category text
- completed boolean not null default false
- completed_at timestamptz
- timestamps

### Activity logs
Create separate fitness_logs, study_logs, and sleep_logs tables. Each row must include user_id, the activity-specific fields, and created_at.

### xp_ledger
- id uuid primary key default gen_random_uuid()
- user_id uuid not null references profiles(id)
- amount integer not null
- reason text not null
- source_type text
- source_id uuid
- created_at timestamptz not null default now()

Treat the ledger as append-only. Derive a member's XP balance from ledger entries or maintain a server-controlled aggregate.

### app_rules
A singleton or versioned rules table for task XP, side-quest XP, and XP per level. Only the creator may change it.

## 3. Security and RLS requirements

Enable RLS on every table before connecting the frontend.

Minimum policy intent:

- A signed-in member can read and update only their own profile, quests, tasks, side quests, and activity logs.
- Members cannot assign themselves the creator role.
- Members cannot directly insert, update, or delete XP ledger entries.
- Members cannot change central XP rules.
- Only a verified creator identity can administer member records or rules.
- Creator authority must be established through trusted server-side claims or protected database logic, not a role value freely writable by the client.

Do not rely on the current HTML creator PIN as authentication. It is client-side and can be bypassed.

## 4. Trusted XP workflow

1. The authenticated member submits a completion request.
2. A trusted Edge Function validates ownership and completion criteria.
3. The function reads the active central rules.
4. It records the completion and appends the corresponding XP ledger entry in a database transaction.
5. The client refreshes the member's XP and level from trusted data.

Add idempotency protection so repeated requests cannot award XP twice for the same completion.

## 5. Environment variables

For a frontend-only Supabase client, the usual public configuration values are:

- SUPABASE_URL
- SUPABASE_ANON_KEY (or the current publishable key format)

For server-side functions, store privileged secrets in the Supabase project's secret manager. Never commit secrets to Git, HTML, JavaScript, or public deployment settings.

Use a local .env.local file for development and keep it ignored by Git. Commit only a sanitized .env.example containing placeholder values.

## 6. Implementation sequence

1. Create a Supabase project and configure Auth providers.
2. Apply reviewed SQL migrations for the schema, constraints, indexes, and RLS.
3. Create and verify creator provisioning securely.
4. Implement server-side XP awarding and central rule management.
5. Integrate sign-in and replace localStorage persistence with database reads/writes.
6. Test cross-user isolation, creator permissions, duplicate completion requests, and backup/restore.
7. Only then deploy to a public environment.

## 7. Acceptance tests

- Member A cannot read or modify Member B's data.
- A member cannot grant themselves creator permissions.
- A member cannot edit XP rules or write XP ledger entries directly.
- A task completion cannot award XP more than once.
- Creator-only operations fail for ordinary members.
- No service-role key appears in the browser bundle, repository, or network responses.
- Data remains available after sign-out/sign-in and across devices.
