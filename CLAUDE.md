# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal academic homepage (zuhdifikri.my.id) built with **Hexo 8** and a custom theme, `themes/clean`. There is no test suite or linter. The separate blog lives at `blog.zuhdifikri.my.id`, which is excluded from `external_link` so it doesn't open in a new tab.

## Commands

```sh
npm install
npm run server   # hexo server, local preview at http://localhost:4000
npm run build    # hexo generate, writes to public/
npm run clean    # hexo clean (clears db.json + public/); run this when template/data changes don't show up
npm run deploy   # hexo deploy, pushes public/ to the gh-pages branch of github.com/ikkifik/blogx
```

`source/CNAME` carries the custom domain into the gh-pages output.

## Architecture

The site is data-driven: page content is mostly YAML, and EJS layouts render it.

- **Pages** (`source/<name>/index.md`) are nearly empty. Their front matter's `layout:` picks a template in `themes/clean/layout/` (`index`, `projects`, or the default `page`). The home page (`source/index.md`) is the exception: it holds its own HTML body, which `index.ejs` outputs through `page.content`. The home page links Blog, Recipes and Projects. The `contact` page is still built but not linked, since the navbar is commented out in `layout.ejs`.
- **Home sections** (`source/_sections/*.md`) are pulled into the home page with `{% include_md _sections/<file>.md %}` (`scripts/include_md.js`). They read data with the Nunjucks global `data('file.key')` (`scripts/data-tag.js`), e.g. `{% for item in data('contacts.contacts') %}`. Keep each `<section>` free of blank lines, or Markdown turns the indented lines after a blank line into a code block.
- **Data** (`source/_data/*.yml`) is exposed to templates as `site.data.<file>`:
  - `contacts.yml` → `_sections/contacts.md`
  - `achievements.yml` and `publications.yml` → `_sections/achievements.md`. Only `publications.conferences` and `publications.journal` are rendered; `books` exists in the data but isn't shown.
  - `portal.yml` (language-learning links) isn't used by any template yet. A "Portal" link is still an open TODO in the README.
  So to change listed content, edit the YAML, not the templates.
- **Blog / Recipes / Projects**: all posts are standard Hexo posts in `source/_posts/*.md`. No custom script is involved, and the user wants it kept that way. A post's `categories:` (`blog`, `recipes` or `projects`) sets its URL via `permalink: :category/:title/` and picks its list. `source/blog/index.md` and `source/recipes/index.md` both use `layout: blog` (`blog.ejs`) with a `category:` front-matter key that filters `site.posts`. `source/projects/index.md` uses `layout: projects` (`projects.ejs`), which renders the same category filter as a card grid. Project posts add optional front matter (`summary`, `repo`, `demo`, `kind`, `cover`; `tags` show as chips), documented at the top of `projects.ejs` and in the README. A project's body is the human story; technical details stay in the repo README. A card links to its page only if the body has text. Projects are meant to be plugged in and out per file: retire one with `published: false`. `scaffolds/project.md` backs `npx hexo new project "Name"`; Hexo strips YAML comments from scaffolds, so don't document fields there. Single posts render with `post.ejs`, which shows `repo`/`demo` buttons when set. `published: false` marks a draft: it's excluded from builds and shown with a "Draft" badge only with `--draft`. `scaffolds/post.md` makes new posts drafts. `source/_posts/template.md` is an example post that must stay `published: false`.
- **Shell**: `layout.ejs` wraps every page with the navbar partial, a `.container`, and a footer that contains a hardcoded "Last updated" date. Font Awesome comes from a CDN.
- **Navigation** comes from `nav` in `themes/clean/_config.yml`. `partial/navbar.ejs` marks the active link by comparing the nav URL's slug with `page.path`. Keep that in mind when adding pages or changing `permalink`/`relative_link` (`relative_link: true` in `_config.yml`).
- **Styles**: `themes/clean/source/css/style.css` only `@import`s the per-area files in `css/partial/`. `js/main.js` handles just the mobile nav toggle (`.nav-toggle` → `.nav-menu.open`).
- Markdown is rendered by `hexo-renderer-marked`. Don't switch back to `hexo-renderer-markdown-it`: every version of it depends on a vulnerable `markdown-it`, and it breaks when you override that to the patched 15.x.
