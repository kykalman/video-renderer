## Video Editor Web App

Full-stack web application supporting user registration (email/password and Google OAuth) and basic video editing operations: cut video, add audio to video, and burn-in subtitles. Backend uses FFmpeg; frontend is built with React.

### Prerequisites
- Node.js 18+
- FFmpeg installed and available in PATH (`ffmpeg`, `ffprobe`)
- macOS/Linux recommended (works on Windows with minor path adjustments)

### Project Structure
- `server/`: Express + TypeScript backend, Prisma (SQLite), Passport (Local + Google), JWT
- `web/`: Vite + React + TypeScript frontend

### Setup
1) Clone and install dependencies

```bash
cd server
npm i
cd ../web
npm i
```

2) Configure environment variables

Copy `server/.env.example` to `server/.env` and fill in values if available. Google OAuth is optional; email/password works without it.

```bash
cp server/.env.example server/.env
```

3) Initialize database (SQLite)

```bash
cd server
npx prisma generate
npx prisma db push
```

4) Start development servers

In two terminals:

```bash
# Terminal 1
cd server
npm run dev

# Terminal 2
cd web
npm run dev
```

Backend runs at `http://localhost:4000`, frontend at `http://localhost:5173`.

### Features
- Email/password registration and login (JWT)
- Google OAuth login (optional, requires credentials)
- Upload video; operations:
  - Cut video by start/end timestamps
  - Add external audio track (replace original or mix)
  - Burn-in subtitles from `.srt`

### Notes
- Files are stored locally under `server/uploads/` (incoming) and `server/outputs/` (processed). They are served statically for download/preview.
- For subtitles, `.srt` is expected; VTT is not supported in the initial version for burn-in.

### Environment Variables
See `server/.env.example` for all options. The most important are:

- `JWT_SECRET`: secret to sign JWTs
- `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`: for Google OAuth
- `GOOGLE_CALLBACK_URL`: e.g. `http://localhost:4000/auth/google/callback`

### Security
- This is a demo/MVP. For production, add HTTPS, CSRF protection where applicable, robust validation, rate limiting, cloud storage for files, a job queue for long FFmpeg tasks, and better error/reporting.


# video-renderer
