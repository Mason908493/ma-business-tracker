# M.A. Business Tracker — how any assistant should read and write it

This is Mason's live task/money tracker. The page in this repo is the app;
the data lives in Supabase, NOT in this repo.

## Where the data is

- Project URL: `https://vqzwigrzjrlvykpueeiy.supabase.co`
- Public key (safe to embed): `sb_publishable_LaPC23xqxLlXEAt84U9yaA_HVkUuckQ`
- Tables (all in schema `public`): `tasks`, `plan`, `bills`, `debts`, `budget`,
  `goals`, `scores`, `jobs`, `punch`, `settings`
- Every table is `(id text primary key, doc jsonb, updated_at timestamptz)`.
  The real record is the whole `doc` object; `id` is duplicated inside it.

## Read

```bash
curl -s "https://vqzwigrzjrlvykpueeiy.supabase.co/rest/v1/tasks?select=id,doc" \
  -H "apikey: sb_publishable_LaPC23xqxLlXEAt84U9yaA_HVkUuckQ"
```

## Write (upsert one record)

```bash
curl -s -X POST "https://vqzwigrzjrlvykpueeiy.supabase.co/rest/v1/tasks?on_conflict=id" \
  -H "apikey: sb_publishable_LaPC23xqxLlXEAt84U9yaA_HVkUuckQ" \
  -H "Content-Type: application/json" \
  -H "Prefer: resolution=merge-duplicates,return=minimal" \
  -d '[{"id":"some-id","doc":{"id":"some-id","title":"...","status":"todo"}}]'
```

## Conventions that matter

- **Read the record, change one field, write the whole `doc` back.** The column is
  a single jsonb blob, so a partial write would drop the other fields.
- `tasks.status` is one of `todo`, `doing`, `done`. Set `doneAt` (ISO timestamp)
  when marking done; remove it when un-marking.
- `tasks.category` must match one of the tracker's categories (Systems,
  Walkthrough form, Vendors & pricing, Business setup, Jobs & billing,
  Marketing & sales, AI setup & testing, Finances, Personal, General).
- `settings` holds two rows: `budget` and `finance`.
- There is no login. Do not add one unless Mason asks.

## Do not

- Don't regenerate the whole list from scratch — update records in place, so
  Hermes and Claude stay in sync on the same rows.
