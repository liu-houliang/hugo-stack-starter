# Hugo Theme Stack Starter

**中文** | [English](README.en.md)

一个基于 [Hugo Theme Stack v4](https://github.com/CaiJimmy/hugo-theme-stack) 的**开箱即用博客模板**，在原主题基础上做了一系列美化和功能增强。

> 📢 本项目已设置为 **GitHub Template**，点击右上角 **"Use this template"** 即可一键创建你自己的博客仓库，无需 Fork。
> 
> 🌐 **在线预览 (Live Demo)**: [https://liu-houliang.github.io/hugo-stack-starter/](https://liu-houliang.github.io/hugo-stack-starter/)

---

## ✨ 特性

| 功能 | 说明 |
|------|------|
| 🎨 **精致配色** | 深蓝 + 暖米白配色系统，亮色/暗色双模式 |
| 💻 **Mac 风格代码块** | macOS 三色圆点顶栏，悬浮复制按钮，自动折叠长代码 |
| 📐 **首页双栏网格** | PC 端两列卡片式文章列表，附封面图和 hover 动画 |
| 📱 **移动端导航** | 全新顶部导航栏，含明暗切换、语言切换、汉堡菜单 |
| 📊 **Stats 统计页** | GitHub 热力图 + 分类/标签分布 + 写作习惯分析 |
| 🕐 **运行时长** | Footer 显示博客运行天数，点击跳转统计页 |
| 🌐 **中英双语** | 默认发布中文，可开启英文版；演示站展示双语 |
| 💬 **Waline 评论** | 内置 Waline 评论集成，含阅读量统计 |
| 🚀 **一键部署** | GitHub Actions 自动构建并部署到 GitHub Pages |
| 🧩 **自定义 Shortcodes** | 时间线（Timeline）、标题分割线（Title） |

---

## 🚀 快速开始

### 在 GitHub 上建站

1. 点击 **Use this template → Create a new repository**，创建公开仓库。
2. 在新仓库的 **Settings → Pages → Source** 选择 **GitHub Actions**。
3. 按下表修改网址和站名，把修改提交到 `main` 或 `master`。在 **Actions → Build and deploy** 查看部署结果，打开部署链接。

## ⚙️ 改成自己的博客

配置文件均在 `config/_default/`，资源和文章路径从仓库根目录算起。

| 想改什么 | 改哪里 |
|---|---|
| 博客网址 | `config.toml` 的 `baseurl`。项目站用 `https://用户名.github.io/仓库名/`，个人主页仓库用 `https://用户名.github.io/` |
| 中文站名 | `languages.toml` 的 `[zh].title` |
| 签名和头像 | 在 `params.zh.toml` 的 `[sidebar]` 改 `subtitle`。直接替换 `assets/img/avatar.jpg` 即可换头像 |
| GitHub 链接 | 在 `menu.zh.toml` 中改 GitHub 菜单项的 `url`，在 `content/about/index.zh.md` 中改 GitHub 卡片的 `website` |
| 建站日期 | `params.toml` 的 `[footer].launchDate` 控制运行时长，`since` 是版权起始年份 |

新站默认关闭评论和阅读量。需要时，在 `params.toml` 填入自己的 `comments.waline.serverURL`，再将 `comments.enabled` 设为 `true`。仅使用评论时，把 `comments.waline.pageview` 设为 `false`。[Waline 配置教程](content/post/waline-setup/index.zh.md)

## 📝 发布第一篇文章

### 直接在 GitHub 写

在仓库首页选 **Add file → Create new file**，文件名填 `content/post/my-first-post/index.zh.md`。复制下面的内容，换上自己的标题、正文和当天日期，然后点 **Commit changes** 提交到部署分支。Actions 部署成功后，打开中文首页查看文章。

```markdown
---
title: "我的第一篇文章"
date: 2026-01-01
draft: false
---

今天，博客开张了。
```

### 在本地写和预览

安装与自动部署相同的工具，并把可执行文件加入 PATH：Hugo Extended [0.157.0](https://github.com/gohugoio/hugo/releases/tag/v0.157.0)、Go [1.25.5](https://go.dev/dl/#go1.25.5)。

```sh
hugo version
go version
```

将自己创建的仓库克隆到本地，在仓库根目录执行：

```sh
hugo new content post/my-first-post/index.zh.md
hugo server -D
```

编辑 `content/post/my-first-post/index.zh.md`，在终端显示的网址预览。新文章默认是草稿，`-D` 会显示草稿。准备发布时改成 `draft: false`，确认日期不晚于今天，提交并推送到部署分支。

---

## 📂 目录结构

```
hugo-stack-starter/
├── .github/workflows/deploy.yml   # GitHub Actions 自动部署
├── assets/
│   └── scss/
│       ├── custom.scss            # 颜色变量、全局样式
│       └── partials/custom-components/
│           ├── _code.scss         # 代码块样式
│           ├── _footer.scss       # Footer 运行时长
│           ├── _homepage-grid.scss # 首页网格布局
│           ├── _mobile-menu.scss  # 移动端导航
│           ├── _timeline.scss     # 时间线 Shortcode
│           └── _title.scss        # 标题分割线 Shortcode
├── config/_default/               # 所有配置文件
├── content/
│   ├── post/                      # 博客文章
│   ├── archives/                  # 归档页
│   ├── search/                    # 搜索页
│   └── stats/                     # 统计页
├── layouts/
│   ├── _default/stats.html        # Stats 统计页布局
│   ├── _partials/
│   │   ├── footer/footer.html     # 运行时长 Footer
│   │   └── sidebar/left.html      # 侧边栏（含移动端导航）
│   └── shortcodes/                # 自定义 Shortcodes
└── i18n/                          # 中英文翻译
```

---

## 开启英文版

在 `config/_default/languages.toml` 的 `[en]` 下将 `disabled = true` 改为 `disabled = false`。重启本地预览或重新部署后，英文首页出现在 `/en/`，导航会显示语言切换。中文首页仍在站点根路径。

英文站名在同一块的 `title`。英文签名与菜单分别在 `params.en.toml` 和 `menu.en.toml`，关于页在 `content/about/index.en.md`。给文章添加译文时，在原来的 `index.zh.md` 旁新建 `index.en.md`。仓库已保留英文示例。

### 已有双语站如何升级

直接合并新默认值会让下次构建跳过英文页面。**先在升级分支把上面的开关设为 `false`，再合并到部署分支**，即可保留原有英文网址和语言菜单。已有自建 Waline 的站点也应在同一次合并中保留自己的 `serverURL`、`comments.enabled` 和 `pageview` 设置。

使用本仓库 Pages 工作流的用户也可以在合并前打开 **Settings → Secrets and variables → Actions → Variables**，添加仓库变量 `BLOG_ENABLE_ENGLISH`，值为 `true`。它从第一次升级部署起就会启用英文，持续到删除该变量。本地预览仍以文件中的设置为准。

---

## 📖 文章导读

博客内置了以下教程文章（按重要性排序）：

1. **快速开始** — Template 部署 + 基础配置
2. **主题美化介绍** — 详解所有改动
3. **配置 Waline 评论** — 评论系统接入
4. **开始写博客** — Markdown 语法 + 多语言写作
5. **样式自定义指南** — 颜色、字体、布局定制
6. **Shortcodes 使用指南** — 时间线、标题分割线实战

---

## 🙏 致谢

- 主题基于 [Hugo Theme Stack](https://github.com/CaiJimmy/hugo-theme-stack) by [@CaiJimmy](https://github.com/CaiJimmy)
- 评论系统 [Waline](https://waline.js.org/)
- 静态站点生成器 [Hugo](https://gohugo.io/)

---

## 📄 许可证

本项目采用 [GPL-3.0](LICENSE) 许可证。
