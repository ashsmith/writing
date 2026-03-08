# ashsmith.io

Personal blog. Built with Astro 5, Tailwind CSS v4, deployed to Cloudflare Workers.

## Stack

- [Astro 5](https://astro.build) — static site generation
- [Tailwind CSS v4](https://tailwindcss.com) — styling
- [MDX](https://mdxjs.com) — blog posts
- [Cloudflare Workers](https://workers.cloudflare.com) — hosting via static asset serving

## Development

```bash
bun install
bun run dev
```

## Writing a Post

Add a `.md` or `.mdx` file to `src/content/blog/`:

```md
---
title: "Post title"
description: "Short description"
pubDate: 2026-03-08
tags: ["tag"]
draft: false
---

Content here.
```

Set `draft: true` to exclude a post from the build.

## Deployment

```bash
bun run deploy
```

Builds to `dist/` and deploys to Cloudflare Workers. The custom domain `ashsmith.io` is configured in `wrangler.toml`.
