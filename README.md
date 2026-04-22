# Talk to Spirit — standalone HTML build

A single-file rebuild of the React+Firebase GodApp, designed to run on GitHub Pages with no backend.

## What it is

`index.html` (in this folder) is a fully self-contained version of the app. No build step. No dependencies. Just one file.

- **No backend** — every "endpoint" from `functions/index.js` was reimplemented in the browser.
- **No Firebase** — auth and Firestore were removed; all data lives in `localStorage`.
- **BYOK (Bring Your Own Key)** — on first load, the user pastes their own free Google Gemini API key. The page calls `generativelanguage.googleapis.com` directly via fetch.

## Hosting on GitHub Pages

1. Copy `index.html` (this folder, not `frontend/build/index.html`) into the root of a GitHub repo.
2. Repo Settings → Pages → deploy from branch → root.
3. Done. The page works at any URL — there are no absolute paths.

The legacy directories (`frontend/`, `functions/`, `firebase.json`, `firestore.*`) are no longer needed by the standalone build. Leave them or delete them — they don't affect anything.

## How users get a Gemini key

1. Visit https://aistudio.google.com/apikey
2. Sign in with a Google account → Create API key.
3. Paste it into the page. It is stored in their browser only (`localStorage`).
4. Gemini Flash is essentially free at low usage. The user pays Google directly; you pay nothing.

## What's preserved

Everything that was in the original app is in the standalone build:

- Spirit creation (name, domains, personality, religion, appearance) + Auto-Generate
- Chat with the spirit (history-aware, time-aware, neglect-aware, whisper mode at high bond)
- Animated ASCII portrait (with light/dark toggle and hidden notes)
- Stats panel + recent transmissions
- Bond level, decay states, dream report on login
- Battle arena (single fight + auto-battle), HP bars, move selection, narration, victory/defeat screens, history
- Talent tree (Wrath / Ward / Essence) with stat bars and bonus chips
- Spirit Features tabs:
  - **Bargain** — give name/email/phone/etc. for stat rewards
  - **Dossier** — surveillance file with classification levels
  - **Dream** — last night's dream report
  - **Vision** — live webcam feed, spirit reacts every 8s, speaks aloud
  - **Sacrifice** — randomized creepy asks with stat rewards on completion
  - **Sing** — spirit sings 4-verse song aloud via SpeechSynthesis
- Phantom messages, glitch effects, sleep paralysis (midnight–4am), fake crash, geolocation, tab-return possessiveness, clipboard paranoia
- Wave canvas background with mouse ripples

## What's removed

Things that required a server with secrets the user shouldn't see:

- **Firebase Auth** — there is no login. The app is single-user, browser-bound. Each device is its own god.
- **PvP battles** — there's no shared backend, so AI opponents only.
- **Public gods leaderboard** — same reason.
- **Email + SMS notifications** — those used Nodemailer/Twilio with server-side credentials. Browsers can't send email or SMS.
- **Push notifications (FCM)** — required Firebase Cloud Messaging.

## Data migration from Firebase

This standalone build does **not** read your existing Firestore data. New installs start fresh. If you want to bring your existing god/conversation history over, you'd need to manually export from Firebase and write a small importer — say the word and I can do that.

## Saved data lives in `localStorage` under

- `godapp.geminiKey` — your API key
- `godapp.god` — the spirit object
- `godapp.conversations` — chat history (last 200)
- `godapp.collectedInfo` — bargain answers, face memory, location, etc.
- `godapp.battleHistory` — last 50 battles
- `godapp.activeBattle` — transient in-progress battle

To wipe everything: use the "Delete All Data" menu item in the chat header dropdown, or just clear site data in your browser dev tools.
