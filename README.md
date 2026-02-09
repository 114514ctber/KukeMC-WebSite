# KukeMC Website

![KukeMC Logo](https://m.ccw.site/gandi_application/user_assets/2a6bb37880317d2bb5525ab560618e04.png)

> **The official portal for KukeMC Minecraft Server, connecting players and the server.**

[English](README.md) | [简体中文](README_CN.md)

[![Next.js](https://img.shields.io/badge/Next.js-16.1-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.1-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

---

## 📖 Introduction

**KukeMC Website** is the official frontend project for the KukeMC Minecraft Server. It serves not only as an information platform but also as a feature-rich community hub. Through deep integration with the backend API, the website provides comprehensive services ranging from player data queries and server status monitoring to community interactions and consensus management.

This project is built with the latest **Next.js 16 (App Router)** architecture, combined with **Tailwind CSS 4** and **Framer Motion**, dedicated to providing players with a smooth, modern, and responsive user experience.

---

## ✨ Features

### 🌐 Community Hub
- **Activity Plaza**: Players can post updates, share game screenshots, and interact via likes and comments.
- **News & Announcements**: Timely updates on server changes, event notifications, and maintenance schedules.
- **Consensus System**: A democratic proposal management system where players can initiate proposals and vote to decide the server's development direction.
- **Message Board**: An open space for communication among players.

### 📊 Game Data Visualization
- **Player Profile**: Displays player information, skin previews, game statistics, and achievement levels.
- **Leaderboard**: Multi-dimensional player data rankings to inspire healthy competition.
- **Ban List**: Public display of violation records to maintain a fair gaming environment.
- **KitBattle**: Dedicated data display and rankings for the KitBattle game mode.

### 🛠️ Utilities & Services
- **Server Monitor**: Real-time display of online player count, TPS status, and historical trends.
- **Skin Management**: Convenient skin upload and preview functionality.
- **Ticket System**: A dedicated channel for players to report issues and seek help.
- **Account Verification**: Verification service to bind game accounts with website accounts.

---

## 🏗️ Tech Stack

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

## 🚀 Getting Started

### Prerequisites
- **Node.js**: >= 18.17.0 (LTS recommended)
- **Package Manager**: npm, yarn, pnpm, or bun

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd KukeMC-Website/KukeMC-WebSite
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

4. **Build for production**
   ```bash
   npm run build
   npm start
   ```

### ⚠️ Notes

- **API Connection**: This project relies on a backend API service. The default Base URL is `https://api.kuke.ink/`.
- **Local Development**: Due to backend API authentication and CORS restrictions, some features involving user data may not work fully in a local environment. It is recommended to focus on UI/UX development and static page debugging locally.
- **Deployment**: We recommend deploying on Vercel or using traditional Node.js hosting (PM2).

---

## 📂 Project Structure

```
KukeMC-WebSite/
├── public/              # Static assets (images, icons, etc.)
├── src/
│   ├── app/             # Next.js App Router pages & routes
│   ├── components/      # React components
│   │   ├── next/        # Business-specific components
│   │   └── ui/          # Generic UI components
│   ├── context/         # React Context (Auth, Theme, etc.)
│   ├── services/        # API service wrappers
│   ├── types/           # TypeScript type definitions
│   └── utils/           # Utility functions
├── next.config.mjs      # Next.js configuration
├── tailwind.config.js   # Tailwind CSS configuration
└── package.json         # Project dependencies & scripts
```

---

## 🤝 Contributing

We appreciate all developers who contribute to KukeMC!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the [MIT License](LICENSE).

---

## 🔗 Links

- **Official Website**: [https://kuke.ink](https://kuke.ink)
- **Documentation**: [Yuque Docs](https://www.yuque.com/0ctber/kukemc-server/)
- **Server Status**: [Status Page](https://status.kuke.ink)
