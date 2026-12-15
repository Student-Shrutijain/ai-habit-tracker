# AI Habit Tracker

A full-stack habit tracking application that helps users build routines, maintain streaks, review progress, and receive personalized AI-powered coaching.

## Features

- User registration and login with JWT authentication
- Create, edit, archive, delete, and reorder habits
- Daily check-ins with streak tracking and completion rates
- Weekly calendar, 90-day heatmap, and habit statistics
- Gemini-powered weekly reports, habit suggestions, recovery plans, chat analysis, and morning motivation
- Responsive React interface with progress rings and completion celebrations

## Tech Stack

**Frontend:** React 19, Vite, React Router, Tailwind CSS, Axios, Recharts, Lucide

**Backend:** Node.js, Express 5, MongoDB, Mongoose, JWT, bcryptjs

**AI:** Google Gemini through `@google/genai`

## Project Structure

```text
ai-habit-tracker/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── scripts/
│   └── server.js
└── frontend/
    └── ai-habit-tracker/
        ├── public/
        └── src/
```

## Prerequisites

- Node.js 18 or newer
- npm
- MongoDB local instance or MongoDB Atlas
- Google Gemini API key for AI features

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Student-Shrutijain/ai-habit-tracker.git
cd ai-habit-tracker
```

### 2. Configure the backend

Create `backend/.env`:

```env
PORT=8000
MONGO_URI=mongodb://localhost:27017/ai-habit-tracker
JWT_SECRET=replace_with_a_long_random_string
JWT_EXPIRES_IN=30d
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
CLIENT_URL=http://localhost:5173
```

For MongoDB Atlas, replace `MONGO_URI` with your Atlas connection string.

### 3. Start the backend

```bash
cd backend
npm install
npm run dev
```

The API will run at `http://localhost:8000`. The health endpoint is available at `http://localhost:8000/api/health`.

### 4. Configure and start the frontend

Create `frontend/ai-habit-tracker/.env`:

```env
VITE_API_URL=http://localhost:8000/api
```

Then start the frontend:

```bash
cd frontend/ai-habit-tracker
npm install
npm run dev
```

Open the Vite URL shown in the terminal, usually `http://localhost:5173`.

## Available Scripts

### Backend

| Command | Description |
| --- | --- |
| `npm start` | Start the API with Node.js |
| `npm run dev` | Start the API with nodemon |
| `npm run seed` | Run the seed script |

### Frontend

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview the production build |

## API Overview

| Area | Base route | Purpose |
| --- | --- | --- |
| Authentication | `/api/auth` | Registration, login, profile, and current user |
| Habits | `/api/habits` | Habit CRUD, archive, and ordering |
| Logs | `/api/logs` | Daily completions and habit analytics |
| AI | `/api/ai` | Weekly reports, suggestions, recovery plans, chat, and motivation |

Protected routes require a bearer token:

```text
Authorization: Bearer <jwt_token>
```

## AI Configuration

AI features are optional. If `GEMINI_API_KEY` is missing, the backend returns a clear fallback message instead of calling Gemini.

## Production Notes

- Set `CLIENT_URL` to the deployed frontend origin.
- Set `MONGO_URI` and `JWT_SECRET` securely through the hosting provider.
- Set `VITE_API_URL` to the deployed backend API URL before building the frontend.
- Use strong, unique secrets and never commit `.env` files.

## License

No license has been specified for this project.
