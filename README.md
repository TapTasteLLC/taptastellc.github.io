# static-site/

Legal-pages bundle served at `https://taptaste.app/{privacy,terms,support}` (Story 5.8). Pure HTML5 + CSS3 — no JavaScript, no build step, no dependencies. Deployed via Cloudflare Pages connected to this repository's `static-site/` directory.

## Files

| File | Slug | Purpose |
|---|---|---|
| `privacy.html` | `/privacy` | Privacy policy (data categories, no-sale, aggregate-licensing, CCPA + 30-day SLA) |
| `terms.html` | `/terms` | Terms of Service (age 13, scope-of-ratings, defamation/&sect;230, acceptable use) |
| `support.html` | `/support` | Three operator email channels: `support@`, `reports@`, `owners@taptaste.app` |
| `style.css` | shared | Light/dark via `prefers-color-scheme`, fluid typography, WCAG AAA contrast in both themes |
| `_headers` | n/a | Cloudflare Pages headers config (cache, content-type, referrer, permissions, HSTS) |

## Deployment

**Provisioning** (one-time, operator action — documented in detail in `docs/runbook-launch.md` from Story 5.11):

1. Cloudflare Pages → Create project → Connect to Git → select this repository
2. Production branch: `master` (or whichever branch the operator chooses for the legal-content publishing tier)
3. Build settings:
   - **Framework preset:** None
   - **Build command:** _(leave empty)_
   - **Build output directory:** `static-site`
4. Custom domain: `taptaste.app` (the operator's primary marketing/legal domain)
5. DNS: an `A` / `CNAME` record per Cloudflare Pages instructions; HTTPS cert auto-provisioned

**Subsequent updates** are automatic: a push to `master` that touches anything in `static-site/` triggers a rebuild and re-deploy. Cache TTL is 1 hour (`_headers`); the operator can purge via the Cloudflare dashboard for an immediate update.

**⚠ HSTS subdomain caveat.** The `_headers` file sets `Strict-Transport-Security: max-age=31536000; includeSubDomains`. The `includeSubDomains` directive forces every subdomain of `taptaste.app` (e.g., `staging.taptaste.app`, `api.taptaste.app`) onto HTTPS-only for any browser that has visited the legal pages. Once a user's browser caches this header, plain HTTP on any subdomain will fail to connect for the next 365 days — even if the operator never provisioned an HTTPS cert for that subdomain. **Before launching:** confirm any current or planned `*.taptaste.app` subdomain is HTTPS-ready. If a development subdomain over HTTP is needed, either drop `includeSubDomains` from `_headers` or use a separate domain (e.g., `taptaste-dev.app`) for development.

## Updating content

Every text change to `privacy.html`, `terms.html`, or `support.html` MUST also update the `Effective: YYYY-MM-DD` line at the top of the affected page. The previous version is preserved in this repo's git history; the visible date communicates currency to users (and to App Store reviewers) at a glance. There is no automated stamp — the manual update is the contract.

## Legal-consult workflow

Per Story 5.8 AC #2 / #3 every legal-binding paragraph in `privacy.html` and `terms.html` ships inside a `<section class="draft">` element with a top-of-page `<div class="draft-banner">` warning. This is intentional: the dev agent cannot author binding legal text, so the structural skeleton ships as a draft for the operator's legal consult ($500–$1,500 PRD budget).

The operator's workflow:

1. Send the three HTML files (or rendered URLs) to the legal consult.
2. Apply consult-mandated edits in-place.
3. **Remove every `<section class="draft">` wrapper** (preserve the inner content) and **remove every `<div class="draft-banner">`** banner.
4. Bump the `Effective:` line on the affected pages to the date of the post-consult publication.
5. Run the pre-submission grep guard:
   ```bash
   grep -rn 'draft' static-site/*.html
   ```
   The grep matches the literal string `draft` — most importantly the `class="draft"` attribute on `<section class="draft">` wrappers and the `class="draft-banner"` attribute on the top-of-page `<div>` warning. Expected output **after** the consult lands: zero matches across all three HTML files. The match disappears when both the wrapper elements and the banner `<div>` are removed; replacing draft prose without removing the wrappers will leave the grep firing on the unchanged `class=` attribute strings. Story 5.10 (pre-launch QA) executes this grep as part of the submission-blocking matrix; Story 5.9 (App Store Connect / Play Console) enforces it again before submission.

While drafts remain, the published Cloudflare Pages site IS publicly accessible — but the visible draft banner on each page communicates to any visitor that the policy is provisional. App Store reviewers will reject a binding-text app submission with a draft banner, which is the intended forcing function.

## Cross-references

- **Architecture rule** — `_bmad-output/planning-artifacts/architecture.md:162` (AR29: privacy/ToS hosted on separate static-web domain)
- **PRD reference** — `_bmad-output/planning-artifacts/prd.md:217` (Cloudflare Pages hosting decision); `prd.md:393` (FR35: ToS/privacy links shown before signup completion)
- **In-app discovery** — `lib/constants.ts` exports `PRIVACY_POLICY_URL`, `TERMS_OF_SERVICE_URL`, `SUPPORT_URL`. Signup uses them at `app/(auth)/signup.tsx:16,81,90`; settings uses them at `app/settings/index.tsx`.
- **Disclaimer copy alignment** — `components/DisclaimerFooter.tsx:15` is the canonical single-line scope-of-ratings phrasing; `terms.html`'s `#scope-of-ratings` section preserves its semantic content in legally-binding form.
- **Mailto pattern** — `support.html`'s contact blocks mirror the `mailto:?subject=…` URL-encoded pattern from `DisclaimerFooter.tsx:28` so the operator's inbox filters match by subject prefix uniformly.
- **Launch runbook** — `docs/runbook-launch.md` (created in Story 5.11) will document Cloudflare Pages provisioning, custom domain, DNS, HTTPS, and the legal-consult vendor decision in step-by-step form.

## Why a single repo (not a separate static-site repo)

The original architecture phrasing called for a "separate static-web domain." That language conflated two concerns: the **domain** (which is separate — `taptaste.app/{privacy,terms,support}` resolves via Cloudflare Pages, not the React Native app) and the **repository** (which can be either separate or shared). For a solo-operator MVP we keep the bundle in this repo so:

- Privacy/Terms text changes ship in the same PR as the in-app code that links to them.
- Git history of legal copy is co-located with the application history that depended on it.
- One CI / one deploy / one credential surface.

If the operator ever needs to extract `static-site/` to its own repo (e.g., to give a non-engineer editor write access without giving them write access to the app code), `git filter-repo --subdirectory-filter static-site` produces a clean extraction that preserves the legal-copy history. Until then, single-repo is simpler.

## What this directory does NOT contain

- No `index.html` for the bare `taptaste.app/` domain. That root path is reserved for a future marketing landing page (or for app-store-redirect logic) — out of scope for Story 5.8.
- No analytics tag of any kind. Tracking visitors to the privacy policy is its own privacy problem; we sidestep it by collecting nothing.
- No third-party scripts, web fonts, or external assets. Every byte the user receives is served from this directory.
- No build pipeline. `npm install` does nothing in this directory; Cloudflare Pages serves the files as-authored.
