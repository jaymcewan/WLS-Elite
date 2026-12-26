# WLS Elite — standalone league website

A normal public website for the WLS Elite online darts league. Players can view
tables, fixtures, results and players with **no account**. Jay and the co-owner
log in as admins to add divisions/players/fixtures and enter results — the table
updates straight away for everyone who refreshes.

- **Hosting:** Cloudflare Pages (free, no domain needed to start)
- **Database + admin login:** Supabase (free)
- **Code:** Vite + vanilla JS + `@supabase/supabase-js`

League basics baked in: all averages welcome, average-based divisions, no set
times/dates, 4 weeks to play all league games, camera needed.

---

## Setup checklist (do these in order)

### 1. Supabase — create the tables
1. Open your Supabase project: `https://mpujfablcywvebchsudd.supabase.co`
2. Left menu → **SQL Editor** → **New query**.
3. Open `supabase/schema.sql` from this folder, copy **all** of it, paste it in, press **Run**.
4. You should see “Success”. This creates divisions / players / fixtures /
   settings / admins tables and locks writing to admins only. Everyone else can
   only read.

### 2. Supabase — create admin users
1. Left menu → **Authentication** → **Users** → **Add user** → **Create new user**.
2. Create one for Jay (email + password) and one for the co-owner.
   Tick “Auto Confirm User” if shown. **Do not share these passwords.**
3. Then **Authentication → Providers → Email**: turn **off** “Allow new users to sign up”
   so strangers cannot make accounts.

### 3. Supabase — make those users admins
Being logged in is not enough — admins must be listed in the `admins` table.
In **SQL Editor → New query**, run this once per admin, changing the email:

```sql
insert into public.admins (user_id, email)
select id, email from auth.users where email = 'jay@example.com'
on conflict (user_id) do nothing;
```

### 4. GitHub — put this code online
1. On github.com → **New repository** → name it `wls-elite` → **Create repository**
   (public or private both work with Cloudflare).
2. Upload everything in this `wls-elite-standalone` folder to that repo
   (**Add file → Upload files**, drag the files/folders in, **Commit changes**).
   Do **not** upload a real `.env` file — `.env.example` is fine.
   (There is no `node_modules` or `dist` folder to upload — Cloudflare builds those.)

### 5. Cloudflare Pages — publish the site
1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** →
   **Connect to Git** → pick the `wls-elite` repo.
2. Build settings:
   - Framework preset: **Vite** (or None)
   - Build command: `npm run build`
   - Build output directory: `dist`
3. Before deploying (or straight after, then redeploy), add environment variables:
   **Settings → Environment variables** (Production **and** Preview):
   - `VITE_SUPABASE_URL` = `https://mpujfablcywvebchsudd.supabase.co`
   - `VITE_SUPABASE_ANON_KEY` = your **publishable** key (starts `sb_publishable_…`,
     from Supabase → Settings → API Keys). This key is safe in a browser because
     the database rules above control access.
   - **Never** use the `service_role` / secret key anywhere in this site.
4. **Save and Deploy.** You get a public link like `https://wls-elite.pages.dev` —
   that is the link to share with players. A proper domain can be added later in
   Cloudflare Pages → Custom domains, no rebuild needed.

> Changed an environment variable? Redeploy: Pages project → **Deployments** →
> latest → **Retry deployment** (Vite bakes these values in at build time).

### 6. First use (Admin tab on the site)
1. Open the site → **Admin** → log in with the Supabase admin email/password.
2. Add divisions (with average ranges, e.g. 55+, 45–54, under 45).
3. Bulk-import players: paste one per line as `Name, 45.2`, pick their division.
4. **Generate fixtures** per division (once, or home & away). No set dates.
5. When a game is played: Admin → tap **Result / Edit** on the fixture → enter legs
   → Played = Yes → Save. Tables update immediately for everyone.

---

## Running it locally (optional, for testing)
```bash
cp .env.example .env   # then paste the real publishable key into .env
npm install
npm run dev
```

## Backups — important on the free plan
Free Supabase has no automatic backups and may pause after about a week of no
activity in the off-season (restore it from the Supabase dashboard before the
next season). Use **Admin → Export CSV** regularly and keep the files safe.

## Security notes
- Public visitors: read-only (enforced in the database, not just hidden buttons).
- Only emails listed in `public.admins` can add/edit/delete anything.
- The publishable/anon key is public by design; the `service_role` secret key
  must never be shared, committed to GitHub, or put in Cloudflare variables.
