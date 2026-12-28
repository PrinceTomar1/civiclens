# CivicLens

A web app for reporting local civic problems, like potholes, broken streetlights or missed garbage pickups, and following them until they're fixed. Citizens file complaints, municipal staff work through them from a console, and anyone can see what has been reported and where it stands.

**Live:** [civiclens-ten.vercel.app](https://civiclens-ten.vercel.app)

| Home | Browsing complaints |
|---|---|
| ![CivicLens home page](https://github.com/user-attachments/assets/b7020f58-c1b5-4fac-8f06-6d485c9eceff) | ![Complaint list with search, status and category filters](https://github.com/user-attachments/assets/a77a31d1-36d9-419f-b2b6-8a9f84e4f5aa) |

## How it works

Every account has one of three roles:

- **Citizens** sign up with email and password and file complaints with a title, description, category, priority, municipality, ward and street address. Each complaint gets its own page with a comment thread.
- **Authorities** get a console listing every unresolved complaint, where they move each one through `NEW → ACKNOWLEDGED → IN_PROGRESS → RESOLVED`, or mark it `REJECTED`.
- **Admins** manage the list of complaint categories. Ten come seeded, from potholes and street lighting to noise pollution.

Complaints are public. Anyone can browse them, search by title or description, and filter by status or category.

## Under the hood

The frontend is a React + TypeScript single-page app (Vite, Tailwind CSS, shadcn/ui, TanStack Query) deployed on Vercel. There is no separate API server: the app talks directly to Supabase for authentication and Postgres.

Because the browser queries the database directly, permissions are written as Postgres row-level security policies in [`supabase/migrations/`](supabase/migrations). Complaints, comments and categories are readable by everyone. Users create complaints and comments as themselves and can edit their own. Authorities and admins can update any complaint, and only admins can change categories. A database trigger creates a profile with the `user` role whenever someone signs up, and another keeps each complaint's `updated_at` current.

Supabase pauses free-tier projects that sit idle, so [`supabase/functions/keepalive`](supabase/functions/keepalive/index.ts) is a small edge function that runs one cheap query. Calling it on a schedule keeps the project awake.

```
src/pages/               one component per route: home, auth, complaint list, detail, new complaint, console, admin
src/integrations/        Supabase client and generated database types
supabase/migrations/     schema, row-level security policies, triggers and seed categories
supabase/functions/      keep-alive edge function
```

## Running it locally

You'll need Node.js and a Supabase project of your own.

1. Apply the SQL files in `supabase/migrations/` in order, either by pasting them into the Supabase SQL editor or with the Supabase CLI (`supabase link`, then `supabase db push`).
2. Create a `.env` file in the project root with your project's values:

   ```
   VITE_SUPABASE_PROJECT_ID=your-project-id
   VITE_SUPABASE_URL=https://your-project-id.supabase.co
   VITE_SUPABASE_PUBLISHABLE_KEY=your-anon-key
   ```

3. Install and start:

   ```bash
   npm install
   npm run dev
   ```

The app runs at http://localhost:5173. New accounts get the `user` role. To try the authority console or the admin panel, change your role in the `profiles` table from the Supabase dashboard.

## Not done yet

- The `complaints` table has a `photos` column, but photo uploads aren't wired up in the UI.
- Locations are entered as a street address. There is no map picker or geolocation yet.
- Status changes appear the next time a page loads. They aren't pushed live with Supabase Realtime.
