# My YouTube Website

The source code for my official website, built with [Hugo](https://gohugo.io/) and the [Blowfish](https://blowfish.page/) theme, deployed on Cloudflare Workers.

**Live site:** https://website.viscosinfocard.workers.dev](https://https.viscosinfocard.workers.dev/

## Project structure

```
website-hugo-blowfish/
├── content/           # Pages and posts (Markdown)
│   ├── about/         # About page
│   └── posts/         # Blog posts
├── hugo.toml          # Site configuration
├── go.mod             # Hugo Module definition (Blowfish theme)
└── wrangler.jsonc     # Cloudflare Workers config
```

## How it's deployed

Every push to `main` triggers an automatic build on Cloudflare:

1. Cloudflare installs Hugo (`HUGO_VERSION` = `0.165.0`)
2. Runs `hugo` → builds the site into `public/`
3. `npx wrangler deploy` uploads `public/` to Cloudflare Workers

### Cloudflare build settings

| Setting | Value |
| --- | --- |
| Build command | `hugo` |
| Deploy command | `npx wrangler deploy` |
| Root directory | `website-hugo-blowfish` |
| Env variable | `HUGO_VERSION=0.165.0` |

## Adding a post

Create a new folder inside `content/posts/` with an `index.md`:

```markdown
---
title: "My New Post"
date: 2026-12-31
draft: false
description: "A short summary."
tags: ["youtube"]
---

Your content here...
```

Commit and push — the site rebuilds automatically.

## Running locally

```bash
# Install Hugo Extended: https://gohugo.io/installation/
cd website-hugo-blowfish
hugo server -D
```

Then open http://localhost:1313

## License

Code is licensed under the MIT License (see `LICENSE`).
All videos, images, and other content are © viscowastaken and may not be used without permission.
