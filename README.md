# EOTWSG Media Library

One home for every EOTWSG image — website, Gumroad, blog, newsletter, and the
pack covers — with a lite, Identity-gated gallery page for browsing, downloading,
and uploading. Public repo (owner-ruled 2026-11-15): images are public-facing
assets, served from the gallery site's own Netlify domain, exactly like the
newsletter image repo.

**Repo:** https://github.com/autosponsor/eotwsg-media-library
**Gallery (after deploy):** https://eotwsg-media-library.netlify.app/ (site name set at deploy time)

## Layout

| Folder | What's in it | Files |
|---|---|---:|
| `covers/` | The 12 Gumroad pack covers (PKG-001–PKG-012), 1376×768 PNG, photorealistic style | 12 |
| `website/` | eotwsg.com site assets: hero + section art, pack cards (pkg-001–011, pkg-013), posters, favicon, book flat-lays | 80 |
| `website/assets-new/` | User-supplied + alternate site art variants (tracked in the website repo under `assets-new/`) | 22 |
| `website/app-img/` | Field Library app image variants that differ from the site versions (incl. the app's pkg-012 + pkg-013 cards) | 9 |
| `website/app-icons/` | Field Library PWA icons (192 / 512 / 512-maskable) | 3 |
| `gumroad/` | Gumroad store imagery: 12 interior-spread thumbnails (1200×1200) + the live Off-Grid Battery Revival cover | 13 |
| `blog/` | Blog post images (onsite migration) + `blog/newsletter/` JPG copies for Image CDN transforms (Dec 1) | 54 |
| `newsletter/` | Grid-Down Weekly issue images, one dated folder per issue (hero + item art) | 14 |
| `illustrations/` | Book illustrations — Quick Share batch, Nov 18 2026 (see `illustrations/INDEX.md` for the catalog + flags) | 182 |
| **Total** | | **389** |

## Image URLs

Every file is reachable at the gallery site's domain (Netlify publishes the
repo root, so paths match the repo):

```
https://eotwsg-media-library.netlify.app/<path>
```

Examples:

```
https://eotwsg-media-library.netlify.app/covers/PKG-001.png
https://eotwsg-media-library.netlify.app/newsletter/2026-11-09/hero.jpg
https://eotwsg-media-library.netlify.app/website/hero-command.webp
```

GitHub raw works too:
`https://raw.githubusercontent.com/autosponsor/eotwsg-media-library/main/<path>`.
jsDelivr (`cdn.jsdelivr.net/gh/...@main/...`) served these until Dec 2026;
see the fragility note below for why it is no longer the primary path.

**Known fragility (observed Dec 3, 2026):** this repo is ~221 MB, over
jsDelivr's 50 MB package limit. `@main` URLs can return 403 ("Package size
exceeded the configured limit of 50 MB") on a cold cache, then serve 200 once
warmed. Pinned-commit URLs and the Netlify site domain
(`https://eotwsg-media-library.netlify.app/<path>`) served reliably in the
same checks. The jsDelivr data API listing also truncates (143 files shown),
so the gallery browse below is incomplete. Prefer pinned or Netlify-domain
URLs for anything that must not break.

## The gallery

`index.html` at the repo root is the whole gallery — one static page, no build
step. It lists images through the GitHub trees API (no token needed for reads
on a public repo), shows thumbnails from this site's own domain, and gives a
copyable image link, GitHub link, and full-size view for every image.

- **Browse:** grid + folder filter + filename search. Thumbnails are lazy-loaded.
- **Download:** open the full-size image, or copy the image/GitHub link.
- **Upload:** pick a folder and files in the Upload panel. Uploads go through
  `netlify/functions/upload.js`, which commits them to this repo via the GitHub
  API. Images only (png, jpg, webp, gif, svg, avif), 4 MB max per file.
  Uploading a file with the same name as an existing one **replaces** it.
- **Freshness:** the GitHub listing picks a new file up right away; its image
  link serves once the redeploy finishes (about a minute).
- **Deploys:** every upload is a commit to `main`, which triggers a Netlify
  redeploy. Batch uploads when you can — each deploy costs credits.

## Netlify Identity gate (invite-only)

The gallery is protected by Netlify Identity, using the current
`@netlify/identity` package (v2, headless — the old `netlify-identity-widget`
is superseded). There is no pre-built login modal: the page has a small
EOTWSG-styled sign-in form, plus invite-acceptance and password-recovery flows.

- **Browser:** `index.html` imports `@netlify/identity` from esm.sh and calls
  `login()` / `getUser()` / `logout()` / `handleAuthCallback()` /
  `acceptInvite()` / `requestPasswordRecovery()`. The gallery only renders
  after a successful sign-in.
- **Server:** `netlify/functions/upload.js` is a Netlify Functions v2 function
  (`export default`) that calls `getUser()` and returns 401 without a valid
  session — uploads are genuinely protected, not just hidden.
- **What the gate does and doesn't do:** it gates the gallery page and the
  upload endpoint. It does **not** hide the images — this is a public repo, so
  anyone with a CDN link can view an image, exactly like the newsletter image
  repo. That matches the owner's ruling: these are public-facing assets.

## Owner setup (do once, after the Nov 16 credit reset)

### 1. Create the Netlify site
Netlify dashboard → **Add new site → Import an existing project → GitHub** →
pick `autosponsor/eotwsg-media-library`. No build command; `netlify.toml` in
the repo sets the publish directory (`.`) and the functions directory.
Suggested site name: `eotwsg-media-library`
→ https://eotwsg-media-library.netlify.app/

### 2. Enable Netlify Identity
Site dashboard → **Site configuration → Identity → Enable Identity**.
Then under **Registration preferences**, choose **Invite only** (nobody can
self-register). Under **Identity → Users**, invite your email
(`matthew.s.danielson@gmail.com`).

### 3. Accept the invite
Open the invite email and click the link — it lands on the gallery page, which
shows a "set your password" form. Set a password and you're in. (Password reset
works the same way via the "Forgot your password?" link on the sign-in form.)

### 4. Create the GitHub token for uploads
GitHub → Settings → Developer settings → **Personal access tokens →
Fine-grained tokens → Generate new token**:
- Token name: `eotwsg-media-library-upload`
- Resource owner: `autosponsor`
- Repository access: **Only select repositories** → `eotwsg-media-library`
- Permissions → Repository permissions → **Contents: Read and write**
- No other permissions needed. No expiration is fine (or set one and rotate it);
  the token lives only in the Netlify env var below, never in code.

### 5. Set the Netlify env var
Site dashboard → **Site configuration → Environment variables → Add a variable**:
- Key: `GITHUB_TOKEN`
- Value: the token from step 4
- Scope: all (the upload function reads it at runtime)

Then redeploy once (Deploys → Trigger deploy) so the function picks the var up.
Uploads work from then on.

## Filing notes (what went where, and what was skipped)

- **PKG-002 cover:** the local source file was named `PKG-002-sample.png` — it
  is pixel-identical to the live Gumroad PKG-002 cover (verified against the
  live download, 1376×768), so it was filed as `covers/PKG-002.png`.
- **PKG-013 Winter:** skipped on purpose — the Winter Pack keeps the owner's own
  image, and no Winter cover file exists in `~/workspace/gumroad-covers/`. The
  owner's Winter image is at `~/workspace/user/files/1000231454_1_o4yp.png`
  (2048×1143 landscape JPEG); file it as `covers/PKG-013.jpg` on request.
- **Battery cover:** filed as `gumroad/off-grid-battery-revival-cover.jpg` —
  the live cover (1373×2047 portrait, dimensions verified against Gumroad).
  The source file is named `.png` but holds JPEG bytes, so the extension was
  corrected to `.jpg` to match.
- **Newsletter:** the canonical set comes from the `eotwsg-newsletter-images`
  repo (14 files). The website repo's `assets/newsletter/` copies are
  byte-identical duplicates and were not filed twice.
- **App images:** `app/assets/img/` files byte-identical to site assets
  (pkg-002–pkg-006) were skipped; the 9 that differ (or are app-only, like
  pkg-012) live in `website/app-img/`.
- **Book flat-lays (Dec 3, 2026):** six user-supplied styled flat-lays filed
  under `website/` as WebP (q82, dimensions unchanged; JPEG originals stay in
  `~/workspace/user/files/`): `compact-field-manual-flatlay.webp`,
  `algonquin-survival-guide-flatlay.webp`,
  `post-collapse-engineering-flatlay.webp`,
  `north-american-foraging-manual-flatlay.webp`,
  `off-grid-battery-revival-flatlay.webp`,
  `grid-down-master-file-flatlay.webp`. Flags: the Compact cover in the shot
  reads "Compact Field Guide" (the book is the Compact Field Manual); the
  Battery cover uses a "DIY Off-Grid Battery Revival" title treatment that
  differs from the KDP title; the Foraging shot credits Matthew Danielson as
  author while records hold that title as an affiliate book (B0HGL1F3XW), not
  a KDP title; the Master-File shot's notebook page carries garbled AI text
  ("Slow Sand Piltration System" etc.). All six mappings verified against a
  contact sheet before commit.
- **Hero banner (Dec 4, 2026):** the first gallery upload (commit `6623774`,
  uploaded as `website/1000243542.jpg`) filed properly as
  `website/prepare-for-the-unexpected-hero.webp` (WebP q82, 4128×2304
  unchanged, 2.0 MB → 479 KB); the camera-named JPEG was removed in the same
  commit (original stays in git history). Homepage candidate for the Dec 17
  build.
- **Logo re-upload (Dec 3, 2026):** skipped — byte-identical to the
  tree/target mark already live as `website/favicon.png` + `website/app-icons/`.
- **Skipped:** `contact-sheet-8.png` (a contact sheet, not a cover);
  `assets-new/` `.json` sidecar files (not images); the 9:16 Grid-Down Weekly
  social promo webp (ambiguous home — social, not a newsletter issue image);
  book cover proofs (Post-Collapse Engineering wraparound, Compact cover proof
  — KDP assets, not website/Gumroad/blog/newsletter); the many unidentified
  user-uploaded files in `~/workspace/user/files/` (file individually on request).
