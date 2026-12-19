# SpeakSpin

Live 1-v-1 speaking matches. Two players get the same topic, each records a short speech, and an LLM judges who spoke better.

**Live:** https://speakspin-nine.vercel.app

## What it does
- **Matchmaking by rating:** you're paired with someone near your rating, and the range widens the longer you wait. If nobody turns up within 5 seconds, you play a bot matched to your rating.
- **Record and judge:** both speeches are transcribed with Whisper (`whisper-large-v3` on Groq) and scored by an LLM judge (gpt-oss on Groq). Both are scored in parallel.
- **Ratings:** a win adds 30 points and a loss takes 30, never below 100.
- **Solo practice:** spin for a topic and get feedback on a single speech.

## How it works
- **Real time over Socket.IO** (`backend/socket.js`): the queue and live rooms are kept in in-memory `Map`s on the server.
- **Recording across browsers:** Safari and Chrome record different formats, so the recorder picks `audio/webm` or `audio/mp4`, whichever the browser supports, before sending audio to Whisper.
- **A bug worth knowing:** recordings were silently dropped because a callback read stale React state (a stale closure). It was fixed by keeping the latest values in refs (`useRef`).
- **Auth:** Google sign-in, then a 7-day JWT sent as a Bearer token.

## Decisions and limits
- In-memory rooms keep the real-time path simple and fast. The cost: a server restart drops live games, and it runs on one server only. Redis would be the next step for multiple servers.
- Parallel scoring (`Promise.all`) keeps the wait after a match short.
- Ratings live in the browser for now, so the server trusts the client's number. Moving them to the server is the next step before anything competitive.
- A dropped connection ends the match: the client reconnects, but the room is gone.

## Tests
`cd backend && npm test` runs the socket tests: matching respects language and readiness, each round settles once, a bot arrives after 5 s, and cancelled or disconnected searches never create a late bot match.

## Stack
React + Vite, Node.js/Express, Socket.IO, PostgreSQL, Groq (Whisper, gpt-oss), Tailwind CSS.

## Run it locally
```bash
git clone https://github.com/mridul3975/Speakspin.git
cd Speakspin
# backend/.env: DATABASE_URL, GROQ_API_KEY, GOOGLE_CLIENT_ID, JWT_SECRET, PORT
cd backend && npm install && npm run dev
# frontend/.env: VITE_API_BASE_URL, VITE_GOOGLE_CLIENT_ID
cd ../frontend && npm install && npm run dev
```

Design notes and planning docs are in `docs/`.
