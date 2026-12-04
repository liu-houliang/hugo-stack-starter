# Hugo Theme Stack Starter

[中文](README.md) | **English**

A **ready-to-use blog template** based on [Hugo Theme Stack v4](https://github.com/CaiJimmy/hugo-theme-stack), with a series of visual enhancements and new features on top of the original theme.

> 📢 This project is a **GitHub Template**. Click **"Use this template"** in the top right to create your own blog repo instantly — no Fork needed.
> 
> 🌐 **Live Demo**: [https://liu-houliang.github.io/hugo-stack-starter/](https://liu-houliang.github.io/hugo-stack-starter/)

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🎨 **Refined Color System** | Deep blue + warm off-white palette, with light/dark mode |
| 💻 **Mac-style Code Blocks** | macOS traffic-light header, floating copy button, auto-collapse for long code |
| 📐 **Homepage Grid Layout** | Two-column card layout on desktop with cover images and hover animations |
| 📱 **Mobile Navigation** | Brand new top navigation bar with dark mode toggle, language switch, and hamburger menu |
| 📊 **Stats Dashboard** | GitHub-style heatmap + category/tag charts + writing habit analysis |
| 🕐 **Site Runtime** | Footer shows days since launch, clicking goes to the Stats page |
| 🌐 **Bilingual (zh/en)** | Chinese by default, with optional English and a bilingual live demo |
| 💬 **Waline Comments** | Integrated Waline comment system with pageview counting |
| 🚀 **One-click Deploy** | GitHub Actions auto-build and deploy to GitHub Pages |
| 🧩 **Custom Shortcodes** | Timeline and Title divider shortcodes |

---

## 🚀 Quick Start

### Set up on GitHub

1. Choose **Use this template → Create a new repository** and create a public repository.
2. In the new repo, open **Settings → Pages → Source** and select **GitHub Actions**.
3. Update the URL and site titles below and commit to `main` or `master`. Open **Actions → Build and deploy** to check the result and follow the deployment link.

## ⚙️ Make the blog yours

Configuration filenames below are relative to `config/_default/`. Content and asset paths start at the repository root.

| Setting | Where to edit |
|---|---|
| Blog address | Set `baseurl` in `config.toml` to `https://username.github.io/repo-name/` for a project site or `https://username.github.io/` for a user site |
| Site titles | Edit `title` under both `[en]` and `[zh]` in `languages.toml` |
| Tagline and avatar | Edit `sidebar.subtitle` in `params.en.toml` and `params.zh.toml`. Replace `assets/img/avatar.jpg` to update the shared avatar |
| GitHub links | Update the GitHub menu item's `url` in both `menu.*.toml` files and the GitHub card's `website` in both language files under `content/about/` |
| Launch date | In `params.toml`, set `footer.launchDate` for the site age and `footer.since` for the copyright year |

Comments and pageviews are off by default. To enable comments, set your own `comments.waline.serverURL` and turn on `comments.enabled` in `params.toml`. Set `comments.waline.pageview` to `false` for comments only. [Waline setup guide](content/post/waline-setup/index.en.md)

## 📝 Publish your first post

New sites publish Chinese by default. [Enable English](#enable-english) before following the English post examples below.

### Write on GitHub

From the repo root, choose **Add file → Create new file** and enter `content/post/my-first-post/index.en.md`. Paste the example below, use today’s date, and edit the title and body. Select **Commit changes** and commit to the deployment branch. After the workflow succeeds, open the English homepage to find your post.

```markdown
---
title: "My first post"
date: 2026-01-01
draft: false
---

Welcome to my blog.
```

### Write and preview locally

Install the versions used by the deployment workflow and add their executables to PATH: Hugo Extended [0.157.0](https://github.com/gohugoio/hugo/releases/tag/v0.157.0), Go [1.25.5](https://go.dev/dl/#go1.25.5).

```sh
hugo version
go version
```

Clone your new repository, then run these commands from its root:

```sh
hugo new content post/my-first-post/index.en.md
hugo server -D
```

Edit `content/post/my-first-post/index.en.md` and open the English homepage at the local address printed in the terminal. New posts start as drafts. The `-D` flag includes them in your preview. To publish, set `draft: false`, check that the date is today or earlier, then commit and push to the deployment branch.

---

## 📂 Project Structure

```
hugo-stack-starter/
├── .github/workflows/deploy.yml   # GitHub Actions auto-deploy
├── assets/
│   └── scss/
│       ├── custom.scss            # Color variables, global styles
│       └── partials/custom-components/
│           ├── _code.scss         # Code block styles
│           ├── _footer.scss       # Footer runtime display
│           ├── _homepage-grid.scss # Homepage grid layout
│           ├── _mobile-menu.scss  # Mobile navigation
│           ├── _timeline.scss     # Timeline shortcode styles
│           └── _title.scss        # Title divider shortcode styles
├── config/_default/               # All configuration files
├── content/
│   ├── post/                      # Blog posts
│   ├── archives/                  # Archive page
│   ├── search/                    # Search page
│   └── stats/                     # Stats dashboard page
├── layouts/
│   ├── _default/stats.html        # Stats page layout
│   ├── _partials/
│   │   ├── footer/footer.html     # Runtime footer
│   │   └── sidebar/left.html      # Sidebar with mobile nav
│   └── shortcodes/                # Custom shortcodes
└── i18n/                          # zh/en translations
```

---

## Enable English

In the existing `[en]` section of `config/_default/languages.toml`, change `disabled = true` to `disabled = false`. Restart your preview or redeploy. The English homepage at `/en/` and the language switcher will appear. The Chinese homepage stays at the site root. To translate a post, put `index.en.md` beside its `index.zh.md`. The English examples are already included.

### Upgrade an existing bilingual site

Merging the new default directly will omit English pages from the next build. Set `disabled = false` in your upgrade branch **before merging it into the deployment branch** to preserve existing English URLs. If you use your own Waline instance, retain your existing `serverURL`, `comments.enabled` and `pageview` values in the same merge.

For the included Pages workflow, you can also set the repository variable `BLOG_ENABLE_ENGLISH` to `true` under **Settings → Secrets and variables → Actions → Variables** before merging. This enables English starting with the first upgraded deployment and stays in effect until you remove the variable. Local previews still follow the file setting.

---

## 🙏 Credits

- Theme based on [Hugo Theme Stack](https://github.com/CaiJimmy/hugo-theme-stack) by [@CaiJimmy](https://github.com/CaiJimmy)
- Comment system: [Waline](https://waline.js.org/)
- Static site generator: [Hugo](https://gohugo.io/)

---

## 📄 License

This project is licensed under [GPL-3.0](LICENSE).
