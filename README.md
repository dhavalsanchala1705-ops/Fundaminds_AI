# Fundaminds AI

**AI-powered MCQ quiz platform for students.** Generate personalized quizzes on any subject, set timers, track progress with visualizations, and learn from detailed answer explanations.

## Features

- **AI-Generated MCQs** — Gemini AI generates questions based on subject, topic, and difficulty
- **Customizable Quizzes** — Set number of questions (5–30) and optional timer (1–30 min)
- **Answer Analysis** — After each quiz, see correct answers with reasoning and explanations
- **Progress Dashboard** — Pie charts, bar graphs, and stats (total quizzes, average score)
- **Quiz History** — Store and access previous quizzes; click any session to review questions
- **Authentication** — Sign up, login, forgot password (Supabase or Express backend)
- **Dark Mode** — Toggle theme support

## Quick Start

### 1. Install Dependencies

```bash
npm install
```

### 2. Environment Variables

Copy `.env.example` to `.env` and configure:

```env
# Required for MCQ generation
VITE_GEMINI_API_KEY=your_gemini_api_key

# Optional: For production auth & database
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).

### 3. Run Locally

```bash
npm run dev
```

Open [http://localhost:3001](http://localhost:3001).

## Supabase Setup (Recommended for Production)

1. Create a project at [supabase.com](https://supabase.com)
2. In **Settings → API**, copy **Project URL** and **anon public** key
3. Add to `.env`:
   ```
   VITE_SUPABASE_URL=https://xxxx.supabase.co
   VITE_SUPABASE_ANON_KEY=eyJ...
   ```
4. In **SQL Editor**, run the schema from `supabase_schema.sql`

With Supabase configured, the app will use:
- Supabase Auth for signup/login
- Supabase database for quiz sessions and profiles

Without Supabase, the app falls back to:
- Express backend (if `VITE_API_URL` is set) for auth
- localStorage for quiz data

## Backend (Optional)

For Teacher Room / Join Room features, run the Express server:

```bash
cd server
npm install
npm start
```

Set `VITE_API_URL` in `.env` to your backend URL.

## Build & Deploy

```bash
npm run build
```

Deploy the `dist` folder to Vercel, Netlify, or GitHub Pages:

```bash
npm run deploy
```

For static hosting, ensure:
- `VITE_GEMINI_API_KEY` is set in your hosting platform's env
- `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` if using Supabase

## Project Structure

```
├── components/       # React components
├── services/         # API, Gemini, Supabase, storage
├── types.ts          # TypeScript types
├── supabase_schema.sql  # Database schema for Supabase
└── server/           # Optional Express backend
```

## License

MIT
