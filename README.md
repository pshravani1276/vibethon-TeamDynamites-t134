# NeuralCanvas — Interactive AI & Machine Learning Learning Platform

NeuralCanvas is a Next.js learning-platform project designed to make AI and machine-learning concepts more approachable through structured lessons, interactive simulations, coding practice, quizzes, games, and learner progress features.

The application lives in the `neuralcanvas/` directory. The root-level `Vibethon_PRD.md` is the hackathon product requirements document and describes the intended 4-hour prototype scope; it should be read as a plan, not as proof that every planned feature is complete.

## Product areas

The current application code includes routes and components for:

- **Learning paths:** beginner, intermediate, advanced, and module-based learning pages.
- **Authentication:** login, registration, password recovery, and reset routes backed by Supabase client integration.
- **Dashboard and progress:** learner dashboard, progress views, leaderboard, and badge routes.
- **Quizzes:** quiz and module-specific quiz routes.
- **Games:** classification, decision-tree, neural-network, and pattern-recognition game areas.
- **Simulations:** image classification, price prediction, sentiment analysis, and spam detection routes.
- **Coding playground:** an in-browser Python execution helper built around Pyodide.
- **Visual experience:** animated backgrounds, scroll-driven sections, canvas-based hero visuals, and Framer Motion transitions.

Availability and completion of each workflow may depend on Supabase configuration and database setup. Review the implementation and test each flow before describing it as production-ready.

## Technology stack

| Area | Technologies |
|---|---|
| Framework | Next.js 16 App Router |
| Language | TypeScript |
| UI | React 19, Tailwind CSS 4 |
| Animation and icons | Framer Motion, Lucide React |
| Authentication and data | Supabase, `@supabase/ssr`, `@supabase/supabase-js` |
| Browser Python runtime | Pyodide integration |

## Getting started

### Requirements

- Node.js compatible with the installed Next.js version
- npm
- A Supabase project for authentication and persisted learner data

### 1. Clone the repository

```bash
git clone https://github.com/pshravani1276/vibethon-TeamDynamites-t134.git
cd vibethon-TeamDynamites-t134/neuralcanvas
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure Supabase

Create `.env.local` inside `neuralcanvas/`:

```env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY
```

Use the URL and publishable/anon key from your own Supabase project. These values are intended for browser-side Supabase client configuration; never put a Supabase service-role key or other privileged secret in a `NEXT_PUBLIC_*` variable or commit it to Git.

The application includes `supabase_fix.sql`, a small schema adjustment for the `profiles` table. It is not a complete database setup script. Configure all tables, constraints, indexes, and Row Level Security (RLS) policies required by the application in the Supabase SQL Editor. Ensure users can access only their own progress and account data.

### 4. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### 5. Build and run for production

```bash
npm run build
npm start
```

## Useful commands

| Command | Description |
|---|---|
| `npm run dev` | Start local Next.js development server |
| `npm run build` | Create a production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Project structure

```text
.
├── Vibethon_PRD.md
└── neuralcanvas/
    ├── src/
    │   ├── app/              # App Router pages and feature routes
    │   ├── components/       # Shared UI, auth and visual components
    │   └── lib/              # Supabase, auth, data and Pyodide helpers
    ├── public/               # Static assets
    ├── supabase_fix.sql      # Limited profiles-table schema adjustment
    ├── package.json
    └── README.md
```

## Database and authentication notes

The data helpers reference tables including `profiles`, `user_progress`, `quiz_scores`, `game_results`, `badges`, and `user_badges`. Confirm the exact schema expected by the current application code before applying database migrations.

Before deploying:

- Enable and test RLS on every user-owned table.
- Verify policies for SELECT, INSERT, UPDATE, and DELETE operations.
- Configure allowed authentication redirect URLs in Supabase.
- Keep privileged credentials server-side only.
- Test sign-up, sign-in, sign-out, password reset, and session refresh flows.
- Avoid relying on the client-side route guard as the only authorization control.

## Product requirements document

See [Vibethon_PRD.md](./Vibethon_PRD.md) for the hackathon vision, target features, design direction, rapid-prototype timeline, and definition of done.

## Current project status

This repository contains an implemented Next.js application with multiple feature routes and supporting utilities. The PRD includes proposed capabilities and target outcomes; some items may be partial, simulated, or dependent on external Supabase setup. Run the application, verify each feature, and update this README as implementation changes.

---

**Project:** NeuralCanvas  
**Challenge repository:** TeamDynamites · Vibethon  
**Focus:** Interactive AI/ML education
