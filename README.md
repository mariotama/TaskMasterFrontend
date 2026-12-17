# TaskMaster

Angular client for **TaskMaster**, a gamified to-do app: complete your daily tasks and missions to earn XP and coins, level up, unlock achievements and buy equipment that boosts your rewards.

Final project of my Web Application Development degree (DAW, 2025). The REST API lives in **[TaskMasterBackend](https://github.com/mariotama/TaskMasterBackend)**.

![Angular](https://img.shields.io/badge/Angular-19-DD0031?logo=angular) ![NgRx](https://img.shields.io/badge/NgRx-BA2BD2?logo=ngrx) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)

<!-- Add 2 or 3 screenshots here: dashboard, tasks and shop -->

## Features

- Register and login, with protected routes and JWT stored and sent automatically.
- **Dashboard** with level, XP progress bar and coins.
- **Tasks:** create, edit, complete and delete daily tasks and missions.
- **Shop:** buy equipment and equip it from your inventory.
- **Achievements** page with your progress.
- Level-up notifications.

## Architecture

```
src/app/
├── core/       auth (guard, token and auth services) and HTTP interceptors
│               (API base URL, JWT, error handling, response transform)
├── store/      NgRx state for authentication (actions, reducer, effects)
├── features/   auth · dashboard · tasks · shop · achievements (lazy-loaded routes)
└── shared/     models, services, validators and reusable components
```

## Run locally

Requirements: Node.js 20+ and the [backend](https://github.com/mariotama/TaskMasterBackend) running on port 3000.

1. Point `apiUrl` in `src/environments/environment.ts` to `http://localhost:3000/api/v1`.
2. Then:

```bash
npm install
npx ng serve
```

Open `http://localhost:4200`.

## Tests

```bash
npx ng test
```

## Status

The project was deployed on Railway for the degree presentation. The public demo is currently offline. Run it locally with the steps above.
