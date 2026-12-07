# restaurant-menu-editor-MAIN-

**What it is:** the stand-alone, phone-friendly menu and business editor for Gulf Coast Radar businesses, built with Next.js 14 (pages router) and deployed on Vercel. **What it does:** a restaurant opens `/?slug=<business>` or `/<slug>` and enters its PIN. It can then edit today's items, menu, drinks, specials, sides, rotating sections, events, happy hour, hours, gallery photos, staff phones and business info, and compose a social post. All reads and writes go to the `gcr-api-clean` API. **Status:** working front end. The last code change was 2026-07-12; since then only a README commit on 2026-11-11. It needs `gcr-api-clean` to be deployed.

## Where it fits

This is the owner-facing editor for **Gulf Coast Radar** listings, the CyberCheck business data in Supabase that the public GCR site reads. Businesses keep their own menus and photos current without a partner API. It overlaps with the editor that grew inside the GCR working tree, [`restaurant-menu-editor`](https://github.com/CultureReset/restaurant-menu-editor); this repo is the newer and more complete one. It does not use the Ghost box, SMS approvals or Paperclip. The staff phone list it manages is stored by the API.

## How it works

1. **Routing.**
   - `pages/index.js` (about 2,400 lines) is the whole editor. It reads `slug` from the query string.
   - `pages/[slug].js` renders the same editor at `/<slug>`, using `getServerSideProps` so the route is server-rendered.
   - `pages/new.js` creates a business with name, slug, tagline, icon and PIN via `POST {API_URL}/api/menu-editor/create`.
2. **Sign-in.** `POST /api/menu-editor/:slug/auth` with the PIN returns a token. Every later call sends it in the `x-menu-token` header. `GET …/:slug/data` loads the entity, menu sections and items, photos, happy hours and so on, and normalises field names.
3. **Tabs.** today, menu, drinks, specials, sides, daily, events, happyHour, hours, dailyFeatures, gallery, share, preview and business, plus availability and fuel. Which tabs show depends on the business type, falling back to the full restaurant set. Features:
   - Per-section day picker and rotating sections (for example "Beer on Tap" or "Catch of the Day").
   - Today toggles: catch of the day, available, on tap, market price.
   - Up to 3 images per item.
   - Gallery with photo types, Hero and Cover badges, captions, bulk upload, camera capture, and up to 10 "Trip Swipe" photos.
   - Staff phone management.
   - A Share tab that hands one composed post to the OS share sheet.
4. **Writes.**
   - `POST …/:slug/save` saves the full payload.
   - Uploads: `…/:slug/upload`, either directly or through `pages/api/upload.js`, which proxies multipart uploads to `gcr-api-clean`.
   - Other endpoints: `…/:slug/set-hero`, `…/:slug/availability[/id]`, `…/:slug/fuel` and `…/:slug/staff[/id]`.
   - An AI helper calls `/api/admin/gcr/grok…`.
5. **Retired pieces.** `pages/api/data.js` only returns `410` ("use /api/menu-editor/:slug/save"). `pages/index-hardcoded-demo.js` is the original hard-coded demo editor; it points at `localhost:3001`. `scripts/seed-menu.js` seeds a menu into Vercel Blob, the pre-API approach, from `scripts/gulfislandgrill.json`.

## What's inside

| Path | Contents |
|---|---|
| `pages/index.js` | The editor: PIN screen, all tabs, gallery, share, save. |
| `pages/[slug].js` | `/<slug>` route that renders the editor. |
| `pages/new.js` | Create-a-business form. |
| `pages/_app.js` | App wrapper with global CSS. |
| `pages/api/upload.js` | Upload proxy to `gcr-api-clean` (10 MB limit, via formidable). |
| `pages/api/data.js` | Retired endpoint (410). |
| `pages/index-hardcoded-demo.js` | Original demo editor, kept for reference. |
| `styles/` | `globals.css` and `Home.module.css`. |
| `scripts/` | `seed-menu.js` and a sample menu (`gulfislandgrill.json`). |
| `tests/e2e.spec.js`, `tests/debug*.js` | Playwright end-to-end test (PIN auth, tabs, sides, rotating sections, save) and debug scripts. |
| `final-test.js`, `full-test.js`, `full-test-v2.js`, `test-app.js`, `screenshot-test.js` | Ad-hoc Playwright runs against `http://localhost:3001` with a demo slug and PIN. |
| `package.json`, `package-lock.json`, `next.config.js`, `vercel.json`, `.npmrc` | Next 14.2.29, React 18, react-tinder-card, react-spring, formidable and form-data. Playwright is a dev dependency. `legacy-peer-deps=true`. |

## Run / deploy

```bash
npm install
npm run dev                 # http://localhost:3000
npm run build && npm start
node tests/e2e.spec.js      # needs the app on :3001 and a reachable API
```

Deploy on Vercel (`vercel.json` sets `framework: nextjs`). Config, names only: `NEXT_PUBLIC_API_URL` (editor; defaults to `https://gcr-api-clean.vercel.app`) and `NEXT_PUBLIC_GCR_API` (upload proxy; same default).

## Last month

- 2026-11-11: one commit, "docs: add a clear README of what this repo is and how it works".
- Not merged: `claude/data-structure-impl-sg0g6w` (README expansion, July) and `claude/repo-code-analysis-y4n1k7` (README rewrite, 2026-09-30).

For context, earlier history is 27 commits:

- 2026-06-01–02: first version, uploads to Supabase storage, rotating sections and Playwright tests.
- June: day picker, launch-ready daily controls, and a fix so `new.js` stops calling the retired `/api/data`.
- 2026-07-01–02: gallery rebuild, Trip Swipe photo curation and today-toggles wired to DB columns.
- 2026-07-12: business-type-aware tabs, availability and fuel tabs, staff phones, share tab and camera capture.

## Gaps and risks

- **Depends on the API.** Every feature depends on `gcr-api-clean` `/api/menu-editor/*`. This repo has no backend of its own, and its retired `/api/data` endpoint just returns 410.
- **Security rests on the PIN.** A short PIN plus the token returned by the API is the only access control. The tests use a demo PIN for a real-looking slug, so make sure that PIN isn't live.
- **Leftover files.** The hard-coded demo page and the Vercel Blob seed script are leftovers. The root-level `*-test.js` scripts duplicate `tests/`.
- **No secrets found** in the tracked files.
