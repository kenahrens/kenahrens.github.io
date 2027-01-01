# kahrens.com

Source for [kahrens.com](https://kahrens.com), my personal site and blog. Built with [Astro](https://astro.build), hosted on GitHub Pages.

## Develop

```bash
pnpm install
pnpm dev         # local dev server at http://localhost:4321
pnpm build       # production build to dist/
pnpm preview     # preview the production build
pnpm check       # Astro type check
pnpm lint        # ESLint
```

## Structure

- `src/pages/` — routes (`index`, `about`, `posts/`, `tags/`, `search`, `404`, `rss.xml`, `robots.txt`)
- `src/content/posts/` — blog posts in Markdown (see `src/content.config.ts` for frontmatter schema)
- `src/content/pages/` — standalone pages such as `about.md`
- `src/layouts/Layout.astro` — site shell, `src/layouts/PostLayout.astro` — post layout
- `src/styles/global.css` — all styles
- `astro-paper.config.ts` — site config (title, URLs, socials, features)
- `public/` — static assets and the `CNAME` for the custom domain

## Writing a post

Add a Markdown file under `src/content/posts/`:

```yaml
---
title: "Post title"
description: "One-line summary for SEO and listings."
pubDatetime: 2026-06-15T09:00:00Z
tags: ["tag1", "tag2"]
draft: true   # omit or set false to publish
---
```

Draft posts show in `pnpm dev` but are excluded from production builds.

## Deploy

Pushing to `master` triggers `.github/workflows/deploy.yml`, which builds the site
and deploys to GitHub Pages. Pages must be set to build from **GitHub Actions**
(Settings → Pages → Build and deployment → Source).
