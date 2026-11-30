# Pehla Ghanta (पहला घंटा), "The First Hour"

A voice-first rescue helper for people in India who have just been hit by a phone or UPI scam.
The person speaks what happened (Hindi, Marathi or English). The app works out what was exposed
(OTP, PIN, card details, a UPI payment, a screen-sharing app, a police or arrest threat),
asks how long ago it happened, and gives an ordered, spoken, tick-off checklist:
who to call first, what to save as evidence, and a ready-to-copy complaint draft.
It can also open a pre-written WhatsApp message to a family member.

Built for the Scaler x Wispr Flow "India Runs on Voice" hackathon (Everyday Access track).

## Run (Docker)

1. Open Docker Desktop and wait until it is running.
2. In this folder:

       docker compose up --build

3. Open http://localhost:8000 in Chrome. Health check: http://localhost:8000/health

No `.env` file and no API keys are needed. The app runs fully in rules-only mode.
`.env.example` is included for completeness; the current build does not use any key.

## What it does, step by step

1. Greets aloud, then the person taps the microphone and speaks.
2. Reads back what it heard and asks "Is this correct?" (answer by voice or button).
3. Asks how long ago it happened (under 1 hour / a few hours / yesterday or earlier).
4. Shows a numbered checklist ordered by what was exposed. For example, if a screen-sharing app
   was installed, "turn off internet and remove the app" comes before "call the bank".
5. Each step is spoken. "Done" ticks it off and speaks the next one. "Repeat" and "Slower" are available.
6. Shows a complaint draft with amount, phone number and UPI ID filled from what was said
   (unknown items stay as [fill]). Copy it, then submit at cybercrime.gov.in.

If speech recognition is unavailable or unclear, the person can tap what happened instead
(chips such as "Shared OTP" or "Money sent") and still get the full checklist.

## Run the tests (no Docker needed)

    python tests/run.py

Latest run on the author's machine: see `docs/test-results.txt`. These are 16 detection cases plus
2 structural checks that the author wrote; they are a small sanity set, not an accuracy claim.

## Honest limitations

- **Not tested in a real browser or Docker by the author of this scaffold** before delivery;
  run the steps above and report any error.
- Hindi and Marathi screen text is a draft and needs review by a native speaker.
- Speech recognition and spoken voices come from the browser (Chrome works best). Audio may be sent
  to the browser vendor's servers for recognition. A Marathi voice may not be installed on every device.
- Detection is keyword-based. It handles simple negation ("OTP nahi bataya") but not every phrasing.
  Always confirm the read-back. Amounts are read from digits and a few words (hazaar, lakh); spoken
  number words in full are not parsed.
- The helpline number (1930), the portal (cybercrime.gov.in) and the checklist steps must be
  re-checked against official sources before real use. Nothing here is legal or police advice.
- The complaint draft is in English only.

## Privacy

No login, no analytics, no database. The server does not store or log what is said.
