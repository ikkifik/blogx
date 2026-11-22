# Personal page

Source of my personal homepage, [zuhdifikri.my.id](https://zuhdifikri.my.id). My blog is at [blog.zuhdifikri.my.id](http://blog.zuhdifikri.my.id).

I made this page with [Hexo](https://hexo.io/) as its backbone because I want to move (give up) from Ruby programming. Thus I am focusing myself to mastery Javascript.

## Getting started

Requires Node.js.

```sh
npm install
npm run server   # preview at http://localhost:4000
```

| Command          | Description                                      |
| ---------------- | ------------------------------------------------ |
| `npm run server` | Start the local dev server                       |
| `npm run build`  | Generate the static site into `public/`          |
| `npm run clean`  | Clear the cache and generated files              |
| `npm run deploy` | Deploy `public/` to the `gh-pages` branch        |

## Deploying

`deploy.sh` builds the site, pushes the source to `main`, and publishes the built site to the `gh-pages` branch, which GitHub Pages serves at the custom domain in `source/CNAME`. On Windows, run it from Git Bash.

```sh
./deploy.sh "update awards"   # commit all changes, push main, then publish
./deploy.sh                   # publish only (no uncommitted changes allowed)
```

What it does, in order:

1. Stops if you're not on `main`, or if there are uncommitted changes and no commit message was given.
2. Runs `npm install` if `node_modules/` is missing.
3. Runs `hexo clean` and `hexo generate`. If the build fails, nothing is committed or pushed.
4. Commits **all** changes (`git add -A`) with your message, then pushes to `origin/main`. Check `git status` first if there's anything you don't want committed.
5. Runs `hexo deploy`, which pushes `public/` to `gh-pages` using the same message (or a timestamp if none was given).

If you get "Permission denied", run `bash deploy.sh` instead, or make it executable with `chmod +x deploy.sh`.

## Editing content

Most content is stored as YAML in `source/_data/`:

- `projects.yml`: Projects page
- `contacts.yml`, `achievements.yml`, `publications.yml`: Contact and Achievements sections on the home page
- `portal.yml`: language-learning links (not shown yet)

The home page text is in `source/index.md`. It pulls in the sections in `source/_sections/` with `{% include_md %}`. The custom theme (layouts, CSS, JS) is in `themes/clean/`, and the navbar links are in `themes/clean/_config.yml`.

## Writing posts

Posts use Hexo's standard post system, with no custom scripts. Every post, whether a blog post or a recipe, is a Markdown file in `source/_posts/`. Its `categories:` decides which list it appears on and its URL.

```
scaffolds/
└── post.md              # what `hexo new` puts in a new post
source/
├── _posts/              # ALL posts live here
│   ├── template.md      # example post (never published), copy it to start
│   └── baito-jadi-murid.md
├── blog/
│   └── index.md         # list of blog posts      -> /blog/
└── recipes/
    └── index.md         # list of recipe posts    -> /recipes/
```

### Creating a post

```sh
npx hexo new "My post title"   # creates source/_posts/My-post-title.md as a draft
```

or copy `source/_posts/template.md`, which shows every field and the common Markdown syntax. A post's front matter looks like this:

```yaml
---
title: My post title
date: 2026-11-22 12:00:00
categories: blog          # blog or recipes
tags: [japan, baito]      # optional
published: false          # false = draft, true = live
---
```

- **`categories`** decides where the post goes. `blog` publishes it at `/blog/<file-name>/` and lists it on the Blog page. `recipes` publishes it at `/recipes/<file-name>/` and lists it on the Recipes page. This comes from `permalink: :category/:title/` in `_config.yml`.
- **Every post needs a category.** A post without one falls into `default_category` (`uncategorized`), is published at `/uncategorized/<file-name>/`, and doesn't appear on any list.
- **`date`** sorts the lists (newest first). Always set it. Without it, Hexo uses the file's creation time, which changes when the repo is cloned.
- **`tags`** are for topics within a section (for example "japan" and "tech" in the blog). They don't change the URL.
- The file name becomes the URL, so keep it short and lowercase (e.g. `nasi-goreng.md`).

### Draft and publish

The `published` flag in the front matter controls whether a post is live:

| `published:` | Normal build / deploy | Preview with drafts |
| ------------ | --------------------- | ------------------- |
| `false`      | Hidden: no page, not listed | Shown, with a "Draft" badge |
| `true`       | Live and listed       | Shown               |

New posts from `hexo new` start as drafts (`published: false`, set in `scaffolds/post.md`). To publish, change it to `published: true`, update `date:` to the publish date, and deploy.

To preview drafts locally:

```sh
npm run server -- --draft      # http://localhost:4000, drafts included
```

`npm run build` and `deploy.sh` never include drafts (`render_drafts: false` in `_config.yml`).

### Adding another section

To add a section besides Blog and Recipes, create `source/<name>/index.md`:

```yaml
---
title: Notes
layout: blog
category: notes
---
```

Then give posts `categories: notes`. Any text below the front matter appears above the list. Both list pages use `themes/clean/layout/blog.ejs`, and a single post uses `themes/clean/layout/post.ejs`.

## TODO
- [ ] Revisi "Project" page, bikin list sederhana aja, kasih sub-title as category: Github, Article, Learning Note, etc.
