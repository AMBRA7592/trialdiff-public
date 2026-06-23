# TrialDiff Frontend

Astro frontend for the public TrialDiff evidence-record demo at
<https://trialdiff.vercel.app>.

The frontend reads from PostgreSQL/Neon through `DATABASE_URL` and renders
Evidence Records with explicit claim boundaries, uncalibrated triage labels, and
event-class metadata where present.

## Commands

```bash
npm install
npm run check
npm run build
npm run dev
```

Do not commit `.env`, `.vercel`, build output, or local database credentials.
