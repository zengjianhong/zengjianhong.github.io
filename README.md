# Jianhong's Notes

基于 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 的极简双语博客，部署在 GitHub Pages：`https://zengjianhong.github.io/`

- **中英双语**：中文在根路径 `/`，英文在 `/en/`，导航栏可切换
- **暗色模式**：跟随系统 + 手动切换
- **全文搜索**：基于 Fuse.js 的本地搜索（无需后端）
- **评论**：Giscus（基于 GitHub Discussions）
- **RSS / Sitemap**：Hugo 原生
- **统计**：Google Analytics 4

---

## 1. 本地预览

前置：安装 **Hugo extended**（macOS）：

```bash
brew install hugo
hugo version   # 确认含 "+extended"
```

启动本地预览（含草稿）：

```bash
hugo server -D
# 打开 http://localhost:1313/
```

构建生产版本：

```bash
hugo --minify
# 输出在 ./public
```

## 2. 写文章

用模板新建（自动带 front matter）：

```bash
hugo new posts/my-post.md          # 中文（默认语言，根路径）
hugo new posts/my-post.en.md       # 英文版
```

双语文章用**相同 basename** + `translationKey` 互相关联：

```yaml
---
title: "我的文章"
date: 2026-08-08T10:00:00+08:00
draft: false
description: "一句话摘要，会显示在列表和 SEO"
tags: ["技术", "随笔"]
translationKey: "my-post"   # 中英两篇保持一致
---
```

- `draft: true` 的文章仅在 `hugo server -D` 中可见，构建生产时不发布
- `tags` 是唯一的分类维度（已去掉 categories，保持极简）

## 3. 配置 Giscus 评论

评论通过 `layouts/_partials/comments.html`（Giscus）实现。在填好配置前，文章底部不会显示评论区（无报错）。

1. 仓库 `zengjianhong/zengjianhong.github.io` 开启 **Settings → General → Features → Discussions**
2. 安装 [Giscus App](https://github.com/apps/giscus)，授权给该仓库
3. 打开 [giscus.app](https://giscus.app)，输入仓库，得到：
   - `data-repo-id`（一串 UUID）
   - `data-category-id`（一串 UUID）
4. 填入 `hugo.toml`：

   ```toml
   [params.giscus]
     repo = "zengjianhong/zengjianhong.github.io"
     repoID = "填上一步的 repo-id"
     category = "Announcements"
     categoryID = "填上一步的 category-id"
   ```

评论语言会跟随当前页面语言（中文页 `zh-CN`，英文页 `en`），主题跟随站点明暗切换。

## 4. 配置 Google Analytics 4

1. 在 [Google Analytics](https://analytics.google.com/) 创建 GA4 资源，拿到 `G-XXXXXXXXXX` 形式的衡量 ID
2. 填入 `hugo.toml`：

   ```toml
   [services.googleAnalytics]
     ID = "G-你的衡量ID"
   ```

脚本遵守 Do Not Track，ID 未填（仍是占位 `G-XXXXXXXXXX`）时不加载。

## 5. 部署到 GitHub Pages

仓库必须命名为 **`zengjianhong.github.io`**（用户站点，对应根域名）。

1. 在 GitHub 创建空仓库 `zengjianhong.github.io`（不要勾选初始化 README）
2. 推送代码：

   ```bash
   git remote add origin git@github.com:zengjianhong/zengjianhong.github.io.git
   git push -u origin main
   ```

3. 仓库 **Settings → Pages → Build and deployment → Source** 选 **GitHub Actions**
4. 推送后 `.github/workflows/hugo.yml` 自动构建并发布，1~2 分钟后访问 `https://zengjianhong.github.io/`

> 每次推送到 `main` 都会自动重新部署。

## 6. 目录结构

```
.
├── .github/workflows/hugo.yml   # 构建+部署
├── archetypes/default.md        # 新文章模板
├── assets/css/extended/custom.css  # 排版/配色微调
├── content/
│   ├── posts/                   # 文章（.md 中文 / .en.md 英文）
│   ├── about.md / about.en.md
│   ├── archives.md / archives.en.md
│   └── search.md / search.en.md
├── layouts/_partials/
│   ├── comments.html            # Giscus
│   └── google_analytics.html    # GA4
├── themes/PaperMod/             # 主题（git submodule）
└── hugo.toml                    # 主配置
```

## 7. 更新主题

PaperMod 作为 submodule 引入，更新到最新：

```bash
git submodule update --remote --merge themes/PaperMod
git add themes/PaperMod
git commit -m "chore: update PaperMod"
```

---

配置好后只需改 `hugo.toml` 里的两个 ID（Giscus `repoID`/`categoryID`、GA4 `ID`），其余开箱即用。
