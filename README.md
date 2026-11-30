# Pehla Ghanta (पहला घंटा), "The First Hour"

A voice-first rescue helper for people in India who have just been hit by a phone or UPI scam.
The person speaks what happened in Hindi, Marathi or English. The app works out what was exposed
(OTP, PIN or password, card details, a UPI or bank payment, a screen-sharing app, a police or
arrest threat), asks how long ago it happened, and gives an ordered, spoken, tick-off checklist:
who to call first, what to save as evidence, and a ready-to-copy complaint draft.

Built for the Scaler x Wispr Flow "India Runs on Voice" hackathon, Round 2 (Everyday Access theme).

## Links

- Demo video (YouTube): [ADD YOUR YOUTUBE LINK HERE]
- Pitch deck: submitted as a PDF on the hackathon page

## Quick start (Docker)

1. Install and open Docker Desktop. Wait until the engine is running.
2. In this folder run:

```
docker compose up --build
```

3. Open http://localhost:8000 in Chrome and allow the microphone.
4. Health check: http://localhost:8000/health

No `.env` file and no API keys are needed. The app starts and shows its main screen without them.

## How voice works

Input is by voice. The person taps the microphone and speaks.

1. The app greets aloud and listens.
2. It reads back what it heard and asks "Is this correct?" The answer can be spoken or tapped.
3. It asks how long ago it happened: under 1 hour, a few hours, or yesterday or earlier.
4. It shows a numbered checklist ordered by what was exposed. For example, if a screen-sharing app
   was installed, "turn off Wi-Fi and mobile data and remove the app" comes before "call your bank".
5. Each step is spoken. "Done" ticks it and speaks the next one. "Repeat" and "Slower" are available.
6. It shows a complaint draft with the amount, phone number and UPI ID filled from what was said.
   Unknown items stay as `[fill]`. The person copies it and reports at cybercrime.gov.in.
7. A button opens a pre-written WhatsApp message to a family member.

If the microphone is blocked, speech is unclear, or the browser has no speech recognition,
the person can tap what happened (chips such as "Shared OTP" or "Money sent") and still get the
full checklist.

Languages: Hindi (hi-IN), Marathi (mr-IN) and English (en-IN) for speech input, screen text and
spoken steps. The complaint draft is in English.

Example sentences to try:
- `Kisi ne bank officer bankar OTP maang liya aur maine bata diya, phir 5000 rupaye kat gaye`
- `He asked me to install AnyDesk and then 20,000 rupees were debited`
- `digital arrest ka call aaya, CBI ke naam pe video call pe rakha aur 50 hazaar bhej diye`

## Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `AI_API_KEY` | No | Listed in `.env.example` and passed by `docker-compose.yml`, but not used by the current build. |

The current build has no feature that needs a key, so nothing shows "key not set". It runs entirely
in rules-only mode. Copy `.env.example` to `.env` only if you add a key-based feature later.
Never commit a real key. `.env` is listed in `.gitignore`.

## API

- `GET /health` returns `{"status": "ok", "mode": "rules-only", "ai_key_needed": false}`
- `POST /api/rescue` with `{"text": "...", "chips": ["upi"], "when": "now"}` returns the detected
  exposures, the ordered step keys, extracted facts (amount, phone number, UPI ID), and the draft.

## Project structure

```
app/engine.py      rescue engine: detection, step planning, facts, complaint draft
app/main.py        FastAPI server
app/static/        index.html, style.css, app.js (voice and screens)
tests/run.py       engine checks
docs/              deck outline, demo script, test results
Dockerfile, docker-compose.yml, requirements.txt, .env.example
```

## Tests

```
python tests/run.py
```

This needs only Python, not Docker. The latest run passed 18 of 18 checks (see `docs/test-results.txt`):
16 detection cases in Hindi, Marathi, English and Hinglish, plus a step-order check and a phone and
UPI extraction check. The cases were written by the author. This is a small sanity set, not an
accuracy figure, and it does not prove the app catches real scam calls.

## What has been verified

- The rules engine: 18 of 18 checks pass.
- The Docker image builds and the container starts on Windows with Docker Desktop 4.100.1
  (30 Nov 2026). The server reports "Application startup complete" on port 8000.
- Voice flow in Chrome on a real microphone: [EDIT THIS LINE after you test it, for example
  "tested by the author in Chrome on Windows on 30 Nov 2026"].

## Third-party dependencies and risks

- **Browser speech recognition (Web Speech API):** free and needs no key. It works best in Chrome,
  support varies by browser and language, and audio may be sent to the browser vendor's servers.
- **Browser speech synthesis:** free. A Marathi voice may not be installed on every device. The text
  always stays on screen.
- **FastAPI and Uvicorn:** open-source Python packages installed from requirements.txt.
- No paid service and no API key is used.

## Privacy

No login, no analytics, no database, no ads. The server does not store or log what is said.
Nothing leaves your device except what the browser's speech recognition sends to its vendor.

## Honest limitations

- Detection is keyword-based. It handles simple negation such as "OTP nahi bataya", but not every
  phrasing. Always confirm the read-back.
- Amounts are read from digits and a few words (hazaar, lakh). Fully spoken number words are not parsed.
- Hindi and Marathi screen text is a draft and needs review by a native speaker.
- The helpline number (1930), the portal (cybercrime.gov.in) and every checklist step must be
  checked against official sources before real use.
- This is guidance only, not a police or legal service.

## Roadmap (not built)

An optional AI explanation layer, Urdu, more test cases from real-world phrasing, and
verification of every step with official sources.
