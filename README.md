# Backend (Express + MongoDB) for E-commerce with Auth

## Setup
1. Copy `.env.example` to `.env` and fill `MONGO_URI` and `JWT_SECRET`.
2. Install dependencies: `npm install`
3. Start server: `npm start` or `npm run dev` (if using nodemon)

## Endpoints (auth)
- POST /api/auth/signup  -> { name, email, password }
- POST /api/auth/login   -> { email, password }  returns { token, user }

## How to add to your existing e-commerce project
- Copy `routes/auth.js` to your backend `routes/` folder.
- Copy `models/User.js` to your models folder and run migrations/ensure indexes.
- Add `verify` middleware for protected routes.
- Set `MONGO_URI` and `JWT_SECRET` in your environment.
