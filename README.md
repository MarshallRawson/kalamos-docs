# kalamos-docs

Public documentation site for **Kalamos** — served at **https://kalamos.bible**
via GitHub Pages. This repo holds *only* documentation and the static site; the
app source is **not** published here.

## What's in here

| Path | Purpose |
|------|---------|
| `index.html` | Landing page |
| `guide.html` | User guide (iOS / iPad / Android) |
| `features.html` | Public feature & platform matrix + web roadmap |
| `support.html` | Support / FAQ (App Store & Play "support URL") |
| `privacy.html` | Privacy policy (**required** by both app stores) |
| `terms.html` | Terms of use |
| `app/` | Reserved slot for the browser build — currently a "coming soon" page |
| `assets/` | Shared `style.css` + `reed.svg` logo/favicon |
| `CNAME` | Tells GitHub Pages to serve the custom domain `kalamos.bible` |
| `.nojekyll` | Serve files as-is (skip Jekyll processing) |
| `404.html`, `robots.txt`, `sitemap.xml` | Housekeeping |

No build step. Everything is plain, self-contained HTML/CSS (no external CDNs),
so it works on GitHub Pages the moment it's pushed.

## Preview locally

```sh
cd kalamos-docs
python3 -m http.server 8000
# open http://localhost:8000
```

Note: links use root-absolute paths (`/guide.html`, `/assets/...`), which resolve
correctly under both `localhost:8000/` and `https://kalamos.bible/`.

---

## Deploy: GitHub + custom domain (one-time)

These steps need your GitHub account and your `kalamos.bible` domain registrar —
they can't be done from this machine. Do them in order.

### 1. Create the repo and push

```sh
cd kalamos-docs
git remote add origin git@github.com:<your-username>/kalamos-docs.git
git push -u origin main
```
(Repo can be **public or private** — GitHub Pages works with either on current plans.
If you keep the app source closed, this docs repo is safe to make public.)

### 2. Turn on GitHub Pages

Repo → **Settings → Pages**:
- **Source:** *Deploy from a branch*
- **Branch:** `main`, folder `/ (root)` → **Save**

Because a `CNAME` file is committed, the **Custom domain** field will auto-fill
with `kalamos.bible`. Leave **Enforce HTTPS** unchecked until DNS resolves (step 3),
then check it.

### 3. Point DNS at GitHub (at your `kalamos.bible` registrar)

For the **apex** domain `kalamos.bible`, add these four **A** records and four
**AAAA** records, all with host/name `@`:

```
A     @   185.199.108.153
A     @   185.199.109.153
A     @   185.199.110.153
A     @   185.199.111.153
AAAA  @   2606:50c0:8000::153
AAAA  @   2606:50c0:8001::153
AAAA  @   2606:50c0:8002::153
AAAA  @   2606:50c0:8003::153
```

(Optional) redirect `www` → apex with a CNAME record:
```
CNAME  www   <your-username>.github.io.
```

DNS can take minutes to a few hours to propagate. Verify with:
```sh
dig +short kalamos.bible
```
When it returns the four `185.199.x.153` addresses, go back to **Settings → Pages**
and enable **Enforce HTTPS**. GitHub provisions the TLS certificate automatically.

### 4. Done

`https://kalamos.bible` serves the site; `https://kalamos.bible/app/` shows the
web-app placeholder.

---

## Before you submit to the app stores

- [ ] Set up email at **kalamossupport@proton.me** (or replace that address across the
      site with a real one). App Store & Play both require a working support contact.
- [ ] Give **privacy.html** and **terms.html** a final read for your jurisdiction.
      They accurately describe the app's no-accounts / local-first / E2E-encrypted
      design, but a human review before publishing is wise.
- [ ] In App Store Connect / Play Console, set:
      - Privacy Policy URL → `https://kalamos.bible/privacy.html`
      - Support URL → `https://kalamos.bible/support.html`
      - Marketing URL (optional) → `https://kalamos.bible/`
- [ ] Swap the disabled "App Store — soon" / "Google Play — soon" buttons on
      `index.html` for real store links once the listings are live.

---

## Later: dropping the real web app into `/app/`

When the Flutter web target is built (see the web roadmap in `features.html`),
publish it into the reserved `/app/` path:

```sh
# in the Flutter app repo
flutter build web --release --base-href /app/
# then copy build/web/* into this repo's app/ (replacing index.html)
```

The `--base-href /app/` is required so the app loads its assets from
`kalamos.bible/app/`. The current `app/index.html` placeholder gets overwritten by
the build's own `index.html`. (`.gitignore` already ignores the generated Flutter
web artifacts so you commit them deliberately, or adjust as you prefer.)
