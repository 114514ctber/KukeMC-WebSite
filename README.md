# KukeMC Website (KukeMC 官网)

![KukeMC Logo](https://m.ccw.site/gandi_application/user_assets/2a6bb37880317d2bb5525ab560618e04.png)

> **KukeMC Minecraft 服务器的官方门户网站，连接玩家与服务器的桥梁。**

[![Next.js](https://img.shields.io/badge/Next.js-16.1-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.1-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

---

## 📖 项目简介 | Introduction

**KukeMC Website** 是 KukeMC Minecraft 服务器的官方前端项目。它不仅是一个信息展示平台，更是一个功能丰富的社区互动中心。通过与后端 API 的深度集成，网站提供了从玩家数据查询、服务器状态监控到社区动态互动、提案共识管理等全方位的服务。

本项目采用最新的 **Next.js 16 (App Router)** 架构，结合 **Tailwind CSS 4** 和 **Framer Motion**，致力于为玩家提供流畅、现代且响应式的用户体验。

---

## ✨ 核心特性 | Features

### 🌐 社区互动中心
- **动态广场 (Activity)**: 玩家可以发布动态、分享游戏截图，支持点赞和评论互动。
- **公告与新闻 (News)**: 及时发布服务器更新公告、活动通知和维护计划。
- **众议系统 (Consensus)**: 民主化的提案管理系统，玩家可以发起提案并参与投票，共同决定服务器发展方向。
- **留言板 (Messages)**: 开放的交流空间，促进玩家间的沟通。

### 📊 游戏数据可视化
- **玩家档案 (Profile)**: 展示玩家的个人信息、皮肤预览、游戏统计数据和成就等级。
- **排行榜 (Stats/Leaderboard)**: 多维度的玩家数据排行，激发良性竞争。
- **封禁列表 (Banlist)**: 公示违规处罚记录，维护公平公正的游戏环境。
- **职业战争 (KitBattle)**: 专属的游戏模式数据展示和排行。

### 🛠️ 实用工具与服务
- **服务器监控 (Monitor)**: 实时展示服务器在线人数、TPS 状态及历史趋势。
- **皮肤管理 (Skin)**: 方便的皮肤上传和预览功能。
- **工单系统 (Tickets)**: 玩家反馈问题和寻求帮助的专属通道。
- **账号验证 (Verification)**: 游戏账号与网站账号的绑定验证服务。

---

## 🏗️ 技术栈 | Tech Stack

### Core
- **Framework**: [Next.js 16](https://nextjs.org/) (App Router)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **UI Library**: [React 19](https://react.dev/)

### Styling & Animation
- **CSS Engine**: [Tailwind CSS 4](https://tailwindcss.com/)
- **Animation**: [Framer Motion](https://www.framer.com/motion/)
- **Icons**: [Lucide React](https://lucide.dev/)
- **Utils**: `clsx`, `tailwind-merge`

### Data & State
- **HTTP Client**: [Axios](https://axios-http.com/)
- **Date Handling**: [date-fns](https://date-fns.org/)

### Editor & Content
- **Rich Text Editor**: [Tiptap](https://tiptap.dev/) (Headless wrapper around ProseMirror)
- **Markdown**: `markdown-it`, `katex` (Math support)

---

## 🚀 快速开始 | Getting Started

### 环境要求 (Prerequisites)
- **Node.js**: >= 18.17.0 (推荐使用最新 LTS 版本)
- **Package Manager**: npm, yarn, pnpm, or bun

### 安装与运行 (Installation)

1. **克隆仓库**
   ```bash
   git clone <repository-url>
   cd KukeMC-Website/KukeMC-WebSite
   ```

2. **安装依赖**
   ```bash
   npm install
   # 或者
   yarn install
   # 或者
   pnpm install
   ```

3. **启动开发服务器**
   ```bash
   npm run dev
   ```
   访问 [http://localhost:3000](http://localhost:3000) 查看效果。

4. **构建生产版本**
   ```bash
   npm run build
   npm start
   ```

### ⚠️ 注意事项 (Notes)

- **API 连接**: 本项目依赖后端 API 服务。默认 Base URL 为 `https://api.kuke.ink/`。
- **本地开发**: 由于后端 API 鉴权和跨域限制，本地环境可能无法完整运行所有涉及用户数据的交互功能。建议主要进行 UI/UX 开发和静态页面调试。
- **部署**: 生产环境部署建议使用 Vercel 或传统的 Node.js 托管服务 (PM2)。

---

## 📂 目录结构 | Project Structure

```
KukeMC-WebSite/
├── public/              # 静态资源 (图片, 图标等)
├── src/
│   ├── app/             # Next.js App Router 页面及路由
│   ├── components/      # React 组件
│   │   ├── next/        # 业务相关组件
│   │   └── ui/          # 通用 UI 组件
│   ├── context/         # React Context (Auth, Theme, etc.)
│   ├── services/        # API 服务封装
│   ├── types/           # TypeScript 类型定义
│   └── utils/           # 工具函数
├── next.config.mjs      # Next.js 配置
├── tailwind.config.js   # Tailwind CSS 配置
└── package.json         # 项目依赖与脚本
```

---

## 🤝 贡献指南 | Contributing

我们要感谢所有为 KukeMC 做出贡献的开发者！

1. Fork 本仓库
2. 创建您的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启一个 Pull Request

---

## 📄 许可证 | License

本项目基于 [AGPL-3.0 license](LICENSE) 开源。

---

## 🔗 相关链接 | Links

- **官方网站**: [https://kuke.ink](https://kuke.ink)
- **文档中心**: [Yuque Docs](https://www.yuque.com/0ctber/kukemc-server/)
- **服务器状态**: [Status Page](https://status.kuke.ink)
