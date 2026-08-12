# Love-Link

> A private relationship app designed for two.

Love-Link is a full-stack couples application built to give partners a private space to stay connected, communicate, and share moments together.

## ✨ Features

- 💕 Couple pairing with a unique pairing code
- 💬 Private messaging
- ❤️ Daily love check-ins
- 🔥 Check-in streak tracking
- 😊 Shared mood updates
- 📝 Daily message timeline
- 💭 "Miss You" notifications
- 🖼️ Shared memories
- 🔐 Secure authentication
- 🗄️ Persistent PostgreSQL data

## 🛠️ Tech Stack

**Mobile**
- React Native
- Expo
- Expo Router
- TypeScript

**Backend**
- Node.js
- Express
- TypeScript
- PostgreSQL
- Drizzle ORM

**Tooling**
- pnpm
- Git
- GitHub

## 📱 Screenshots

<!-- Add screenshots of the application here -->

## 🏗️ Architecture

Love-Link is organized as a monorepo containing the mobile client, backend API, database layer, and shared libraries.

```text
love-link/
├── love-link-mobile/     # React Native / Expo application
├── artifacts/
│   └── api-server/       # Backend API
├── lib/
│   └── db/               # Database layer
├── scripts/              # Project scripts
├── package.json
├── pnpm-workspace.yaml
└── README.md