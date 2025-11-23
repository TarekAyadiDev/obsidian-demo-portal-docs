# Spec – Vercel Deployment

- `main` → Production (uses thum.io screenshot as portal background)
- `vercel` (or preview branch) → Preview / staging

## Background screenshot (thum.io)

- The portal background MUST reuse the implementation from `main`:
  - Background logic lives in: `app/layout.tsx` (and any helper in `lib/` if present)
  - Env vars:
    - `NEXT_PUBLIC_THUM_BASE_URL`
    - `NEXT_PUBLIC_PORTAL_URL`
- Any new branch that deploys to Vercel should keep this behavior unless explicitly changed.
