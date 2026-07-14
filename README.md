# LangLang

A language-learning tracker and practice tool. Users manage a personal vocabulary list, track streaks/progress, and practice through five modes: memory-retrieval quiz, reading, listening, speaking, and writing/chat with an AI tutor.

## Status

Early scaffolding stage. A clickable frontend prototype exists; the real frontend, backend, and database are not yet built. See [PROGRESS.md](PROGRESS.md) for current status and next steps.

## Structure

- `frontend/prototype/` — working clickable HTML/JS prototype of all 11 screens (login, language select, dashboard, add words, practice hub, 5 practice modes, profile). State persists only to browser `localStorage`; there is no real API yet.
- `frontend/design_handoff_langlang_prototype/` — packaged design handoff: prototype files plus a full screen-by-screen UI/UX spec (`README.md`) and screenshots of all 11 screens.
- `backend/` — API server, not started yet. Stack undecided (Node/Express vs Python/FastAPI) — see `backend/README.md`.

## Stack

- **Frontend:** not yet chosen (React/Next.js, Vue, etc. — TBD). The prototype is plain HTML/CSS/JS with no build step.
- **Backend:** not started, stack undecided.
- **Database:** not chosen.

## Getting started

No package manifest or build step exists yet. To view the current prototype, open `frontend/design_handoff_langlang_prototype/Prototype.dc.html` directly in a browser.

## Contributing / more details

See [CLAUDE.md](CLAUDE.md) for project conventions and [PROGRESS.md](PROGRESS.md) for what's done and what's next.
