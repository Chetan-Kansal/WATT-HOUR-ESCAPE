# Watt-Hour Escape

A ten-round online competition platform. Teams register, start the event together, and move through timed rounds of puzzles and coding problems while a live leaderboard tracks them.

## How it works

- **Rounds 1–10.** Each round has its own page under `app/(rounds)` and its own API route under `app/api/roundN`. They include coding problems judged by [Judge0](https://judge0.com), image rounds, audio rounds and grid puzzles.
- **Server-side timer.** One event clock lives on the server (`app/api/timer`), so every team gets the same countdown.
- **Leaderboard.** Scores update live in `app/(dashboard)/leaderboard`.
- **Admin panel.** Organisers manage questions and teams, verify submissions and export results.
- **Image matching.** A small FastAPI service in `python-service/` uses CLIP to score how close a submitted image is to the target.

## Stack

Next.js 14, TypeScript, Tailwind, Supabase (Postgres and auth), Judge0, and FastAPI with PyTorch/CLIP.

## Running it locally

```bash
cp .env.local.example .env.local   # fill in Supabase, Judge0 and service URLs
npm install
node scripts/run_schema.js         # create the database schema
node scripts/seed_competition.js   # load rounds and questions
npm run dev
```

To run the image-matching service:

```bash
cd python-service
pip install -r requirements.txt
uvicorn main:app --port 8000
```
