# Underworld: Visco’s Website

A necromancer-themed site built with [Hugo](https://gohugo.io/) and [Blowfish](https://blowfish.page/), hosted on Cloudflare Workers.

**Live site:** https://website.viscosinfocard.workers.dev/

## Features

- Custom ash and navy color scheme, animated fog and frosted glass panels
- Social links under the headline
- Latest Videos page with a self-updating YouTube uploads player
- Recent posts on the homepage

## File structure

```
Viscos-Website/
├── LICENSE
├── README.md
└── website-hugo-blowfish/
    ├── hugo.toml                  # Site settings, social links, menu
    ├── go.mod                     # Blowfish theme module
    ├── wrangler.jsonc             # Cloudflare settings
    ├── assets/
    │   ├── css/
    │   │   ├── custom.css         # Fog, glass, labels, top-left name
    │   │   └── schemes/
    │   │       └── necromancer.css  # Theme colors
    │   └── images/
    │       └── author.png
    ├── content/
    │   ├── _index.md              # Homepage
    │   ├── latest-videos.md       # Latest Videos page
    │   ├── about/
    │   │   └── index.md
    │   └── posts/
    │       └── my-first-post/
    │           └── index.md
    ├── layouts/
    │   ├── _default/_markup/
    │   │   └── render-link.html   # How links are drawn
    │   ├── partials/
    │   │   └── author.html        # Custom author box
    │   └── shortcodes/
    │       └── uploads.html       # YouTube player
    └── static/
        └── images/
            └── author.png
```

## Where to change things

All paths are inside `website-hugo-blowfish/`.

| What | File |
| --- | --- |
| Browser tab title, headline, social links, menu | `hugo.toml` |
| Fog, glass, icon labels, top-left name | `assets/css/custom.css` |
| Background and theme colors | `assets/css/schemes/necromancer.css` |
| Latest Videos page | `content/latest-videos.md` |
| Video player | `layouts/shortcodes/uploads.html` |
| About page | `content/about/index.md` |

## How to add a new post (the easy way)

Got a new video to show off? You don’t need to know how to code. You’re just making one file, filling in the blanks and saving it.

### Step 1: Make a new file

1. Open this repository on GitHub.
2. Click **Add file**, then **Create new file**.
3. In the filename box at the top, type:

   ```
   website-hugo-blowfish/content/posts/my-new-video/index.md
   ```

Swap `my-new-video` for a short name, like `lost-my-hardcore-world`. Use small letters, with dashes instead of spaces. **Every post needs its own name.** Leave `index.md` as it is.

### Step 2: Copy and paste this

Paste it into the big empty box:

```markdown
---
title: "Type your title here"
date: 2027-01-01T12:00:00+08:00
draft: false
description: "One sentence about this post."
tags: ["minecraft"]
---

Hey everyone! Write whatever you want to say here.

{{< youtube q8rEbbHeMXw >}}

Thanks for watching!
```

### Step 3: Make it yours

- **Title:** replace the words inside the quotes.
- **Date:** use today’s date, written as year, month, day. Keep the time in the past, or your post will stay hidden. `+08:00` means Philippine time.
- **Description:** describe the post in one sentence.
- **Your message:** write it like you’re talking to your viewers.
- **Video:** replace `q8rEbbHeMXw` with your video’s ID.

**What’s a video ID?** It’s the jumble of letters and numbers in your video’s link:

```
https://www.youtube.com/watch?v=q8rEbbHeMXw
                                ^^^^^^^^^^^ this part
```

For Shorts, it’s the part after `/shorts/`.

Don’t delete the two `---` lines. The website needs them.

### Step 4: Save it

Click the green **Commit changes...** button, then **Commit changes** in the box that pops up.

Give it a few minutes, open your website and press **Ctrl + F5**. Your new post should be there. 🎉

### Want a thumbnail?

1. Name your picture `feature.png` (or `feature.jpg` if it’s a JPG).
2. Open your new post’s folder on GitHub.
3. Click **Add file → Upload files**, drop the picture in and commit.

### Uh oh, it’s not showing up

Don’t panic. Check these:

- Does it say `draft: false`?
- Is the date and time in the past? If you just fixed it, commit again.
- Is the file called exactly `index.md`?
- Is it inside its own folder in `content/posts/`?
- Did the build fail in Cloudflare? The log usually says which file has the problem.

## Deploying with Cloudflare

Every commit to `main` builds and deploys automatically.

| Setting | Value |
| --- | --- |
| Root directory | `website-hugo-blowfish` |
| Build command | `hugo` |
| Deploy command | `npx wrangler deploy` |
| Variable | `HUGO_VERSION=0.165.0` |

## Run it on a Windows PC

1. In PowerShell, install the tools:

   ```powershell
   winget install Hugo.Hugo.Extended
   winget install GoLang.Go
   winget install Git.Git
   ```

2. Close and reopen PowerShell, then run:

   ```powershell
   git clone https://github.com/viscowastaken/Viscos-Website.git
   cd Viscos-Website/website-hugo-blowfish
   hugo server
   ```

3. Open http://localhost:1313. Press `Ctrl + C` to stop.

This preview is only visible on your own PC.

## Host it on an Ubuntu server

You need an Intel/AMD server, a domain pointing to its IP address, and ports 80 and 443 open.

1. Install the tools:

   ```bash
   sudo apt update && sudo apt install -y git caddy
   sudo snap install go --classic
   wget https://github.com/gohugoio/hugo/releases/download/v0.165.0/hugo_extended_0.165.0_linux-amd64.deb
   sudo apt install -y ./hugo_extended_0.165.0_linux-amd64.deb
   ```

2. Build the site, replacing `yourdomain.com`:

   ```bash
   git clone https://github.com/viscowastaken/Viscos-Website.git
   cd Viscos-Website/website-hugo-blowfish
   hugo --baseURL "https://yourdomain.com/"
   sudo mkdir -p /var/www/visco
   sudo cp -r public/. /var/www/visco/
   ```

3. Replace the contents of `/etc/caddy/Caddyfile` with:

   ```
   yourdomain.com {
       root * /var/www/visco
       file_server
   }
   ```

4. Run `sudo systemctl reload caddy`. Caddy sets up HTTPS.

To update later, run this from the `website-hugo-blowfish` folder:

```bash
git pull && hugo --cleanDestinationDir --baseURL "https://yourdomain.com/" && sudo cp -r public/. /var/www/visco/
```

## License

Code is licensed under the MIT License (see `LICENSE`). All videos, images and other content are © viscowastaken and may not be used without permission.
