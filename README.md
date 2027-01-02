# RSMP Portal

The website for Road SMP, a Minecraft lore SMP.

**Live site:** https://rsmp-portal.officialroadsmp.workers.dev/

**Updates:** [View the changelog](CHANGELOG.md)

## Built with
- [Hugo](https://gohugo.io/) 0.165.0 (extended)
- [Blowfish](https://blowfish.page/) theme v2.106.0
- Cloudflare Workers

## File structure
```
README.md
CHANGELOG.md
LICENSE
website-hugo-blowfish/
├── hugo.toml
├── go.mod
├── wrangler.jsonc
├── assets/
│   ├── css/
│   │   ├── custom.css
│   │   └── schemes/        road-smp.css, necromancer.css
│   └── images/             road-smp.png (placeholder background), author.png
├── content/
│   ├── _index.md
│   ├── about/index.md
│   ├── posts/my-first-post/index.md
│   └── Origins List page
├── layouts/
│   ├── _default/_markup/render-link.html
│   ├── partials/author.html
│   └── shortcodes/         (origin.html, origins-grid.html go here)
└── static/images/          (origin pictures go in origins/)
```

## How to edit
| To change | Edit |
|---|---|
| Browser tab title | `title` in `hugo.toml` |
| Top-left name | `--header-name` in `custom.css` |
| Homepage heading and subtitle | `name` and `headline` under `[params.author]` |
| Social links | `links` in `hugo.toml`, labels in `custom.css` |
| Menu | `[menu]` entries in `hugo.toml` |
| Background | Add the image to `assets/images/`, then set `homepageImage` in `hugo.toml` |
| Origin descriptions | The Origins List page in `content/` |

### Origins grid
1. Put `origin.html` and `origins-grid.html` in `layouts/shortcodes/`.
2. Add the grid styles to the end of `custom.css`.
3. Put square pictures in `static/images/origins/`, named like `human.png`.
4. Wrap each origin like this, inside `{{< origins-grid >}}` and `{{< /origins-grid >}}`:

```
{{< origin name="Human" image="images/origins/human.png" >}}
Description here.
{{< /origin >}}
```

## Deploying
Commit to `main` and Cloudflare builds the site.

Build settings: root directory `website-hugo-blowfish`, build command `hugo`, variable `HUGO_VERSION=0.165.0`.

## Run locally
Requires Hugo extended 0.165.0 and Go.

```
cd website-hugo-blowfish
hugo server
```

## Community
[Discord](https://discord.gg/b7Zd377UAr) · [YouTube](https://www.youtube.com/@OfficialRoadSMP) · [TikTok](https://www.tiktok.com/@official.roadsmp) · [X](https://x.com/officialroadsmp) · [Instagram](https://www.instagram.com/officialroadsmp/)

## License
See [LICENSE](LICENSE).
