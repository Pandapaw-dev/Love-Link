# Love-Link

> A private relationship app designed for two.

Love-Link is a full-stack couples application built to give partners a private space to stay connected, communicate, and share moments together.

## 📱 Screenshots

| Authentication Page| Home | Messages | Check-ins |
|---|---|---|---|
|<img width="1101" height="802" alt="image" src="https://github.com/user-attachments/assets/e6014c05-7738-4651-9c48-27eec3610fae" />  <img width="1116" height="891" alt="image" src="https://github.com/user-attachments/assets/8b447a3c-037f-447c-b2df-255beec92366" />
)| <img width="1122" height="896" alt="image" src="https://github.com/user-attachments/assets/6e4faca2-3390-42c5-80cf-7884dadf2308" />  <img width="1119" height="900" alt="image" src="https://github.com/user-attachments/assets/ebeca691-a17b-42ef-8460-782f0de9b028" />

 | <img width="1119" height="892" alt="image" src="https://github.com/user-attachments/assets/fe650c57-ae72-49ca-b0ab-b5fe9ccb50e9" />  <img width="1115" height="894" alt="image" src="https://github.com/user-attachments/assets/edb4185d-5f06-4d1a-ad1b-58dfb8beba31" />

 | <img width="1111" height="891" alt="image" src="https://github.com/user-attachments/assets/97dd550f-aca4-44c2-aede-46f9286e0a3b" />
 |

| Memories | Profile | Timeline |
|---|---|---|
| ![Memories](...) | ![Profile](...) | ![Timeline](...) |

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
