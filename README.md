# Notes App — Next.js and Supabase

<p align="center">
  <img src="docs/banner.png" alt="Notes App — Next.js 16, Supabase Auth and PostgreSQL Row Level Security" width="100%">
</p>

<h3 align="center">A small full-stack notes app where the database — not the UI — decides who can read a note.</h3>

<p align="center">
  <strong>Hosted demo inactive · see the screenshots and local setup below</strong>
  ·
  <a href="#getting-started">Getting started</a>
  ·
  <a href="#how-rls-is-enforced">How RLS works</a>
</p>

<p align="center">
  <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Auth%20%2B%20Postgres-3ECF8E?logo=supabase&logoColor=white">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="Hosted demo inactive" src="https://img.shields.io/badge/demo-inactive-64748b">
</p>

---

## Screenshots

| Sign in | Sign up |
| --- | --- |
| ![Sign in](docs/screenshots/login-card.png) | ![Sign up](docs/screenshots/signup-card.png) |

<p align="center">
  <img src="docs/screenshots/login-mobile-card.png" alt="Mobile layout" width="320">
</p>

---

## What it is

A deliberately small CRUD app that demonstrates a production-shaped Supabase setup:

- **Password auth** with `@supabase/ssr` — sessions live in cookies, refreshed by middleware on every request.
- **Server Actions** for every mutation — no client-side database calls, no API routes.
- **Row Level Security** as the only authorization layer — a signed-in user physically cannot read or write another user's rows, even with a forged request.
- **Route protection** through `proxy.ts`, which redirects unauthenticated visitors to `/login` before a page renders.

The notes table is intentionally boring: `id`, `user_id`, `content`, `created_at`. The interesting part is that `user_id` defaults to `auth.uid()` and every policy compares against `auth.uid()`.

## Tech stack

| Layer | Choice |
| --- | --- |
| Framework | Next.js 16 (App Router, Server Components, Server Actions) |
| Language | TypeScript 5 |
| Auth + database | Supabase (Postgres + Supabase Auth) |
| Session sync | `@supabase/ssr` + Next.js proxy middleware |
| Styling | Tailwind CSS 4 |
| Hosting | Vercel |

## Architecture

```mermaid
flowchart LR
  B[Browser] -->|email + password| A[Supabase Auth]
  A -->|session cookie| B
  B -->|form submit| SA[Next.js Server Actions]
  SA -->|"@supabase/ssr server client<br/>(cookie attached)"| DB[(Postgres)]
  DB -->|"RLS: auth.uid() = user_id"| SA
  SA -->|revalidated page| B
```

Every read and write goes through a Server Action that builds a server-side Supabase client from the request cookies. Postgres validates the JWT and applies the policies, so the rules hold no matter what the client sends.

## How RLS is enforced

1. `notes.user_id` defaults to `auth.uid()`, so inserts cannot claim another user's id.
2. Every policy checks `auth.uid() = user_id` — `using` for reads/updates/deletes, `with check` for inserts and updates.
3. The client never talks to Postgres directly; `@supabase/ssr` attaches the cookie session and Postgres evaluates the policies per query.

```sql
alter table notes enable row level security;

create policy "Users can view own notes"
on notes for select
using (auth.uid() = user_id);
```

The full schema lives in [`supabase/schema.sql`](supabase/schema.sql).

## Features

- Email + password sign in and sign up
- Create, read, inline-edit and delete notes
- Notes scoped to the signed-in user by RLS, not by application code
- Server-side session refresh and route protection
- Shows the authenticated user's email on the dashboard
- Responsive layout (see the mobile screenshot above)

## Getting started

**Requirements:** Node 20+, pnpm, a Supabase project.

1. **Create a Supabase project** at [supabase.com](https://supabase.com).

2. **Apply the schema** — open the Supabase SQL editor and run [`supabase/schema.sql`](supabase/schema.sql). It creates the `notes` table, enables RLS and adds the four policies.

3. **Configure environment variables**

   ```bash
   cp .env.local.example .env.local
   ```

   ```env
   NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
   NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your-publishable-key
   ```

   Both values are in your Supabase dashboard under **Project Settings → API**.

4. **Install and run**

   ```bash
   pnpm install
   pnpm dev
   ```

   Open <http://localhost:3000>. Unauthenticated requests are redirected to `/login`; signing in lands on `/notes`.

### Scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | Start the dev server on port 3000 |
| `pnpm build` | Production build |
| `pnpm start` | Serve the production build |
| `pnpm lint` | ESLint |

## Project structure

```text
notes-app/
├── app/
│   ├── login/
│   │   ├── components/Auth.tsx        # Sign in / sign up form
│   │   └── page.tsx
│   └── notes/
│       ├── components/NotesClient.tsx # Notes UI + inline editing
│       └── page.tsx                   # Server Component: session + notes
├── proxy.ts                           # Session refresh + route protection
├── server/
│   ├── server.ts                      # createServerClient factory
│   └── actions/
│       ├── auth.ts                    # signIn / signUp / signOut
│       └── notes.ts                   # addNote / updateNote / deleteNote
├── supabase/
│   └── schema.sql                     # Table, RLS policies
└── docs/                              # README assets
```

## Deploying

Deploy on Vercel and set the same two environment variables in the project settings. No extra configuration is needed — the Supabase client reads them at runtime.

## Security notes

- The publishable/anon key is safe to expose; it grants nothing without a session, and RLS still applies.
- Never put the `service_role` key in this app — it bypasses RLS by design.
- Authorization lives in SQL policies. If you add a table, add policies in the same migration.

## License

No license is declared yet. Open an issue if you would like one added.
