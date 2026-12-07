# ChronoGlass ⏳

[🇧🇷 Leia em português](README.pt-BR.md)

> A dashboard for distributed teams: see everyone's local time, find the working-hours overlap and share daily stand-ups asynchronously.

**Live demo:** [chronoglass.vercel.app](https://chronoglass.vercel.app)

**Status:** MVP. The core flows work end to end (auth, team view, overlap bar, stand-up feed).

## The problem

Remote teams spread across time zones waste time asking "is it a good moment to call?" and holding stand-ups that half the team joins at 7 a.m. ChronoGlass shows at a glance when people are actually working and moves the daily update to an async feed.

## Features

- **Team member cards:** each person's local time and role, live.
- **Time overlap bar:** maps everyone's 09:00–18:00 working window onto a single 24-hour UTC timeline, so the best slot for a synchronous meeting is obvious.
- **Async stand-up feed:** team members post *yesterday / today / blockers* without needing a live call.
- **Auth:** GitHub sign-in through Supabase Auth (OAuth).

## Tech stack

| Layer | Choice |
| --- | --- |
| Framework | [Next.js 16](https://nextjs.org/) (App Router) + React 19 |
| Language | TypeScript |
| Backend / BaaS | [Supabase](https://supabase.com/) (Postgres + Auth) |
| Styling | Tailwind CSS 4, Framer Motion |
| Dates | `Intl.DateTimeFormat` (time zone math) + date-fns |

## How the overlap works

Each member has an IANA time zone (for example `America/Sao_Paulo`). For every member, ChronoGlass converts their local 09:00–18:00 window to UTC with `Intl.DateTimeFormat` and draws it as a segment on a 24-hour bar. Where the segments stack up is where the team overlaps. Using the browser's own time zone database means daylight-saving changes are handled without extra libraries.

## Project structure

```text
src/
├── app/            # Next.js routes (dashboard and /login)
├── components/     # TeamMemberCard, TimeOverlapBar, StandupFeed, ...
└── lib/supabase.ts # Supabase client
```

## Getting started

```bash
git clone https://github.com/dizodias/chronoglass.git
cd chronoglass
npm install
```

Create a `.env.local` file with your Supabase project keys (enable the GitHub provider under Supabase → Authentication):

```bash
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

The app uses two tables: `profiles` (`name`, `role`, `timezone`, `avatar_url`) and `standups` (`user_id`, `yesterday`, `today`, `blockers`, `created_at`).

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Roadmap

- Team invitations and workspaces
- Meeting slot suggestions based on the overlap
- Notifications when a teammate posts a stand-up

## License

MIT © 2026 [Lucas Geisler Dias](https://dizodias.com)
