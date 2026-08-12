# Love-Link

> A private relationship app designed for two.

Love-Link is a full-stack couples application built to give partners a private space to stay connected, communicate, and share moments together.

## 📱 Screenshots

| Authentication Page| Home | Messages | Check-ins |
|---|---|---|---|
|<img width="1101" height="802" alt="image" src="https://github.com/user-attachments/assets/e6014c05-7738-4651-9c48-27eec3610fae" /> 
|<img width="1116" height="891" alt="image" src="https://github.com/user-attachments/assets/8b447a3c-037f-447c-b2df-255beec92366" />
|<img width="1119" height="892" alt="image" src="https://github.com/user-attachments/assets/fe650c57-ae72-49ca-b0ab-b5fe9ccb50e9" />
|<img width="1111" height="891" alt="image" src="https://github.com/user-attachments/assets/97dd550f-aca4-44c2-aede-46f9286e0a3b" />

| Memories | Profile | Timeline |
|---|---|---|
| <img width="1111" height="893" alt="image" src="https://github.com/user-attachments/assets/f8691e61-97b8-419a-bf95-e21c9abdbe9b" />
 | <img width="1115" height="890" alt="image" src="https://github.com/user-attachments/assets/4755f1f9-0a24-4c3c-9028-b3af7a3ce6b9" />
 | <img width="487" height="894" alt="image" src="https://github.com/user-attachments/assets/81bc3a37-c864-4239-92b6-1e3ec922c3c0" />
 |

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
