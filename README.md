# Noor Reflection website

Static one-page site (`index.html` + `assets/`). No build step.

## Android waitlist table (run once in Supabase → SQL Editor)

```sql
create table if not exists public.android_waitlist (
  email text primary key,
  created_at timestamptz not null default now()
);
alter table public.android_waitlist enable row level security;
-- Visitors may add their email, but nobody can read the list with the public key.
create policy "anyone can join" on public.android_waitlist
  for insert to anon with check (email ~* '^[^@\s]+@[^@\s]+\.[^@\s]+$');
```

Read the list in Supabase → Table Editor → android_waitlist.

## Hero animation
The hero phone is the promo video's animation, embedded live from `promo/promo.html?hero=wide|narrow`.
After editing `~/AxionAI/noor-promo/promo.html`, copy it over:

    cp ~/AxionAI/noor-promo/promo.html ~/AxionAI/noor-website/promo/

When the Android app is live, set `PLAY_STORE_URL` in `index.html` and the badge switches to "Get it on Google Play".
