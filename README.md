# Pehla Ghanta (पहला घंटा)

**A voice-first "first hour" rescue helper for people in India who have just been hit by a phone or UPI scam** — built for **Scaler × Wispr Flow | India Runs on Voice (Round 2)**, Everyday Access theme.

---

## 1. Project Title and Overview

**Pehla Ghanta** ("The First Hour") turns a spoken description of a scam into an ordered, spoken, tick-off action plan. The person says what happened in Hindi, Marathi or English. The app works out what was exposed, asks how long ago it happened, and guides them through who to call first, what evidence to save, and what to report, with a complaint draft ready to copy.

## 2. Problem Statement

After an online fraud, people lose time deciding what to do. Many do not know whom to call first, what to keep as evidence, or how to report. Most scam tools focus on detecting scams before they happen; few help in the minutes after money or an OTP has already been given away. A national survey summary reports that only 8% of people aged 60 and over know how to report cybercrime, against 24.2% of younger adults (NSS CMS:T 2025, as reported by ThePrint; verify before quoting).

## 3. Solution

A zero-key, voice-first workflow (**Speak → Confirm → Act**): the app listens, reads back what it heard, asks how long ago it happened, and then speaks a checklist ordered by what was exposed. A complaint draft and a family WhatsApp message are generated from the same input.

## 4. Target Users

- Older adults and first-time smartphone users who are targeted by phone and UPI scams.
- Family members who help them after an incident.
- Anyone who needs a clear checklist in the first hour after a fraud.

## 5. Main Features

- **Browser voice input** (`SpeechRecognition`) in Hindi (`hi-IN`), Marathi (`mr-IN`) and English (`en-IN`), started only when the user taps the microphone.
- **Read-back confirmation:** the app repeats what it heard and asks "Is this correct?" (spoken or tapped).
- **Exposure detection:** OTP, PIN or password, card details, UPI or bank payment, screen-sharing app, and police or arrest threats, in Devanagari and Roman (Hinglish) spellings, with simple negation handling.
- **Urgency-aware ordered checklist:** steps are ordered by what was exposed (for example, "turn off Wi-Fi and mobile data and remove the app" comes before "call your bank" when a screen-sharing app was installed).
- **Spoken, tick-off steps** (`speechSynthesis`) with "Done", "Repeat" and "Slower" controls.
- **Complaint draft** with the amount, phone number and UPI ID filled from what was said; unknown items stay as `[fill]`.
- **Family alert:** opens a pre-written WhatsApp message to one saved number.
- **No-microphone fallback:** tap-to-choose chips give the full checklist even when speech recognition is unavailable.

## 6. Voice-First Workflow

1. **Speak:** choose a language, tap the microphone and describe what happened (or tap the chips).
2. **Confirm:** hear and see what the app understood; answer "yes" or "no".
3. **When:** choose under 1 hour, a few hours, or yesterday or earlier.
4. **Act:** follow the numbered checklist step by step, copy the complaint draft, and alert a family member.

## 7. Technology Stack

- **Frontend:** plain HTML, CSS and JavaScript; Web Speech API (`SpeechRecognition`, `speechSynthesis`)
- **Backend:** Python 3.12, FastAPI, Pydantic, Uvicorn
- **Container:** Docker and Docker Compose
- **Database:** none (nothing is stored)

## 8. Architecture Overview

```
┌──────────────────────────────┐   POST /api/rescue (JSON)   ┌─────────────────────────────┐
│  Browser (HTML/CSS/JS)       │ ──────────────────────────▶ │  FastAPI backend            │
│  Web Speech API: mic + voice │                             │  engine.py: detect, plan,   │
│  Screens, checklist, chips   │ ◀────────────────────────── │  facts, complaint draft     │
└──────────────────────────────┘   exposures, steps, facts   └─────────────────────────────┘
```

Speech recognition and speech output run in the browser. The server only runs the rules engine and does not store or log what is said.

## 9. Installation and Run (Docker)

Prerequisite: **Docker Desktop**, running.

```
git clone https://github.com/Ansarisafa/pehla-ghanta.git
cd pehla-ghanta
docker compose up --build
```

Open **http://localhost:8000** in Chrome and allow the microphone. Health check: http://localhost:8000/health

No `.env` file and no API key is needed to start.

## 10. Running the Tests

Needs Python only (not Docker):

```
python tests/run.py
```

The latest run passed **18 of 18 checks** (`docs/test-results.txt`): 16 detection cases across Hindi, Marathi, English and Hinglish, plus a step-order check and a phone and UPI extraction check. The cases were written by the author. This is a small sanity set, **not** an accuracy figure.

## 11. Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `AI_API_KEY` | empty | Listed in `.env.example` and passed by `docker-compose.yml`. **Not used by the current build.** |

The app runs entirely in rules-only mode; no feature needs a key, so no "key not set" state appears. Never commit a real key. `.env` is in `.gitignore`.

## 12. API Documentation

- `GET /health` returns `{"status": "ok", "mode": "rules-only", "ai_key_needed": false}`
- `POST /api/rescue` accepts `{"text": "...", "chips": ["upi"], "when": "now"}` (`when`: `now`, `hours` or `old`)

Example, with `text` = "Kisi ne bank officer bankar OTP maang liya aur maine bata diya, phir 5000 rupaye kat gaye" and `when` = `now`. The `draft` field (the full complaint text) is shortened here:

```json
{
  "exposures": ["otp", "upi"],
  "steps": ["call_bank", "call_1930", "no_more", "evidence", "portal", "creds", "family"],
  "facts": {"amount": 5000, "phone": null, "upi": null},
  "urgency": "now",
  "draft": "To, The Cyber Crime Cell / National Cyber Crime Reporting Po..."
}
```

## 13. Demo Instructions

Try these in Chrome with the microphone on (or paste the text into the transcript by speaking it):

1. `Kisi ne bank officer bankar OTP maang liya aur maine bata diya, phir 5000 rupaye kat gaye` → exposures: OTP, payment; amount ₹5,000 filled in the draft.
2. `He asked me to install AnyDesk and then 20,000 rupees were debited` → "turn off Wi-Fi and remove the app" comes first.
3. `digital arrest ka call aaya, CBI ke naam pe video call pe rakha aur 50 hazaar bhej diye` → police-threat and payment detected; amount ₹50,000.

## 14. Third-Party Dependencies and Risks

| Dependency | Cost | Risk |
| --- | --- | --- |
| Browser speech recognition (Web Speech API) | Free, no key | Works best in Chrome; availability varies by browser and language; audio may be sent to the browser vendor |
| Browser speech synthesis | Free | A Marathi voice may not be installed on every device; text always stays on screen |
| FastAPI, Uvicorn | Open source | Standard Python packages installed from `requirements.txt` |

No paid service and no API key is used.

## 15. What Has Been Verified

- The rules engine: 18 of 18 checks pass.
- The Docker image builds and the container starts on Windows with Docker Desktop (30 Nov 2026); the server reports "Application startup complete" on port 8000.
- Voice flow in Chrome with a real microphone: **[EDIT: write only what you actually tested, for example "tested by the author in Chrome on Windows on 30 Nov 2026"]**

## 16. Limitations

- Detection is keyword-based. It handles simple negation such as "OTP nahi bataya" but not every phrasing. Always confirm the read-back.
- Amounts are read from digits and a few words (hazaar, lakh); fully spoken number words are not parsed.
- Hindi and Marathi screen text is a draft and needs review by a native speaker.
- The complaint draft is in English only.
- The helpline number (1930), the portal (cybercrime.gov.in) and every checklist step must be checked against official sources before real use.
- This is guidance only, **not** a police or legal service.

## 17. Privacy and Security Considerations

- No login, no analytics, no ads and no database; the server does not store or log user text.
- Nothing leaves the device except what the browser's speech recognition sends to its vendor.
- No secrets in the repository; `.env` is git-ignored.

## 18. Roadmap (not built)

An optional AI explanation layer, Urdu, more test cases from real-world phrasing, and verification of each step with official sources.

## 19. License

**[EDIT: add a LICENSE file, for example MIT, then keep this line; otherwise delete this section.]**

## 20. Demo and Pitch Materials

- **Public repository:** https://github.com/Ansarisafa/pehla-ghanta
- **Demo video (YouTube, max 3 min):** [ADD LINK]
- **Pitch deck PDF:** [ADD LINK or path, for example `submission/Pehla_Ghanta_Pitch_Deck.pdf`]
