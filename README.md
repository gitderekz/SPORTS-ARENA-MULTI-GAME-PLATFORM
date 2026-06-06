# SPORTS ARENA — Multi-Game Platform

A browser-based 3D multiplayer sports gaming platform built with React, Three.js, Node.js, and Socket.IO.

## Games

1. **Sepak Takraw** — 1v1, 2v2, 3v3 arcade takraw (playable MVP)
2. **Football Penalties** — Penalty shootout (Phase 5)
3. **Goal-to-Goal Challenge** — Fast 1v1 with oversized goals (Phase 6)

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| Frontend | React, Vite, Three.js, Zustand, React Router, Framer Motion |
| Backend | Node.js, Express, Socket.IO, JWT |
| Database | MySQL, Sequelize ORM |
| Physics | Rapier (planned), custom arcade physics (MVP) |

## Project Structure

```
sports-arena/
├── frontend/          # React + Three.js client
├── backend/           # Express API + Socket.IO server
├── docs/              # Planning documents (1-5 *.md files)
└── package.json       # Monorepo workspace root
```

## Quick Start

### Prerequisites

- Node.js 18+
- MySQL 8+ (optional — server runs without DB in guest mode)

### Install

```bash
npm install
cd backend && cp .env.example .env
# Edit backend/.env with your MySQL credentials
```

### Database Setup (optional)

```bash
npm run db:migrate
npm run db:seed
```

### Development

```bash
# Run both frontend and backend
npm run dev

# Or separately:
npm run dev:frontend   # http://localhost:5173
npm run dev:backend    # http://localhost:5000
```

### Play Locally

1. Open http://localhost:5173
2. Click **Play as Guest** or register an account
3. Go to **Games** → **Sepak Takraw** → **Play Local**
4. Controls:
   - **Player 1:** WASD, Space (jump), F (kick)
   - **Player 2:** Arrow keys, Enter (jump), Right Shift (kick)

## Development Phases

| Phase | Status | Description |
|-------|--------|-------------|
| 1 | ✅ Done | Project setup, auth, database, characters |
| 2 | ✅ Done | Three.js engine, Rapier physics, camera, animation |
| 3 | ✅ Done | Multiplayer, lobby, rooms |
| 4 | ✅ Done | Sepak Takraw (1v1/2v2/3v3, scoring, 21-point win) |
| 5 | ✅ Done | Football Penalties (5 rounds, power meter, GK dive) |
| 6 | ✅ Done | Goal-to-Goal Challenge (2x goals, timer, juggle bonus) |
| 7 | 🔄 Started | Leaderboard API + page; replays/store pending |
| 8 | ⏳ Pending | Optimization, testing, deployment |

## Architecture Principles

- **UniversalCharacter** — one character system for all games
- **UniversalBall** — configurable ball presets (football, takraw)
- **UniversalCameraSystem** — broadcast, third-person, dynamic modes
- **Shared multiplayer** — Socket.IO rooms work across all games

## API Endpoints

```
POST /api/auth/register
POST /api/auth/login
POST /api/auth/refresh
GET  /api/auth/me
GET  /api/characters
GET  /api/games
GET  /api/health
```

## License

Private project — all rights reserved.
