# Pixa Prompt

Fully static — no backend, no database, no build step. Deploy the folder as-is (e.g. to Netlify).

## How data works

- Public site reads prompts from `data/prompts.json`.
- Admin panel edits save to **this browser's `localStorage`** so you see them immediately — but no one else does yet, since there's no server to push them to.
- To publish for real visitors: in admin, click **Export prompts.json**, replace `data/prompts.json` with the downloaded file, and redeploy.

## Admin panel

- URL: `/souvik/paka/gon/admin/admin.html`
- Username: `Pixa Prompt`
- Password: `Ankan@123`

Hardcoded in `souvik/paka/gon/admin/admin.js` (client-side gate, not real server auth — fine for a low-stakes personal site).

**New Prompt fields:**
- **Title** — short and attractive
- **Category** — one main category (free text, becomes a URL-safe slug automatically)
- **Short Description** — 1–2 sentences
- **The Prompt** — the actual copyable prompt text (the main field)
- **Tags** — 3–5, comma separated
- **Before / After Photo** — attach directly from your device (see below)
- **Featured** / **Trending** / **Published** toggles

Toggle **Featured** → shows on the homepage "Featured Prompts" grid. Toggle **Trending** → shows in the homepage "🔥 Trending Prompts" row. Both update automatically.

## Images

Attach a photo directly from your device for **Before** and **After** — no hosting or URL needed, it's compressed and embedded straight into the prompt data.

- Attach only **After** → shown as one image.
- Attach **Before + After** → shown side by side, everywhere (cards, prompt page).

## Theme

**Light is the default/primary theme; dark is secondary.** Every page has a toggle (top-right of the navbar). Saved in `localStorage`.

## Prompt pages

Every prompt has its own page: `prompt.html?slug=your-prompt-slug`. It shows:
- View count + date
- Image (or Before/After side by side, with a blurred backdrop treatment)
- Title, category, tags, description
- Copy / Share / WhatsApp / Info action buttons
- A generic "How to Use This Prompt" step guide
- The full prompt text (with its own copy button)
- A "Similar Prompts" section (same category) at the bottom

Clicking any prompt card anywhere on the site (homepage, explore, similar prompts) navigates to its dedicated page — there's no popup/modal anymore.

## File structure

```
/index.html              Homepage
/explore.html            Search, filters, favorites view
/prompt.html             Dedicated prompt detail page
/about.html
/privacy.html
/data/prompts.json       All prompt data (the "database")
/css/style.css           Design system + components (light default, dark override)
/css/responsive.css      Breakpoints
/js/data.js              Loads prompts.json, applies admin's localStorage draft
/js/app.js               Homepage bootstrap
/js/search.js            Explore page search/filter logic
/js/prompts.js           Card rendering, copy-to-clipboard, date/view formatting
/js/prompt-detail.js     Dedicated prompt page logic
/js/favorites.js         localStorage favorites
/js/theme.js             Light/dark theme toggle
/souvik/paka/gon/admin/admin.html   Admin panel (hardcoded login)
/souvik/paka/gon/admin/admin.js     Admin CRUD logic (localStorage draft + export)
```

## Notes / decisions made during the rebuild

- No Sign In / Sign Up — there's no user-account system (static site, single hardcoded admin). Adding real visitor accounts would need a backend.
- No "AI Tools" compatibility pills on the prompt page — that data isn't part of the admin's field list, so nothing fake gets shown.
- Views/copy counts increment only in memory for the current browser session — they aren't persisted anywhere real without a backend.
- Favorites are stored per-browser in `localStorage`.
