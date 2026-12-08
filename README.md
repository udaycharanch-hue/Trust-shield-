# ScamShield: Check Before You Trust

A responsive React + Tailwind web app for checking suspicious calls/messages, forwarded content, and job/loan offers. It is designed as a beginner-friendly awareness demo for users in India.

## Features

- English, Hindi and Telugu language toggle.
- Three checkers: Call / Message Guard, Fake Content Check, Offer Verifier.
- Risk/trust score, matched pattern, plain-language reasons, recommended actions.
- Text-to-speech verdict playback using the browser Web Speech API.
- Screenshot OCR using Tesseract.js in the browser (English + Hindi OCR packs).
- Alert My Family: opens the device share sheet when available, otherwise copies a ready-made warning.
- Scam of the Week with five realistic awareness examples.
- Local check history with per-item and clear-all delete.
- No account required. History is stored in browser localStorage only.
- Express API with dedicated Claude system prompts and strict JSON parsing.
- Rule-based demo fallback when no Anthropic API key is configured.

## Folder structure

```text
scamshield/
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── .env.example
├── README.md
├── server/
│   ├── index.js
│   ├── analyzer.js
│   └── prompts.js
└── src/
    ├── main.jsx
    ├── App.jsx
    └── index.css
```

## Requirements

- Node.js 18.18+ (Node 20 LTS recommended)
- npm
- Optional: Anthropic API key for Claude-powered analysis

## Setup

1. Extract the project ZIP and open a terminal in the `scamshield` folder.
2. Install packages:

   ```bash
   npm install
   ```

3. Copy `.env.example` to `.env`. Add your key if you want Claude analysis:

   ```env
   ANTHROPIC_API_KEY=your_anthropic_api_key
   ANTHROPIC_MODEL=claude-3-5-sonnet-latest
   PORT=4000
   ```

   Do not put the API key in frontend code or commit `.env` to source control. Without a key, the app runs in demo rule-based mode.

4. Start frontend and backend together:

   ```bash
   npm run dev
   ```

5. Open the Vite URL shown in the terminal (usually `http://localhost:5173`).

6. For a production build:

   ```bash
   npm run build
   npm start
   ```

   Then open `http://localhost:4000`.

## Sample demo inputs

### 1. Call / Message Guard — digital arrest (high risk)

```text
This is CBI cyber cell. You are under arrest because your Aadhaar was used in a crime. Do not tell anyone. Stay on video call. Install AnyDesk and transfer Rs 25,000 immediately to clear the case.
```

Expected demo result: high scam risk; digital-arrest threat, law-enforcement impersonation, secrecy, video-call pressure, remote access and urgent payment flags.

### 2. Call / Message Guard — UPI collect trap

```text
I am sending you Rs 8,000 for the item. You will receive a UPI collect request. Approve it and enter your UPI PIN to receive the money.
```

Expected demo result: UPI collect-request trap and credential warning.

### 3. Fake Content Check — forwarded misinformation-style message

```text
SHOCKING BREAKING NEWS! A secret government rule starts tomorrow. Every bank account will be blocked unless you forward this message to 20 people immediately. Share before it is deleted. 100% confirmed!
```

Expected demo result: misleading / likely fake indicators for emotional pressure, urgency and no source. The app correctly reminds users that AI output is not proof.

### 4. Offer Verifier — fake job fee (high risk)

```text
Congratulations! You are selected without interview for a work-from-home job. Guaranteed salary Rs 65,000 per month. Pay Rs 2,000 registration and security fee today to activate your offer. Contact hrteam2025@gmail.com.
```

Expected demo result: high risk; upfront job fee, free email domain, no interview and guaranteed salary flags.

### 5. Offer Verifier — instant loan advance fee

```text
Instant loan approved! Get Rs 3,00,000 today with no documents. Pay Rs 1,499 advance processing charge to this personal UPI ID before disbursal.
```

Expected demo result: upfront loan charge flag and lender verification warning.

## Three-minute demo flow

1. Open Call / Message Guard and paste the digital-arrest sample. Show the high risk result, tap **Hear this result**, then **Alert My Family**.
2. Open Fake Content Check and paste the forwarded warning sample (or upload a screenshot containing it). Show the misleading result and verification tips.
3. Open Offer Verifier and paste the job-fee sample. Show the red high-risk badge and flags.
4. Close with: **“Check before you trust.”**

> A fixed 94% result is not hard-coded: scores are generated from the evidence. For a repeatable live pitch, use the sample digital-arrest text and show the high score produced by the rule-based demo or Claude analysis.

## API

`POST /api/analyze`

Request:

```json
{
  "module": "call",
  "input": "The message or offer text to assess"
}
```

Allowed `module` values: `call`, `content`, `offer`.

Response is JSON with fields such as `verdict`, `score`, `reasons[]`, `actions[]`, and module-specific fields (`script_name`, `flags`, `note`). If Claude is not configured or the API call fails, the server returns a local rule-based estimate.

## Privacy and safety notes

- There is no account or sign-up.
- Check history is stored in `localStorage` on the user's device and can be deleted in the History screen.
- Uploaded images are OCR-processed in the browser. The image file itself is not uploaded to the backend by this implementation.
- With Claude configured, the extracted/pasted text is sent to Anthropic through your server for analysis. Do not paste OTPs, passwords, full card numbers, or other secrets. The server does not write request bodies or results to a database.
- Browser speech playback is handled by the device/browser. Voice availability and language quality vary by device.
- OCR is configured for English and Hindi. Telugu OCR is not enabled in this starter build.
- This project is an awareness aid, not a replacement for bank, police, legal, medical, or professional fact-checking services.
- In a suspected cyber financial fraud in India, contact your bank immediately, call **1930** as soon as possible, and report at **https://cybercrime.gov.in**. Use official contact details; never trust a number supplied by the suspicious caller.

## Important production hardening

Before public deployment, add rate limiting, request-size and abuse controls, server-side monitoring without sensitive payload logging, dependency updates, HTTPS, a clear data-processing notice for the chosen AI provider, and independent security/privacy review. Add authoritative company/lender registry integrations before claiming a lender is registered or unregistered. The starter rules are educational heuristics, not a validated fraud-detection model.
