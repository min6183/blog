+++
date = '2026-12-08T15:23:42+08:00'
draft = false
title = '个人网站搭建-从零到本地预览'
tags = ['Hugo', '建站', '踩坑']
categories = ['学习笔记']
+++

## 为什么我要搭建个人网站-博客

不积跬步无以至千里，不积小流无以成江海。

个人网站就是一个计算机人的个人标签，记录自己的成长轨迹，展示自身的能力和价值。同时也方便面试推销自己。

## 技术选型

其实我都没有技术选型，通过 AI 直接使用 hugo，之前我都没听过。

但是 AI 推荐我使用，并且介绍了 hugo、hexo、jekyll、Astro 之间的区别。

这四个其实都是静态站点生成器（SSG）：输入 Markdown 文章，输出纯 HTML 网站。它们的区别主要在实现语言和构建速度：

- **Hugo**：Go 语言编写，构建速度最快，单个可执行文件零依赖
- **Hexo**：Node.js 编写，中文社区教程最多，主题花哨
- **Jekyll**：Ruby 编写，GitHub Pages 原生支持，但构建慢
- **Astro**：Node.js 编写，最现代，支持按需引入 React/Vue 组件，适合想学前端的人

而动态网站（如 WordPress、论坛）是另一个物种：每次访问时服务器实时执行代码、查数据库、拼页面。博客这种"读多写少"的内容站，用静态方案就是最优解。

## 搭建过程

### 3.1 安装 Hugo

winget 是什么：Windows 官方包管理器（Windows Package Manager），类似 Linux 的 apt、Mac 的 brew。用命令行搜索、安装、卸载软件，不用去官网下载安装包。

```bash
winget search hugo        # 搜索可用包
winget install Hugo.Hugo.Extended --source winget   # 安装（--source 跳过 msstore 的条款确认）
hugo version              # 验证安装
```

**踩坑 1：搜索结果排第一的是标准版**

`winget search hugo` 第一行是 `Hugo.Hugo`（标准版），很容易顺手装错。要认准 Id 列的 `Hugo.Hugo.Extended`。验证方法：`winget list hugo` 看 Id。

**踩坑 2：装完命令找不到（`'hugo' 不是内部或外部命令`）**

安装程序会把 hugo.exe 所在目录写入系统的 PATH 环境变量（操作系统查找可执行文件的目录清单），但已经打开的终端不会重新读取 PATH——必须关掉当前窗口、新开一个，命令才生效。

**踩坑 3：`hugo version` 输出没有 `+extended`**

按老教程的标准这算"装错了"，实际是新版 Hugo 已合并 Extended。用 `winget list hugo` 确认包名即可，最终以"主题能否编译"为准。

最终输出：

```text
hugo v0.171.1-006b48155af45ba70892ba22d798eb547f18e113 windows/amd64
```

### 3.2 创建站点骨架

```bash
d:
cd \DATA\learn
hugo new site blog
```

`hugo new site` 生成的目录结构，每个部分的作用：

```text
blog/
├── archetypes/       # 新文章的模板。hugo new posts/xxx.md 时自动套用的 Front Matter
├── content/          # ★ 你的所有文章（Markdown）都放这里
├── layouts/          # 自定义页面模板（覆盖主题的模板时才用）
├── static/           # 原样复制的静态文件：图片、favicon、CNAME 等
├── themes/           # 主题目录
├── hugo.toml         # ★ 站点配置文件
└── public/           # hugo 构建后的输出目录，自动生成，不用手动碰
```

Hugo 的渲染逻辑：content（内容）× themes（模板）→ public（成品网站）。

### 3.3 Git 初始化与主题挂载

```bash
cd blog
git init
git submodule add https://github.com/adityatelange/hugo-PaperMod themes/PaperMod
```

`git init`：把当前目录变成 Git 仓库，生成隐藏的 `.git/` 目录存放版本历史。

`git submodule`（子模块）——本关最重要的知识点：

主题不是你的代码，直接把主题文件复制进自己仓库有三个坏处：主题更新后无法跟进、仓库体积膨胀、版权归属混乱。Git 提供的解决方案就是 submodule：

- 你的仓库只记录一条引用："PaperMod 主题，来自这个 URL，锁定在这个 commit"
- 主题的真实代码存在原作者仓库，引用关系写在根目录的 `.gitmodules` 文件里
- 好处：`git submodule update --remote` 一条命令即可升级主题；别人 clone 你的仓库后也能按引用拉取主题

**踩坑 4：`warning: LF will be replaced by CRLF`**

这是警告不是错误，直接忽略。背景：Linux/macOS 文本文件用 LF（\n）换行，Windows 用 CRLF（\r\n）。Windows 上的 Git 默认开启 `core.autocrlf=true`：入库时转成 LF，检出到工作区时转成 CRLF。这条 warning 只是告诉你"我以后会帮你转换"，不影响任何功能。

### 3.4 接入主题与本地预览

编辑 `hugo.toml`，加入：

```toml
theme = "PaperMod"
```

注意拼写和大小写必须与 `themes/` 下的目录名完全一致，否则报 `module "PaperMod" not found`。

然后启动本地预览：

```bash
hugo server
# 浏览器打开 http://localhost:1313
```

验收：页面能打开、布局是 PaperMod 风格（此时无文章，内容为空属正常）。若报 SCSS 错误则说明 Hugo 版本有问题，回头排查。

## 下一步计划

1. **部署上线**：把博客推到 GitHub Pages，让全世界都能访问
2. **加评论系统**：giscus（基于 GitHub Discussions，免费、无需服务器）
3. **绑定自定义域名**（可选）
4. **以后想学后端时**：单独做一个动态网站项目（数据库 + 服务端），和这个博客并存——博客负责记录，动态项目负责练手
