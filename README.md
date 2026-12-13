# bouallegui.pages.dev

Portfolio and field notes for Ahmed Bouallegui - M.Eng student in Internet of Things and
Cybersecurity at Polytech Lille. Live at `https://bouallegui.pages.dev`, deployed by CI. Static
HTML, Tailwind, three.js on the hero only.

## Layout

```
index.html            hero + about teaser + selected work + recent notes
portfolio.html        six real projects
blog.html             published notes + what is in the queue
about.html            the longer story
resume.html           the CV in HTML (print stylesheet included)
contact.html          mailto composer + direct channels
404.html              the not-found page, served by the host on any miss
fr/*.html             French mirror of the six pages above (the notes stay in English)
posts/*.html          one file per note
feed.xml              RSS 2.0 of every note, generated from posts/*.html - do not hand-edit
sitemap.txt           every URL the site wants indexed
robots.txt            allow all, plus the two Sitemap lines
_headers              response headers served by the host (CSP, HSTS, cache, noindex on previews)
_redirects            the two index files onto their canonical directory forms
functions/[[path]].js  Pages Function catch-all, keeps the .html URLs at 200 and gates scraper UAs (see Deploy)
degoogle/index.html   the de-google talk deck, self-contained and deliberately unlinked: no nav,
                      no sitemap entry, noindex - reachable only by direct URL (see _headers)
favicon.ico           16/32/48 px, rasterized from images/favicon.svg
apple-touch-icon.png  180 px, same source
css/output.css        generated - do not hand-edit
js/theme.js           applies the stored theme before first paint
js/main.js            nav state, lightbox, fade-ins, parallax
js/contact-form.js    the mailto composer on the contact page
js/hero-loader.js     pulls the hero bundle only when the hero is on screen and motion is allowed
js/vendor/hero.bundle.js  generated from src/hero.js + three - do not hand-edit
fonts/                self-hosted latin subsets + fonts.css
images/               favicon, social card, portrait (and a 336 px variant for the about page)
images/projects/      hand-drawn SVG diagrams (640x360), no stock photography
src/input.css         the only CSS source
src/hero.js           the 3D hero, written against the three API
src/blog/*.md         the NixOS series drafts that posts/ is generated from
src/blog/template.html  authoring skeleton for a hand-written note, not served
cv/                   the three CVs: the LaTeX sources and the PDFs the site links
cv/img/               the CV photo and the institution marks used by the French and German CVs
scripts/              feed, blog generator, nav/footer stamping, crawler, sitemap check, font
                      subsets, social card, dev server, link check
```

## Commands

| Command | What it does |
| --- | --- |
| `npm install` | install Tailwind, esbuild and three |
| `npm run dev` | watch `src/input.css` → `css/output.css` (unminified) |
| `npm run build` | same, minified - this is what gets committed |
| `npm run hero` | bundle `src/hero.js` + three into `js/vendor/hero.bundle.js` |
| `npm run feed` | rebuild `feed.xml` from `posts/*.html` (titles, summaries and dates are read back out of the pages) |
| `make partials` | stamp the nav, the footer and the skip link into all 27 pages from `scripts/partials.mjs` |
| `npm run serve` | local preview on `http://localhost:8080` (dependency-free Node server) |
| `make css` / `make check` / `make fonts` / `make og` / `make hero` / `make feed` / `make partials` / `make cv` / `make crawl` / `make sitemap` | see `Makefile` |
| `node scripts/publish-blog.mjs` | regenerate the NixOS series from the markdown drafts (see below) |
| `node scripts/crawl.mjs` | serve the repo and fetch every reference the way a browser does, `srcset` candidates included, and fail if a French page's nav points at an English page |
| `node scripts/check-sitemap.mjs` | sitemap.txt must list exactly the indexable pages |

## How paths work (read this if the site looks unstyled)

Every local reference is **relative to the file that uses it** (`css/output.css`, and
`../css/output.css` inside `posts/`). That makes the site work in all three ways it gets used:
opened straight from disk, served from a subdirectory, or served at a domain root. Root-absolute
paths (`/css/output.css`) look tidier but break the first two - the page then loads with no CSS,
no nav, and no fonts, which is what "it looks like a plain HTML page" means.

The nav, the footer and the skip link are the same on every page. They live as a function in
`scripts/partials.mjs` and `scripts/render-partials.mjs` writes the result into each page, at the
root, inside `posts/` and inside `fr/`, with the relative prefix already resolved. The stamped HTML
is committed, so a page is navigable before any script runs and there is no runtime injector to
fail. Run `make partials` after adding a page or changing that markup.

## Languages

The six index pages exist in English and in French (`fr/`). `scripts/partials.mjs` knows which
pages have a counterpart and stamps the switch to the matching one: `about.html` to
`fr/about.html`, `fr/about.html` back to `about.html`. A note has
no translation, so on `posts/*` the switch goes to `fr/blog.html`, which says the notes are in
English. Each pair cross-links with `hreflang` alternates and both URLs are in `sitemap.txt`.
The CV follows the same split: `cv/bouallegui-cv-en.pdf` and `cv/bouallegui-cv-fr.pdf`, plus a
German `cv/bouallegui-cv-de.pdf` that no page links yet (see Open items).

One caveat when opening files directly: browsers block ES modules over `file://`, so the 3D hero
stays a CSS gradient there. Everything else works. For the real thing, run `npm run serve`.

## Conventions worth keeping

- **Nothing on this site is fictional.** No placeholder projects, no stock screenshots, no
  metrics that were not measured. If code is private, the card says so.
- **`css/output.css` is generated.** Run `npm run build` before committing; CI fails if the
  committed stylesheet does not match a fresh build.
- **Fade-ins are gated on `<html class="js">`.** Without JavaScript the site is still readable
  and navigable - the nav, the footer and the skip link are in the HTML, not injected at runtime.
  On a phone the menu is simply open, the hamburger is hidden, and the contact form says in a
  `<noscript>` note that it needs JavaScript and gives the address to write to instead.
  Keep it that way.
- **No inline script, no inline style.** `_headers` sets `script-src 'self'; style-src 'self'`, so
  anything inline is blocked in the browser. That is why the theme script is `js/theme.js`.
- **Motion is opt-out.** Everything animated checks `prefers-reduced-motion`, and the hero bundle
  is not even downloaded when motion is reduced.
- **Fonts are self-hosted** (latin subset, three families, one woff2 each). No third-party
  requests on any page. Regenerate with `make fonts`.
- **Images carry `width`, `height`, and a `srcset` when the displayed box is much smaller than the
  file.** The about-page portrait is displayed at 80 px, so it ships a 336 px variant (15 KB) next
  to the 1215 px original (187 KB).

## Deploy

The site lives at `https://bouallegui.pages.dev`, a Cloudflare Pages project fed by direct
upload: CI builds and checks the site, then `wrangler` uploads the artifact, so the host never
rebuilds anything. The deploy job is gated on the repository variable `CF_DEPLOY` (currently
`on`); flip it off to stop deploys without touching the token. `_headers` plus `_redirects` at
the repo root are what the host serves, and `_headers` marks the per-deploy hash subdomains
`noindex` so they cannot compete with the project domain. Pages' built-in pretty links answer
every `.html` URL with a 308 to the extensionless form, which fights the `.html` canonicals, so
`functions/[[path]].js` catches every request and answers `.html` paths by asking `ASSETS.fetch`
for the extensionless asset, which it serves at 200. The same Function answers obvious scraper
User-Agents (HTTP client libraries, headless browsers, no UA at all) with a 403 before serving
anything: a speed bump for the lazy majority, not a wall, and feed readers, search engines and
link preview bots pass it. The deploy job checks the repo out even
though the artifact carries the site, because wrangler picks up `functions/` from the working
directory.

Self-hosting instead means a server block, since `_headers` is Pages-specific. On Nginx:

```nginx
root /srv/bouallegui;
index index.html;
error_page 404 /404.html;          # otherwise the pretty 404 never shows
location ~* \.(woff2)$ { add_header Cache-Control "public, max-age=31536000, immutable"; }
```

## Open items

- The site is live at `https://bouallegui.pages.dev` and every canonical, `og:url`, `sitemap.txt`
  and feed link points there. If a custom domain is ever attached, the origin has to change in
  `scripts/build-feed.mjs` (`SITE`), `scripts/publish-blog.mjs`, `scripts/check-sitemap.mjs`,
  `robots.txt`, `sitemap.txt`, the noindex pattern in `_headers` and the canonical and `og` tags
  on the 27 pages.
- The project repositories are still not public on GitHub, so project cards point at writeups or
  at the contact page rather than at a repo. The website repository itself went public with the
  deploy, which also published the code excerpts quoted in the wireless note (labelled not public
  on the page) and the institution marks in `cv/img/`.
- The contact email is the Polytech Lille address, `ahmed-taha.bouallegui@polytech-lille.net`,
  everywhere the old tutamail one used to appear: page footers, both contact pages,
  `js/contact-form.js`, the three CV sources, the quoted config in the my-shell note and the
  generated feed. The old domain-shaped-email open item is closed by this.
- The hero bundles three 0.186.1 into `js/vendor/hero.bundle.js` (539,701 bytes, 135 KB gzipped)
  instead of pulling it from unpkg, so no third-party script is fetched at page load. `js/hero-loader.js`
  only asks for it when the hero is on screen and motion is allowed. Rebuild the bundle with
  `make hero` after touching `src/hero.js` or bumping `three`. If the hero goes, delete
  `src/hero.js`, the bundle, `js/hero-loader.js`, and the script tag in `index.html` and
  `fr/index.html`; the CSS gradient underneath already covers the hero.
- Nextcloud is up on the home server, and the index cards, `portfolio.html` and the alt text and
  boxes of `images/projects/vps.svg` now list the same stack as the CVs. Still open: the writeup
  of the setup, queued on `blog.html` and `fr/blog.html`.
- The German CV (`cv/bouallegui-cv-de.pdf`) is built and fits one page, but no page on the site
  links it yet. Decide where it should be reachable from, and whether the resume pages get a
  language switch of their own.

## Where the blog sources live

The eight-part NixOS series is generated from markdown drafts that live in the NixOS config
repo (`~/.config/nixos/blog/NN-*.md`), not in this repository. The copies in `src/blog/` are
numbered 01 to 09 with 06 missing: that part was dropped upstream, and the gaps are left in
place so the file names still line up with the config repo. Edit them there, then
run `node scripts/publish-blog.mjs` to regenerate `posts/*.html`, the series grid in
`blog.html`, and `sitemap.txt`. Then run `make feed`: `scripts/build-feed.mjs` reads the
title, summary and date back out of every file in `posts/`, so `feed.xml` cannot drift from
the page it points at. Every edit the generator makes to the prose (redactions,
host renames) is listed in `PATCHES`/`REDACTIONS` at the top of the script and printed
when it runs.

## Dark mode

Colours are CSS custom properties (`--surface`, `--ink`, `--slate-*`, `--ocean-ink`) declared in
`src/input.css` and referenced from `tailwind.config.js`, so a theme is a variable swap and
not a `dark:` prefix on every element. Light is the default; the OS preference is honoured
through `@media (prefers-color-scheme: dark)`, and the nav toggle sets
`<html data-theme="dark|light">` and remembers it in `localStorage`. `js/theme.js` runs in each
`<head>` and applies the stored choice before paint, so there is no flash. Dark hero bands keep
their light-on-dark greys in both themes (see the `.bg-ocean-deep, #hero` block).
Print output is unaffected: the `@media print` rules force black on white.

## License

GPL-3.0-or-later, full text in `LICENSE`. That covers the HTML, the CSS, the JavaScript, the build
scripts, the diagrams in `images/projects/`, the CV sources in `cv/` and the writing in `posts/`.
If you publish something built from this repository, the same terms apply to the whole of it.

A few things here are not mine to license:

- `fonts/files/*.woff2`: Inter, Space Grotesk and JetBrains Mono, all SIL Open Font License 1.1.
- `three@0.186.1`: MIT, bundled tree-shaken into `js/vendor/hero.bundle.js` and committed, home
  page only.
- Tailwind, PostCSS and autoprefixer: MIT, build time only.
- The six-lambda logomark in `images/projects/nix.svg`: my own drawing, but its geometry follows the
  parametric definition the NixOS project publishes, so the mark itself is theirs. NixOS design
  assets are CC BY 4.0 by the NixOS Project and contributors ([NixOS/branding](https://github.com/NixOS/branding));
  the attribution is also in a comment inside that file.
- `cv/img/`: the Polytech Lille, Université de Lille and Valeo marks that sit next to those
  names in the French and German CVs. They come from Wikimedia Commons (`File:Polytech Lille logo.gif` under
  CC0, `File:Logotype Université de Lille 2022.svg` and `File:Valeo Logo.svg` tagged public domain
  as simple logos), cropped to their monograms with ImageMagick. They are the institutions'
  trademarks and are used only to identify where I studied and worked. `cv/img/portrait-cv.jpg`
  is a crop of my own portrait, used as the CV photo; the French and German CVs carry one because
  that is the convention there, the English one does not.

Code quoted inside the notes stays under the terms of the project it came from. The wireless note
quotes from a private university repository; the keyboard note quotes from the course repository,
which is GPL-3.0-or-later as well, agreed with my binôme.

`images/projects/keyboard.jpg` is my own photograph, uploaded to the course wiki with the project
writeup and copied here, so it carries the same GPL-3.0-or-later as the rest of this repository.
