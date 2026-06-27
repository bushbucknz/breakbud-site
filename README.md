# Break Bud — public legal/support site

Static pages Apple requires to be **live** before you submit: privacy policy, support, terms.
`index.html`, `privacy.html`, `support.html`, `terms.html` — plain HTML, no build step.

## Deploy (pick one — fastest first)

### Option 1 — GitHub Pages (free, accepted by Apple)
```bash
# from a repo that has this site/ folder pushed:
# GitHub → repo → Settings → Pages → Source: "Deploy from a branch"
#   Branch: main · Folder: /site  → Save.
# Live in ~1 min at:
#   https://<your-user>.github.io/<repo>/privacy.html
```
Or a dedicated repo:
```bash
cd site
git init && git add . && git commit -m "Break Bud legal site"
gh repo create breakbud-site --public --source=. --push   # needs: gh auth as your account
# then enable Pages on that repo (root folder).
```

### Option 2 — Your own domain (breakbud.app)
Host these four files so they resolve at:
- `https://breakbud.app/privacy`  (or `/privacy.html`)
- `https://breakbud.app/support`
- `https://breakbud.app/terms`
If you use clean URLs (no `.html`), rename files or configure your host's rewrites.

### Option 3 — Netlify / Vercel drag-and-drop
Drag the `site/` folder into Netlify Drop (app.netlify.com/drop) → instant URL.

## After it's live — update the app to match
Set the real URLs in `lib/legal.ts`:
```ts
export const PRIVACY_POLICY_URL = "https://<your-live-url>/privacy.html";
export const TERMS_URL = "https://<your-live-url>/terms.html";
```
(Currently placeholders `https://breakbud.app/privacy` + `/terms`.)

## Then these URLs go into:
- The **Family Controls entitlement** form (Website / privacy fields).
- **App Store Connect**: Privacy Policy URL (required), Support URL (required), Marketing URL.

> `[REVIEW]` items in `privacy.html` (legal entity) and `terms.html` should be finalised by counsel
> before public launch, but the pages are complete enough to host now and unblock the entitlement +
> ASC record.
