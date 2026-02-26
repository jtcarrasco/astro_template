# astro_template

Astro blog template with content collections.

## Stack

- Astro v5, TypeScript (strict)
- Content Collections for blog posts
- Node 22+, npm

## Commands

```bash
npm run dev       # Dev server at http://localhost:4321
npm run build     # Build to dist/
npm run preview   # Preview production build
```

## Structure

- `src/content/blog/` — Markdown blog posts (add .md files here)
- `src/pages/` — File-based routes
- `src/layouts/` — Shared layout components
- `src/components/` — Reusable Astro/JS components
- `public/` — Static assets

## Adding a Blog Post

Create `src/content/blog/my-post.md`:

```md
---
title: 'My Post'
description: 'A short description'
pubDate: 'Jan 01 2025'
heroImage: '/blog-placeholder-1.jpg'
---
Post content here.
```
