# EduQuest

EduQuest is a learning platform that turns study into a game. Students sign in, pick a game, track their progress, and earn achievements and rewards. A parental dashboard lets families follow along.

## Features

- Account registration and sign-in with JWT-based authentication
- Game selection and per-student game progress saved to MongoDB
- Dashboard, progress tracking, achievements, challenges, and rewards
- Parent view for monitoring progress
- Profile editing and help/support pages

## Tech stack

- **Frontend:** React (Create React App), Tailwind CSS
- **Backend:** Node.js, Express, Mongoose
- **Database:** MongoDB
- **Auth:** JSON Web Tokens and HTTP-only cookies (bcryptjs for password hashing)

## Getting started

### Prerequisites

- Node.js 18+
- A MongoDB database (local or MongoDB Atlas)

### Backend

```bash
npm install
# create a .env file with your own values (see below)
npm run dev        # or: node index.js
```

The API runs on `http://localhost:5000` by default and exposes:

- `GET /` health check
- `/api/auth` authentication routes
- Game progress routes under `routes/gameProgress.js`

### Frontend

```bash
npm install
npm start
```

The app opens at `http://localhost:3000`, which matches the CORS origin set in the backend.

### Environment variables

Create a `.env` file in the project root. Do not commit it.

```
MONGO_URI=<your MongoDB connection string>
PORT=5000
JWT_SECRET=<a long random string>
```

## Project structure

```
index.js          Express server entry point
routes/           Auth and game progress routes
middleware/       Auth middleware
models/           Mongoose models (User, GameProgress)
src/              React frontend (components, pages, styles)
```

## Status

Work in progress. Part of an ongoing project to build an engaging, game-based learning experience.
