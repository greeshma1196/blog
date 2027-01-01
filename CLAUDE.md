# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal blog/portfolio site for Greeshma Mathew, built with Jekyll and hosted on GitHub Pages.

## Commands

- **Install dependencies:** `bundle install`
- **Run locally:** `bundle exec jekyll serve` (serves at http://localhost:4000)
- **Build site:** `bundle exec jekyll build` (output goes to `_site/`)

## Architecture

- **Theme:** Minima (via `github-pages` gem, v232)
- **Config:** `_config.yml` — site author, theme, and social links
- **Posts:** `_posts/` — Markdown files with `YYYY-MM-DD-title.md` naming convention
- **Pages:** `index.md` (homepage), `about.markdown`, `resume.html`, `404.html`
- **Résumé content:** `_data/resume.yml`, rendered by `resume.html` (edit the YAML, not the template). No PDF download: the page has print styles for Print → Save as PDF
- **Layouts:** `_layouts/` — `base.html`, `home.html`, `page.html`, `post.html`
- **Includes:** `_includes/` — partials for header, footer, head, social icons, plus `post-meta.html` and `post-tags.html` shared by the homepage list and articles
- **Styles:** `_sass/minima/` — SCSS files; `custom-styles.scss` and `custom-variables.scss` for overrides
- **Assets:** `assets/css/style.scss` is the main stylesheet entry point; put new post images under `assets/images/`
- **Design:** light mode only, cream background, coral (#FF6B6B) as the single accent; link colour #C23A3A. Keep text at WCAG AA contrast or better

## Work Log

- All iteration work is tracked under `work_log/`.
- Iterations are organized in date folders: `work_log/dd-mm-yy/iteration-N.md` (e.g., `work_log/06-03-26/iteration-1.md`).
- Log what was done in each iteration as you go.
- **Closing an iteration:** When the user says "lets close this iteration":
  1. Review the entire session and update the current iteration doc (`work_log/dd-mm-yy/iteration-N.md`) with all changes made.
  2. Create a git commit message summarizing the changes in 50 words or fewer.
- **Planning next iteration:** When the user says "lets plan for next iteration", create a new file under the current date folder: `work_log/dd-mm-yy/iteration-{N+1}.md`.
- **Branching:** Each iteration uses its own git branch named `dd-mm-yy-iteration-N` (e.g., `06-03-26-iteration-1`).

## Notes

- The `_site/` directory is local build output and is gitignored; GitHub Pages builds the site itself from the branch. Never edit it directly.
- Unpublished posts live in `_archive/posts/` (with their images in `_archive/images/`); Jekyll does not build underscore folders.
- The site uses the `github-pages` gem rather than standalone Jekyll, so available plugins and Jekyll version are constrained by GitHub Pages compatibility.
