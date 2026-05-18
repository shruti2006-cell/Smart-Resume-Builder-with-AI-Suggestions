# Smart Resume Builder

A full-stack resume generator with AI-powered suggestions, preview mode, PDF export, and resume storage.

## Features
- React + Tailwind resume builder UI
- Express backend with MongoDB storage
- OpenAI GPT-3.5-powered resume improvement suggestions
- Preview mode with print styling
- PDF export using browser-friendly HTML-to-PDF

## Setup

1. Copy environment variables

   ```bash
   cp server/.env.example server/.env
   ```

2. Install dependencies

   ```bash
   npm run install-all
   ```

3. Fill in `server/.env`:

   - `OPENAI_API_KEY` for OpenAI API access
   - `MONGODB_URI` for MongoDB storage

4. Start the app

   ```bash
   npm run dev
   ```

5. Open the client

   Visit `http://localhost:5173`

## Notes
- The app uses `http://localhost:4000` for backend API requests in development.
- If MongoDB is not configured, the server will still run but save resumes in memory only.
