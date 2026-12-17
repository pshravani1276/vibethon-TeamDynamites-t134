# NeuralCanvas

The NeuralCanvas application is a Next.js 16 App Router project for interactive AI and machine-learning education. It combines structured learning routes, Supabase-backed authentication/data helpers, interactive quizzes and games, simulations, a Python playground, and animated visual components.

For the complete product overview, architecture, database notes, environment setup, and responsible deployment checklist, see the [repository README](../../README.md).

## Requirements

- Node.js compatible with Next.js 16
- npm
- Supabase project credentials for authentication and persisted data

## Local development

From this directory:

```bash
npm install
```

Create a `.env.local` file:

```env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY
```

Then run:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm start` | Start production server |
| `npm run lint` | Run ESLint |

## Main source directories

- `src/app/` — application routes for learning, authentication, dashboard, quizzes, games, simulations and progress.
- `src/components/` — shared navigation, authentication provider, animated visuals and UI components.
- `src/lib/` — Supabase client, authentication/data helpers, and Pyodide integration.

## Supabase setup

The application expects Supabase configuration in `.env.local`. The root repository includes `supabase_fix.sql`, which adds selected profile columns; it is not a full database migration. Set up the remaining tables and Row Level Security policies required by the data helpers. Never expose a service-role key in browser code or a `NEXT_PUBLIC_*` variable.

## Important implementation note

The root-level `Vibethon_PRD.md` describes intended hackathon requirements. It is a planning document; confirm feature behavior in the application and test all external-service integrations before presenting every planned item as complete or production-ready.
