# Project: LangLang

## What this is
LangLang is a language-learning tracker and practice tool. Users manage a personal vocabulary list, track streaks/progress, and practice through five modes: memory-retrieval quiz, reading, listening, speaking, and writing/chat with an AI tutor.

## Stack
- Frontend: not yet chosen. A static HTML/JS clickable prototype exists (`frontend/prototype/`) and needs to be rebuilt in a real framework (React/Next.js, Vue, etc. — TBD).
- Backend: not started. Stack undecided — Node/Express and Python/FastAPI are both under consideration (see `backend/README.md`).
- Database: not chosen.
- Other: the prototype persists only to browser `localStorage` (key `langlang_proto_state_v1`) — there is no real API yet.

## Commands
- Install: n/a yet — no package manifest exists in `frontend/` or `backend/`
- Dev server: n/a yet
- Build: n/a yet
- Test: n/a yet
- Lint: n/a yet

## Structure
- `frontend/prototype/` — the working clickable prototype (`Prototype.dc.html`, `Requirements.dc.html`, `Wireframes.dc.html`, `Font Options.dc.html` + `doc-page.js`/`support.js` runtime).
- `frontend/design_handoff_langlang_prototype/` — packaged handoff bundle: same prototype files plus `README.md` (full screen-by-screen UI/UX spec, design tokens, state management notes) and `screenshots/` of all 11 screens. **Read this README first** for any frontend spec question — it's the fullest source of truth in the repo.
- `backend/` — empty; stack TBD (`backend/README.md` has the suggested layout once a stack is chosen).

## Conventions
- Treat `frontend/design_handoff_langlang_prototype/Prototype.dc.html` as the UI source of truth and `Requirements.dc.html` as the scope source of truth when building the real frontend. Recreate the design idiomatically in the chosen stack — don't copy the `.dc.html` markup directly or `<iframe>` it.
- Known mocked-in-prototype behaviors that will need real backend work: authentication, persistent accounts/cross-device sync, AI-generated reading passages, the AI chat tutor, and AI pronunciation feedback. Mic capture and text-to-speech playback are already real browser APIs and don't need backend work.

## Progress
@PROGRESS.md
