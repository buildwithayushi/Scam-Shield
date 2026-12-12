# Scam Shield

A lightweight web app that checks a suspicious SMS, WhatsApp message, email, or call transcript and tells you how risky it looks, why, and what to do next. Paste a message, click **Check message**, and the app sends it to an n8n workflow that runs the analysis and returns a verdict.

## Problem statement

Scam and fraud messages are getting harder to spot. They imitate banks, couriers, and government agencies, create urgency, and push people to click links or share OTPs. Most people don't have a quick, plain-language way to sanity-check a message before acting on it.

Scam Shield is a small tool meant to help with that: paste the message, get a clear risk level, the warning signs explained simply, and a recommended next step.

## Key features

- Single-message analysis with a plain-language verdict.
- Risk level shown as a colour-coded gauge and label.
- Reason for the verdict, plus a list of warning signs.
- A recommended action list for what to do next.
- Copyable "Family Guardian" alert so a user can warn a trusted person, with personal details (phone numbers, emails, UPI IDs) masked first.
- Loading state while the analysis runs.
- Graceful handling of empty input and API/network errors.
- Responsive layout with light and dark theme support.

## How it works

1. The user pastes a message into the textarea and clicks **Check message**.
2. The frontend sends a `POST` request to the n8n webhook with a JSON body:

   ```json
   { "message": "the user entered message" }
   ```

3. The n8n workflow analyses the message and returns JSON with these fields:

   ```json
   {
     "classification": "Likely scam",
     "risk_level": "high",
     "reason": "Short explanation of the verdict.",
     "warning_signs": ["Urgency", "Asks for OTP"],
     "recommended_action": "Do not click the link or share the code."
   }
   ```

4. The frontend renders these fields into the existing result sections (risk gauge, reason and warning signs, recommended actions, and the Family Guardian alert).

The `risk_level` value is normalised on the frontend, so values like `high`, `High Risk`, `medium`, or `low` are all supported.

## Technology stack

- **Frontend:** HTML, CSS, and vanilla JavaScript (no framework, no build step).
- **Analysis:** n8n workflow exposed as a webhook (LLM logic lives inside the workflow).
- **Networking:** browser `fetch()` API.
- **Local testing:** any static file server (for example, Python's `http.server`).

The entire frontend is a single self-contained HTML file.

## Project structure

```
Scam Shield/
├── index.html   # Markup, styles, and the app logic (fetch + render)
└── README.md    # This file
```

`index.html` is the entry point, so the app is served at the site root (`/`).

## Setup and installation

There is nothing to install for the frontend. It is plain HTML, CSS, and JavaScript, so you only need a browser.

1. Clone the repository:

   ```bash
   git clone https://github.com/buildwithayushi/Scam-Shield.git
   cd Scam-Shield
   ```

2. Make sure your n8n workflow is active and its webhook URL is set (see the next section).

## Webhook configuration

The webhook URL is defined as a constant near the top of the `<script>` block in `index.html`:

```js
var WEBHOOK = "https://<your-n8n-host>/webhook/<your-path>";
```

To point the app at a different workflow, update this value.

Notes:

- There are no environment variables and no API keys stored in this project. The webhook endpoint is public; keep any secrets inside the n8n workflow itself.
- The webhook must accept a `POST` request with `Content-Type: application/json` and a body of `{ "message": "..." }`.
- The webhook should return JSON with the fields listed in [How it works](#how-it-works).
- If the browser blocks the request, enable CORS on the webhook node in n8n (allow the origin you serve the page from).
- Use the production webhook URL, not the test URL, so the workflow responds even when the n8n editor is closed.

## Running locally

Serve the folder with any static server and open the page in your browser. For example:

```bash
# Python 3
python -m http.server 5500
```

Then open: http://localhost:5500/

You can also open `index.html` directly in a browser, but serving it over `http://localhost` is recommended so webhook calls behave consistently.

## Deployment

This is a static site, so it can be deployed to any static host (Vercel, Netlify, GitHub Pages). Because the entry file is named `index.html`, Vercel serves it automatically at the root URL with no extra configuration.

Steps for Vercel:

1. Import the GitHub repository in Vercel.
2. Keep the framework preset as `Other` (or "No framework") — there is no build step.
3. Deploy. The app is available at the project's root URL (`https://<your-project>.vercel.app/`).

## Future improvements

- History of recent checks.
- Support for more languages and image/screenshot based scams.
- Rich highlighting of the exact words in the message that triggered each warning sign.
- Configurable or user-selectable analysis backend.

## Responsible AI and limits

- **Privacy:** phone numbers, emails, UPI IDs, and long digit strings are masked before they appear in any alert.
- **Honesty:** a low risk score is not a guarantee that a message is safe. Always verify through an official app or number.
- **Never asked:** Scam Shield never asks for OTPs, PINs, or passwords.
- **Known limits:** new scam styles, other languages, and image-only scams may be missed.
