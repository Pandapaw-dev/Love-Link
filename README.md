# Love-Link

> A private relationship app designed for two.

Love-Link is a full-stack couples application built to give partners a private space to stay connected, communicate, and share moments together.

## 📱 Screenshots

| Authentication | Home | Messages | Check-ins |
|---|---|---|---|
| ![Authentication](<img width="1119" height="896" alt="image" src="https://github.com/user-attachments/assets/449c4335-eccd-49b6-a47a-c5ce48e82b35" />
) | ![Home](<img width="1114" height="897" alt="image" src="https://github.com/user-attachments/assets/a8518f87-866f-4b59-b98e-3856213ad1ba" />
) | ![Messages](<img width="1110" height="901" alt="image" src="https://github.com/user-attachments/assets/3090c62d-75c8-4b68-9a74-a3975e966f81" />
) | ![Check-ins](<img width="403" height="393" alt="image" src="https://github.com/user-attachments/assets/8321ce4f-14b9-486e-9b03-4f5c15d2e470" />
) |

| Memories | Profile | Timeline |
|---|---|---|
| ![Memories](<img width="434" height="409" alt="image" src="https://github.com/user-attachments/assets/1f299afa-a9b0-4947-925a-8f302c75528c" />
) | ![Profile](<img width="1112" height="894" alt="image" src="https://github.com/user-attachments/assets/02143307-8ee9-43c7-864c-12ffef19fa72" />
) | ![Timeline](<img width="1125" height="894" alt="image" src="https://github.com/user-attachments/assets/dd1dd8f5-6cf5-4eb5-83d8-d3abb7bf421c" />
) |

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
