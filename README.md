# Login & Registration Form Backend

A secure Node.js, Express, and MongoDB authentication API with `bcryptjs` password hashing and JWT tokens.

## Setup
1. Run `npm install`
2. Copy `.env.example` to `.env` and configure `MONGO_URI` and `JWT_SECRET`
3. Run `npm start` (or `npm run dev`)

## Endpoints
- `POST /api/auth/register` — Register a new user
- `POST /api/auth/login` — Authenticate user and receive JWT
- `GET /api/auth/me` — Get current user profile (requires `Authorization: Bearer <token>`)
