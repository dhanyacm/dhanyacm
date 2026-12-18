# Content migration map (Phase 1 audit)

Audited: repository `dhanyacm/dhanyacm`, branch `master`, last commit `ab8e129` (2026-02-11).
Folders starting with `_` are not published by Jekyll, so this file is not part of the live site.

Nothing has been changed or deleted yet. This is a record of what exists, what happens to it, and why.

## 1. Published URLs today (all will keep working)

| URL | Source | Linked from | Status |
|---|---|---|---|
| `/` | `index.html` | n/a | Live. 6 tiles, "little bit about me" section |
| `/aboutme.html` | `aboutme.html` | Menu, home button | Live. Contains outdated employer reference |
| `/resume.html` | `resume.html` | Home tile "Curriculum Vitae" | Live. Mostly current |
| `/webportfolio.html` | `webportfolio.html` | Home tile "Web Development" | Live. 8 sites; 3 further entries commented out |
| `/lifegoals.html` | `lifegoals.html` | **Nothing** (orphaned) | Live but undiscoverable |
| `/paintings.html` | `paintings.html` + `_data/paintings.yml` | **Nothing** (tile commented out) | Live but undiscoverable |
| `/artandcrafts.html` | `artandcrafts.html` | **Nothing** (tile commented out) | Live but undiscoverable |
| `/techtalks.html` | `techtalks.html` | **Nothing** | Unedited Bootstrap template (see 3) |
| `/404.html` | `404.html` | n/a | Custom error page, keep |
| `/crafts/2019/06/14/desktop_light_upcycled.html` (and `/crafts/2019/10/14/beer_bottle_upcycled.html`) | `crafts/_posts/*` | Inline on Art & Crafts page only | Live (Jekyll default permalink) |
| `/art/2019/10/14/watercolor.html` | `art/_posts/*` | Nothing | Placeholder text, uses a layout that doesn't exist |
| `/assets/*.pdf`, `/assets/Revibes99-Mastersheet.xlsx` | `assets/` | Nothing | Publicly downloadable (see 4) |
| `/sitemap.xml` | `jekyll-sitemap` | n/a | Keep |

Rule for the rebuild: every URL above keeps resolving. New pages are added alongside; no existing file is renamed or removed.

## 2. Homepage tiles: current and proposed

The tile component (`section.tiles > article`) is reused unchanged. The page has exactly six tiles today and the brief proposes six categories, so the count stays the same.

| # | Current tile (image, link) | Proposed tile | Image kept | Link |
|---|---|---|---|---|
| 1 | Curriculum Vitae (`pic14`, `/resume.html`) | **Professional Journey** | `pic14` | `/resume.html` (unchanged URL) |
| 2 | Blog (`pic07`, blog.dhanyacm.com) | **Thoughts & Memories** | `pic07` | New hub `/thoughts.html`, which links to the blog |
| 3 | Tech Talks (`pictech`, tech.dhanyacm.com) | folded into Thoughts & Memories | `pictech` stays on `/techtalks.html` | Link to tech.dhanyacm.com preserved on the hub |
| 4 | Photography (`pic02`, Flickr) | **Creative Studio** | `pic02` | New hub `/creativestudio.html` (Peacock Frames link prominent; Flickr link kept) |
| 5 | Web Development (`pic06`, `/webportfolio.html`) | **Things I'm Building** | `pic06` | `/webportfolio.html` (unchanged URL, reorganised) |
| 6 | The Secret Trails (`pic03`, link commented out, "Coming soon") | **Explorations** | `pic03` | New hub `/explorations.html`, which links Life Goals and The Secret Trails |
| new | n/a | **About Me** | `pic11` is a 800x239 strip, so a better-fitting existing image is needed; candidate `pic04` or `pic05` (both already in the repo) | `/aboutme.html` |

Result: 7 categories would need 7 tiles. The brief says to keep the current count if suitable and otherwise add tiles with the same component. Options: (a) six tiles with About Me kept in the intro section's existing button (as today); (b) seven tiles. See decision D1.

## 3. Page-by-page classification

| Page | Retain | Outdated / defective | Duplicate | Plan |
|---|---|---|---|---|
| **index.html** | Tile layout, intro section, tile images | "India based traveller, photographer, blogger and tech enthusiast" omits the professional dimension. Secret Trails tile marked "coming soon". Photography tile links over `http`. Commented-out tiles for Paintings and Art & Crafts | n/a | Rewrite names, descriptions, destinations and intro text only. Re-use commented tiles' images |
| **aboutme.html** | Whole personal story (parents, Ram, Diva and Hachi, hobbies, dreams, song lines) | "…is now working for Ericsson in their NFV-Mano space" is outdated (CV says Gadgeon since Jul 2022). Typos: "resitance", "piller", "abandonded", "labouratry", "women". No professional summary | Career paragraph repeats the CV | Update the career paragraph, add the 25+ years, product, data and AI line. Keep every personal passage. Typo fixes only |
| **resume.html** | Accordion, timeline CSS, all 5 roles, education, certifications, awards, Beyond Work | Page title "Professional Journey" but banner says "Professional Portfolio" with an empty paragraph. Travel card uses a briefcase icon. Award 4 has no year. No mention of data analytics or AI-enabled capabilities (nothing on the page to base it on) | Beyond Work repeats the home tiles | Restructure within the same markup. Add summary sentences only from facts already on the page or confirmed by you (D3) |
| **webportfolio.html** | 8 live entries, their images and links | Winning Earth image `images/websites/winningearth.jpg` is **missing** (broken image on the live page). Three commented-out entries (Secret Trails, Peacock Frames, Grow My Greens) reference missing images. Stem Academy flagged "discontinued" but "See Live" button still shown | Dhanya CM entry describes this site | Move to a YAML data file rendered by the same `spotlights` markup. Add the brief's projects. Entries without a description or URL are held back, not invented (D4) |
| **lifegoals.html** | Everything (25 KB). Crossed-out items stay crossed out | Karnataka row has `<del/>` (not a closing tag), so the strike-through spills over the cells. Tamil Nadu cell has a stray `)`. "6 Continents" line lists 7 names. Not linked from anywhere | n/a | Keep the content as is. Link it from Explorations. Fix the markup only after you confirm what the Karnataka row should strike (D5) |
| **paintings.html** | Carousel markup and CSS | `_data/paintings.yml` has 3 entries with generic descriptions ("A calm morning with warm tones…"), and `forest-light.jpg` in the data does not match the real file `forest-light.jpg.jpg`, so that slide has a broken image. The 4 "New Doc 2018-…" scans in `images/paintings/` are not used by the carousel. Unclear whether the three listed images are your paintings | `_data/` also holds copies of the same 3 images | Keep. Link from Creative Studio. Fix the file-name mismatch only. Confirm which images are yours (D6) |
| **artandcrafts.html** | Both upcycle tutorials, blog link | Page shows `post.content` raw. Only the `crafts` category is listed. No embroidery content anywhere on the site | n/a | Keep. Link from Creative Studio |
| **art/_posts/…watercolor.md** | n/a | Title "RaviVarma", body "Test description", layout `art` does not exist | n/a | Not touched. Hidden from nav. Needs your decision (D6) |
| **techtalks.html** | URL | Unedited Bootstrap sidebar/carousel template: "Home 1", "Go somewhere", `<img src="...">`. Not linked from anywhere. Home tile goes to tech.dhanyacm.com instead | Duplicates the external tech blog | Keep the URL. Do not link it. Proposed: leave as is until you decide (D7) |
| **404.html** | Everything | Loads a `//` protocol-relative Google font (works) | n/a | No change |
| **_includes/header.html** | Layout | Menu has only Home and About Me. `<meta description>` is the same on every page, `page.description` is never used. No canonical or social tags. Logo link is relative (`index.html`), which breaks on nested URLs such as `/crafts/…` | n/a | Menu gets the new category links. Per-page descriptions. Add canonical and Open Graph tags. Fix the logo link |
| **_includes/footer.html** | Contact section, social icons | Form posts to `formspree.io/f/cmdhanya@gmail.com`. Formspree's `/f/` endpoints take a form ID, not an email, so this form is probably not working. I cannot test it from here | n/a | Needs your Formspree form ID (D2). Not invented |
| **_config.yml** | Everything | `paginate: 5` without the plugin, `include: ["_pages"]` for a folder that doesn't exist, `theme: jekyll-theme-cayman` while the layouts are fully custom | n/a | Leave. Harmless |

## 4. Items that need your approval before anything is touched

1. **Public files in `assets/`.** Four resume PDFs and `Revibes99-Mastersheet.xlsx` are downloadable at `https://dhanyacm.com/assets/<filename>` even though no page links to them.
   - `Dhanya_PMResume_2023.pdf` contains your **street address**, phone and email.
   - The other resume PDFs contain your phone and email.
   - The spreadsheet has two sheets named "Batchmate Master" and "Guest Master", which look like a list of other people. I did not read the contents.
   - Removing them from the repo stops them being served, but copies stay in the git history.
2. **Phone number and city list** are shown in the footer of every page. This is existing content and I have left it. Please confirm you want it kept.
3. **`about.html` personal material** (parents' deaths, partner's first name, dogs' names) is existing content and is kept exactly.

## 5. New content and where it comes from

| New item | Source of truth | Notes |
|---|---|---|
| `/creativestudio.html` | Existing paintings, art and crafts pages; About Me text; Peacock Frames repo URL from your brief | Embroidery: the site has only a one-line mention in About Me and in the Art & Crafts intro. No gallery will be invented |
| `/explorations.html` | `lifegoals.html`, Secret Trails URL, blog "Travel" label link | No trips are listed that aren't already in Life Goals or the Secret Trails data |
| `/thoughts.html` | Blog and tech blog links already on the site; blog "Travel" and "Arts and Crafts" label links | The blog started in 2004 (stated on the Web Portfolio page). No articles are listed, because I can't reach the blog from here |
| `_data/projects.yml` | `webportfolio.html`, your brief | Fields: name, description, status, url, github, image, show |
| `/now.html` + `_data/now.yml` | Your brief | Four sections, text taken from you, not guessed (D8) |

## 6. Decisions needed (details in the chat reply)

- D1: Six tiles or seven, and which image for About Me.
- D2: Formspree form ID, if you want the contact form fixed.
- D3: What to say about data analytics and AI on the CV page (the page currently has no such evidence beyond Big Data architecture, "Traffica" and a business-analytics MBA/Wharton course).
- D4: Descriptions, status and any URLs for Oormakoodu, The Unheld and Grow My Greens.
- D5: What the Karnataka row in Life Goals should strike through.
- D6: Which paintings are yours; whether to hide the "RaviVarma" test post.
- D7: What to do with the unfinished Tech Talks page.
- D8: Current text for the Now page.
- D9: Whether to remove the files listed in section 4 from the repo.

## 7. Decisions received and what was done (18 Dec 2026)

| # | Your answer | Action |
|---|---|---|
| D1 | Six tiles; About Me stays on the intro button | Tiles are now Professional Journey, Creative Studio, Explorations, Thoughts & Memories, Things I'm Building and Now. Same component, same images, same colours |
| D2 | Wants a static-site alternative | Form now posts to formsubmit.co (no sign-up). Needs one activation click |
| D4 | Oormakoodu is an Instagram/YouTube page, The Unheld is a Substack, Grow My Greens is planned | All three listed in `_data/projects.yml` with your wording, no links, because no URLs were given |
| D5 | Life Goals is a private reminder, not a public page | Not linked anywhere. Set to `noindex` and removed from the sitemap. **Still reachable at /lifegoals.html**, because the file is in the repo. The Karnataka markup was not touched |
| D6 | The three paintings were placeholders; wants an easy way to post creations | `_data/paintings.yml` moved to `_migration/retired/`. Added `_data/creations.yml`, shown on Creative Studio and (category `painting`) on the Paintings page. Seeded with your two upcycle projects. The "RaviVarma" test post and the four 2018 scans were left untouched |
| D7 | Point Tech Talks at tech.dhanyacm.com for now | `/techtalks.html` now redirects there. The original template is kept in `_migration/retired/` |
| D9 | Remove the five files | Removed from `assets/`. They remain in git history |
| D3, D8 | Not answered | D3: AI is only mentioned as an interest on the About page; the CV lists analytics only as far as the page already supports. D8: Now page seeded with this site, Peacock Frames and The Secret Trails; other sections hidden |

## 8. Other changes made

- `resume.html`: banner title now "Professional Journey" (matches the page title), "Areas of Expertise" section added using only facts already on the page, Travel card icon changed from a briefcase to a plane, long Certifications heading allowed to wrap on mobile, dead commented download link removed.
- `aboutme.html`: outdated Ericsson sentence replaced, typos fixed. The personal passages and the song lines were not touched.
- `_includes/header.html`: per-page description, canonical and Open Graph tags, noindex support, menu now lists every section, logo link fixed.
- Winning Earth no longer shows a broken image (it moved into the projects table).
- `css/` and `js/` are unchanged. `images/creations/` holds web-safe copies of your four 2018 paintings (the originals stay in `images/paintings/`).
