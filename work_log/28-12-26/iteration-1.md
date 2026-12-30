# Iteration 1 - 28-12-26

Branch: `28-12-26-iteration-1`

## Goal
Turn the blog into a portfolio: refresh content, review existing posts, redesign the site around projects.

## Plan
1. **Review posts**: run the editor persona over both posts and the About page, then apply approved fixes
2. **Refresh content**: homepage intro, About page, Resume (currently ends at May 2024)
3. **Redesign as portfolio**: projects showcase, stronger landing page, visual polish

## What Was Done

### Editor Review
- Ran `personas/editor.md` against both posts and `about.markdown`
- Annotated review at `work_log/28-12-26/editor-iteration-1.md`; source files untouched, pending approval
- Key findings: the internet post has 6 high-severity technical errors (SYN/ACK naming, TLS premaster-secret direction, API expansion, HTTP/HTTPS timing, why asymmetric+symmetric). The Go post needs code samples and takeaways. The About page has visible typos.

## Files Created
- `work_log/28-12-26/iteration-1.md` (this doc)
- `work_log/28-12-26/editor-iteration-1.md` (editor review)

### Posts archived (user decision)
- Both posts moved to `_archive/posts/`, their images to `_archive/images/`. Nothing deleted; Jekyll skips underscore folders.
- Homepage "Recent Posts" list and RSS feed are now empty until new posts land.

### Build hygiene
- `_config.yml`: excluded `_archive/`, `Gemfile`, `Gemfile.lock`, `Makefile`, `README.md` (the last four were being published to the live site)
- `CLAUDE.md`: corrected the `_site/` note (it is gitignored, not committed); documented `_archive/`

### Redesign mockups
- Three homepage directions on a Design canvas: https://claude.ai/artifact/2FFR5Q6GJKtuxLufZZtdUC
  - A: clean and minimal (white, black, signal red, Archivo, Raft-cluster drawing)
  - B: current coral palette, made more structured (illustrated map hero, colour project cards)
  - C: dark and dev-flavoured (terminal hero, mono accents)
- Bracketed placeholders mark facts still needed (role since May 2024, newer projects)

### Hosting discussion
- Decision: stay on GitHub Pages and add a GitHub Actions build. Logged as a task below; not started.

## Tasks

### [ ] Build the site with GitHub Actions (status: needs review before implementing)
Proposal, for review:
- Add `.github/workflows/pages.yml` using GitHub's official Jekyll-to-Pages actions (`actions/configure-pages`, `actions/jekyll-build-pages` or a Ruby/Bundler build, `actions/upload-pages-artifact`, `actions/deploy-pages`)
- Trigger on push to `main`, plus manual runs
- Switch the repo setting Pages → Source from "Deploy from a branch" to "GitHub Actions"
- Optional follow-up: replace the `github-pages` gem with plain current Jekyll and pick plugins freely

To decide in review:
- Keep the `github-pages` gem for now (lowest risk) or upgrade Jekyll at the same time?
- Should iteration branches get a build check on pull requests (build only, no deploy)?
- Custom domain: yes or no, and which?

### Front page
- Removed the "Hey, I'm Greeshma!" intro box from the homepage (`index.md`) and its now-unused `.intro-section` styles (`_sass/minima/custom-styles.scss`). Post excerpts stay on.
- Direction: keep the current Bold & Colorful look; the three canvas mockups were rejected as too generic.

### Refinement mockups (same canvas, "Refinements" page)
- Decided: keep the "Homepage with fixes" layout and colours. Homepage = one plain intro line + a "Posts" list (no separate Projects section; projects get linked from posts).
- 404: number in text colour (#2D2D2D) instead of coral; layout approved.
- Added mockups for an article page, résumé page and About page for review.
- **All page designs approved** (homepage, 404, article, résumé, About). Open: whether the résumé keeps a "Download PDF" option.
- Proposed extras shown in the mockups: current page underlined in the nav (coral), "← All posts" and previous/next links on articles, "Download PDF" on the résumé (needs a PDF file), a "Get in touch" list on About.


### Light mode only
- Removed the dark-mode toggle button (`_includes/header.html`), its script (`_layouts/base.html`) and the theme-restore script (`_includes/custom-head.html`, replaced with `<meta name="color-scheme" content="light">`)
- Removed all `data-theme` and toggle styles from `_sass/minima/custom-styles.scss`. The cream palette had only been applied through the `[data-theme="light"]` rule, so it now lives in a plain `:root` block (otherwise the site falls back to Minima's white)
- Removed the `prefers-color-scheme: dark` palette from `_sass/minima/skins/auto.scss`, so the site stays light even when the OS is in dark mode
- Dark colour variables (`$dm-*`) in `custom-variables.scss` are left in place but unused

### Approved designs built into the site
- **Colours:** links #C23A3A (hover #8E2A2A); tags tinted #FFE4DE with #8E2A2A text; footer text darkened (was light coral). All text passes WCAG AA.
- **Homepage** (`index.md`, `_layouts/home.html`): one plain intro line, "Posts" list as plain rows (title; date · reading time · tags). Excerpts off. Empty state "New posts are on the way." while there are no posts.
- **Article** (`_layouts/post.html`): "← All posts" link, 44px title, meta and tags, 680px reading column, styled code blocks (JetBrains Mono), previous/next links.
- **Shared includes:** `_includes/post-meta.html`, `_includes/post-tags.html`
- **Nav** (`_includes/header.html`): current page underlined in coral; order fixed with `header_pages` (About, Resume).
- **About** (`about.markdown`): typos fixed, "Get in touch" rows (email, GitHub, LinkedIn).
- **Résumé:** content moved to `_data/resume.yml` (wording unchanged); `resume.markdown` → `resume.html` template. No download button; print styles hide site chrome, add a print-only name/contact line, and lay out black on white (about 1.5 pages).
- **404** (`404.html`): restored as a real page (dark "404", short message, links home/About/Resume).
- **Styles:** `_sass/minima/custom-styles.scss` rewritten; `$code-font-family` and link colours updated in `custom-variables.scss`.
- Checked in headless Chrome at desktop and 390px width, and with print-to-PDF.
- **Footer social icons** (user feedback: looked old): replaced Minima's grey icons in square bordered boxes with inline 24px GitHub and LinkedIn logos in round 44px buttons using the tag tint (#FFE4DE / #8E2A2A), coral on hover, left-aligned. `_includes/social-item.html` now inlines the SVG instead of using the sprite.

### About page text removed
- Removed the About paragraphs at the user's request; they will write new text in the next commit. The page keeps its title and the "Get in touch" list.

### Homepage intro removed
- Removed the intro line from `index.md` at the user's request. The homepage now opens with the Posts list. The `.home-intro` style is kept for when new intro text is written.

### Site description
- `_config.yml` `description` changed to "Notes from a software engineer." (footer, meta description, link previews). Replaces the old dash-and-triad line the user found too generic.

## Open Questions
- Work and projects since May 2024
