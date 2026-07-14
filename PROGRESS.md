# Progress

## Status
Repo scaffolding stage — frontend prototype exists, backend and real implementation not started.

## Done
- [x] Frontend clickable prototype built, covering all 11 screens: login, language select, dashboard, add words/phrases, practice hub, 5 practice modes (quiz/reading/listening/speaking/writing-chat), profile (`frontend/prototype/`, handoff bundle in `frontend/design_handoff_langlang_prototype/`)
- [x] Product requirements/scope drafted (`frontend/prototype/Requirements.dc.html`)
- [x] CLAUDE.md and PROGRESS.md set up for Claude Code orientation
- [x] Git repository initialized, pushed to GitHub (`github.com/anandasish/LangLang`, `main` branch)
- [x] README.md populated with project overview, structure, stack, and prototype viewing instructions for GitHub visitors

## Next steps
- [ ] Decide backend stack (Node/Express vs Python/FastAPI — see `backend/README.md`)
- [ ] Decide real frontend framework and start rebuilding the prototype screens
- [ ] Design data model / API for vocabulary, streaks, and practice sessions

## Known issues / dead ends
- None yet — no implementation work has started.

## Notes
- The frontend prototype is static `.dc.html` design-reference markup, not production code — it's a spec to recreate, not to embed directly.
- All prototype state is currently `localStorage`-only (`langlang_proto_state_v1`); real auth, AI story generation, AI chat tutor, and AI pronunciation feedback are all mocked and need real backend integration.
