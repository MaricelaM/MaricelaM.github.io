# Site log

A running record of what was changed on this site and how to work with it.
This file is excluded from the built site (see `exclude` in `_config.yml`).

## 2026-12-17 — Rebuilt from the Academic Pages template

### Design
- Replaced the template's sidebar layout with a single-page homepage (header with photo
  and link pills, then Research, Papers, Contact) and a separate CV page at `/cv/`.
- No news section. Light and dark colours follow the visitor's system setting.

### Where things live
| To change | Edit |
|---|---|
| Title line, pitch, link pills, research text, office | `_pages/about.md` |
| Papers (shown on homepage and CV) | `_data/papers.yml` |
| CV sections: positions, education, talks, teaching, awards, service, skills | `_data/cv.yml` |
| Email addresses, site name, description | `_config.yml` (`contact_emails`, `author.name`) |
| Photo | `images/profile.jpg` (600×600) |
| Colours, spacing, fonts | `assets/css/home.css` |
| Page structure | `_layouts/base.html`, `home.html`, `cv.html`; `_includes/paper-list.html`, `email.html` |

### Content sources
- CV sections and paper list: CV2.pdf (May 2026), updated for the postdoc.
- Research text: condensed from ResearchStatement.pdf (Feb 2026).
- DOIs and PhD thesis title/link: OpenAlex and Semantic Scholar. Google Scholar could not be
  read automatically; no papers beyond the eight on the CV were found.

### Removed from the template
- Sample publications, talks, teaching, portfolio and blog posts, and their listing pages.
- Talk-map files and the `scrape_talks` workflow, markdown generator, sample PDFs and images.

### Email
- Addresses are stored as user + domain and joined in the browser, so the full address
  is not in the page source. Visitors still see a normal clickable link.

### Hosting
- Custom domain maricela.best, DNS and certificate OK. Enforce HTTPS switched on (via the GitHub API).

### Local preview
```sh
cd ~/Documents/MaricelaM.github.io
PATH="/opt/homebrew/opt/ruby/bin:$PATH" bundle exec jekyll serve
```
Then open http://localhost:4000. Restart after editing `_config.yml`.
Ruby 4.0 came from Homebrew; gems are in `vendor/bundle` (ignored by git).

### CV hidden for now
- The CV page is switched off until it is ready: `/cv/` is not built and nothing links to it.
  The content in `_data/cv.yml` and the layout `_layouts/cv.html` are untouched.
- To bring it back, undo these three (each is marked "hidden for now"):
  1. `_pages/cv.md`: delete the `published: false` line.
  2. `_pages/about.md`: uncomment the two "CV" lines under `links:`.
  3. `_layouts/base.html`: remove the `{% comment %} CV hidden for now` and
     `{% endcomment %}` lines around the CV nav link.

### Papers hidden for now
- PINeCONes preprint is commented out in `_data/papers.yml` (marked "Hidden for now");
  uncomment the block to show it again. A talk with the same title is still in `_data/cv.yml`.

### Published
- Site went live at https://maricela.best on 2026-12-17. Publishing is `git add -A`,
  `git commit -m "..."`, `git push`; the `jekyll.yml` workflow builds and deploys in a minute or two.
- Pages source (repo Settings → Pages → Build and deployment) was switched from
  "Deploy from a branch" to "GitHub Actions". Before that, every push also ran GitHub's
  built-in builder, which failed on the theme's stylesheets ("pages build and deployment").
- Tab icon: David Hilbert's face (the 1912 portrait from his Wikipedia article, public domain,
  https://commons.wikimedia.org/wiki/File:Hilbert.jpg), cropped to a rounded square. Files:
  `images/favicon-*.png`, `favicon.ico`, `apple-touch-icon-180x180.png`. It replaced the template's
  graduation cap; the old `favicon.svg` was removed. A cube icon seen in one browser was a cached
  Squarespace placeholder icon (the domain is registered there), not the site.

### Open items
- Bring the CV page back when ready (see "CV hidden for now" above).
- Confirm: postdoc start year (2026), end year of the two UBC awards (shown as "from 2019").
- Add: Google Scholar link, a sentence on current CRESCENT work, an up-to-date CV PDF
  (place at `files/cv.pdf` and uncomment `pdf:` in `_pages/cv.md`).
- Confirm after the next push that only one build runs (no failed "pages build and deployment").
