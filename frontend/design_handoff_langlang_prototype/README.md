# Handoff: LangLang Language Learning Platform (Prototype)

## Overview
A prototype for "LangLang", a language-learning web app. Covers auth/onboarding, a dashboard, vocabulary management, five practice modes (quiz, reading, listening, speaking, writing), an interactive guided product tour, and a basic profile/logout flow. Japanese is the only fully-live language; Spanish/French/German are shown as "coming soon" placeholders.

## About the Design Files
The files in this bundle (`Prototype.dc.html`, `Requirements.dc.html`, `Wireframes.dc.html`, `Font Options.dc.html`) are **design references built in HTML/React** — they demonstrate intended look, flow, and interaction, not production code to copy directly. The task is to **recreate this design in the target codebase's environment** (React/Next.js, Vue, native, etc. — choose the best fit if no codebase exists yet) using that stack's own component patterns, state management, and data layer. Do not literally embed or `<iframe>` the HTML files in the shipped product.

## Fidelity
**High-fidelity.** Colors, typography, spacing, copy, and interaction states shown are final-intent, not placeholder. `Prototype.dc.html` is the source of truth for UI; `Requirements.dc.html` is the source of truth for feature scope.

## Design Tokens
- **Background:** `#ffffff` (pure white, not off-white)
- **Text:** `#111111` (near-black)
- **Success / correct answers:** `#1e8a5c` (green) — used ONLY for correct-answer feedback
- **Error / incorrect / validation:** `#c0392b` (red) — used for incorrect answers, form errors, tutorial highlight ring/outline, logout hover
- **Muted text:** `rgba(17,17,17,0.4–0.55)` at various opacities for secondary copy
- **Borders (default):** `rgba(17,17,17,0.1)` to `rgba(17,17,17,0.16)`, 1–1.5px solid
- **Brand accent (tweakable):** default `#c0392b`; alternates `#2f6fed` (blue), `#1e8a5c` (green), `#b8860b` (gold) — applied only to small details: a dot next to the wordmark, input focus-ring color, and the "create account" link hover
- **Typography:** headings in `Shantell Sans` (handwritten-feel, Google Font, weights 400/500/600/700), body text also in `Shantell Sans` throughout (applied project-wide by user request; originally IBM Plex Sans/Serif)
- **Radii:** 8–14px on cards/buttons/inputs, 50% on circular controls (mic button, play button)
- **Card border:** `1px solid rgba(17,17,17,0.1)` default; dashboard stat tiles, tables, and practice cards all use this
- **Shadows:** minimal — only on the tutorial popup card (`0 6px 18px rgba(0,0,0,0.08)`) and highlighted practice card during tutorial

## Screens / Views

### 1. Login
- **Purpose:** authenticate; entry point.
- **Layout:** centered column, 380px wide, vertically/horizontally centered in viewport. Wordmark "LangLang" pinned top-left (32px/40px inset).
- **Components:**
  - Title "Welcome back" (30px, Shantell Sans 600) + subtitle "Learn Japanese, one word at a time or 10" (15px, muted)
  - "Continue with Google" button: 48px tall, full width, 10px radius, 1px border, real 4-color Google "G" logo (SVG, 17×17), shows a spinning loader + "Connecting…" for ~1.2s on click, then routes to Language Select (first-time) or Dashboard (returning)
  - Divider "or"
  - Email input + Password input (44px tall, 10px radius, 1px border `rgba(17,17,17,0.14)`); email validates format on blur/change, shows red border + red 12px error text below if invalid
  - "Continue with email" button: black fill (#111), white text, 44px tall, full width, darkens to `#2a2a2a` on hover
  - Footer link: "New here? Create an account" / "Sign in instead" toggle (13px, underlined, turns to accent color on hover)

### 2. Language Select (first-time users only)
- **Layout:** centered column, 460px wide.
- **Components:** Title "Which language do you want to learn?" (26px). Grid of language cards (118×96px, 12px radius): Japanese is selectable (solid 1.5px black border, "あ" glyph); Spanish/French/German are dashed-border, 40% opacity, non-interactive ("coming soon"). "Continue →" button (220×46px, black fill) advances to Dashboard and marks onboarding complete.

### 3. App Shell (all post-auth screens)
- **Layout:** flex row. Left sidebar 168px wide, 1px right border, 22px/16px padding. Main content area flex:1, scrollable.
- **Sidebar:** wordmark (17px) + accent dot at top; nav items — Dashboard, Add Words/Phrases, Practice, Profile, Tutorial (13px, active state = `rgba(17,17,17,0.06)` background + bold + black text; inactive = 50% opacity, no background). Footer: "{N} words · {N} day streak" (11px muted) + "Log out" link (12px, turns black on hover).
- **Tutorial highlight:** during the guided tour, the sidebar item matching the current tutorial step gets `outline: 2px solid #c0392b; outline-offset: 2px`.

### 4. Dashboard
- **Layout:** 32px/40px padding, column, max-width 920px, gap 22px.
- **Components:**
  - Greeting "Welcome back, Aiko" (Shantell Sans 600, **42px** — enlarged per review from original 24px)
  - Row of 3 stat tiles (flex:1 each, 1px border, 12px radius, 16/18px padding): 🔥 streak count, words-learned count, quiz accuracy %
  - CTA card (1px border, 12px radius, 20/22px padding, flex row space-between): "Ready for today's practice?" + subtext, with two buttons — "+ Add words" (outlined, 40px tall) and "Start practice →" (black fill, 40px tall)
  - Two placeholder chart tiles side by side (150px tall, dashed feel via border, centered caption text) — real charts (words/week, practice-type mix) are a future integration point
  - **Tutorial overlay (step 1–3, conditionally step 9 for Profile):** full-area dimming scrim (`rgba(17,17,17,0.35)`, z-index 4) + a fixed popup card top-right (230px wide, 1.5px red border, 12px radius, white bg, drop shadow) showing step text, "step N/9" label, Skip / Back (hidden on step 1) / Next-or-"Got it" buttons

### 5. Add Words/Phrases
- **Layout:** 32px/40px padding, column, max-width 920px.
- **Components:** Header row — title + "⇪ Upload" (outlined) + "+ Add new" (black fill) buttons, right-aligned. Toggle-able inline add form (1px border, 10px radius, row of Term/Meaning inputs + black "Add" button). Table: black header row (12px, 600 weight, white text), 5 columns (Term JP / Meaning / Type / Added / delete icon 🗑), rows separated by 1px top border, hover-free static rows.
- **Data:** seeded with ~18 words/phrases; persisted to `localStorage` key `langlang_proto_state_v1`.

### 6. Practice Hub
- **Layout:** 32px/40px padding, column, gap 20px. "← Back to practice" link only appears on sub-screens (not this hub itself).
- **Components:** Grid of 5 practice-type cards, wrapping flex row, gap 16px. Each card: **220×220px** (enlarged twice per review from original 150px), 16px radius, 1.5px border, centered column (icon 42px / title 16px 600 / subtitle 13px muted), hover = border turns black + lifts 2px (`translateY(-2px)`). During tutorial, the active card gets a 1.5px red border + drop shadow + z-index lift.
- **Types:** 🧠 Memory Retrieval (multiple choice), 📖 Reading (story + comprehension), 🎧 Listening (audio + questions), 🎙 Speaking (record & get feedback), ⌨️ Writing/Chat (type with AI tutor).

### 7. Practice — Memory Retrieval (Quiz)
- **Layout:** max-width 640px, column, gap 18px. "← Back to practice" at top.
- **Components:** thin progress bar (6px tall, black fill, animates width). "Question N / total · Memory Retrieval" caption. Question prompt (22px Shantell Sans 600): `What does "{jp}" mean?`. 2×2 grid of answer options (46px tall, 1.5px border, 9px radius); on answer, correct option turns green (`#1e8a5c` border + 8% tint fill + bold text), wrong selection turns red (`#c0392b` border + 6% tint). Feedback line below (bold, green or red) + "Next question →" black button. On completion: "Nice work! 🎉" + score + "Back to practice" button.
- **Logic:** questions generated client-side by sampling up to 8 words from the user's vocab list, each with 3 random distractors + the correct meaning, shuffled.

### 8. Practice — Reading
- **Layout:** two-column flex row (1.2 : 1), 24px gap, "← Back to practice" above.
- **Left:** "Short Story" label + "AI generated from your words" caption (11px muted) + passage in a bordered card (15px, 1.9 line-height).
- **Right:** "Comprehension" heading, question text, 3 stacked option rows (38px tall, 1.5px border, 8px radius) — correct/incorrect coloring identical scheme to quiz. "Submit answer" black button appears until submitted; feedback text (green/red, bold) after.

### 9. Practice — Listening
- **Layout:** max-width 560px, column, gap 18px, "← Back to practice" at top.
- **Components:** Play/pause circular button (44px, 1.5px black border, toggles ▶/⏸) + thin progress track (4px) + "JP audio" label, in a bordered row card. Below: "Show/Hide transcript ▾/▴" toggle link (12px underlined) revealing Japanese transcript text with a left accent border. Question + 3 stacked options (max-width 280px) with same correct/incorrect scheme. "Submit" black button → feedback text.
- **Audio:** uses the real browser `speechSynthesis` API (`lang: 'ja-JP'`) to speak the transcript sentence aloud — no pre-recorded audio file.

### 10. Practice — Speaking
- **Layout:** centered column, text-center, gap 16px, "← Back to practice" self-aligned left at top.
- **Components:** Prompt card (bordered, 1px, 10px radius) showing the Japanese question + English gloss in muted color. Large circular mic button (76px, 2.5px border) — black idle, red + pulsing animation while recording. Status label below (muted grey idle / red "● recording…" while active). After stopping: native `<audio controls>` player (320px) + "Submit recording" black button. Mic-permission errors surface as small red text.
- **Audio:** uses the real `navigator.mediaDevices.getUserMedia` + `MediaRecorder` APIs — actual microphone capture, played back via an object URL. AI pronunciation feedback shown after submit is a mocked/scripted response, not a real model call.

### 11. Practice — Writing / Chat
- **Layout:** column, max-width 560px, full height, gap 12px, "← Back to practice" at top.
- **Components:** "Practice Writing" label + "text chat with AI tutor" caption. Scrollable chat log (bordered card, min-height 280px) with bot bubbles (left-aligned, bordered, rounded 12px with a squared bottom-left corner) and user bubbles (right-aligned, black fill, white text, squared bottom-right corner). Input row: text input + black "Send" button. Footer caption: "uses only your learnt vocabulary · inline correction feedback" (10px muted).
- **Logic:** chat replies are a fixed scripted sequence (3 lines), not a live model call — this is the clearest "swap in a real AI backend here" integration point.

### 12. Profile
- **Layout:** column, max-width 480px, gap 16px.
- **Components:** bordered info card listing Name / Learning / Streak / Words learned (14px, label bold). "Reset demo progress" link (12px muted) clears local state and re-arms the tutorial. "Log out" button (outlined, turns red border/text on hover).

## Interactions & Behavior — Guided Tutorial (cross-cutting)
- 9-step tour triggered automatically for first-time users after onboarding, or manually via the "Tutorial" sidebar item at any time.
- Steps 1–3 run on the Dashboard (intro, Add Words nav highlight, Practice nav highlight); steps 4–8 auto-navigate to the Practice Hub and step through each of the 5 practice-type cards; step 9 returns to Dashboard to highlight Profile.
- Each step shows a dimming scrim + a fixed top-right card with step copy, "step N/9", Skip, Back (disabled/hidden on step 1), and Next (becomes "Got it" on the last step).
- Tutorial-seen state persists to `localStorage`; "Reset demo progress" clears it.

## State Management
- Client-side only in the prototype (React `useState`-equivalent local component state).
- Persisted to `localStorage` (key `langlang_proto_state_v1`): vocabulary list, streak count, quiz stats (taken/correct), onboarding-complete flag, tutorial-seen flag.
- Session-only state (not persisted): current screen/route, login form fields, quiz/reading/listening/speaking/writing in-progress state, tutorial step index, mic recording blob.
- **Not implemented — needs a real backend:** actual authentication (Google OAuth, email/password), persistent user accounts, real AI story generation, real AI chat tutor, real pronunciation-scoring model, cross-device sync.

## Assets
- Google "G" logo: inline SVG, official 4-color mark, no external asset file.
- No other images/icons — emoji used directly as icons (🔥🧠📖🎧🎙⌨️🎉).
- Google Font: "Shantell Sans" (400/500/600/700) loaded via Google Fonts CDN link.

## Screenshots
See `screenshots/` for a reference capture of each screen listed above, in the same order (01-login through 11-profile).

## Files in this bundle
- `Prototype.dc.html` — main interactive prototype (source of truth for UI/UX)
- `Requirements.dc.html` — current + future feature list (source of truth for scope)
- `Wireframes.dc.html` — early low-fidelity wireframes (superseded by Prototype, included for flow history only)
- `Font Options.dc.html` — font pairing exploration that led to the Shantell Sans decision
