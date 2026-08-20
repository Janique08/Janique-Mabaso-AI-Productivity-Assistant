[README.md](https://github.com/user-attachments/files/31269237/README.md)

# Workbench — AI-Powered Workplace Productivity Assistant

A browser-based assistant built for the AI Skills Program. It automates five common workplace tasks and, unlike most AI demos, shows you the exact prompt engineering behind every result.

**Live demo:** add your GitHub Pages link here once deployed, e.g. `https://<your-username>.github.io/AI-Productivity-Assistant/`

## What it does

| Module | What it automates |
|---|---|
| Email Generator | Turns a rough intent + tone + recipient into a polished email |
| Meeting Summarizer | Converts raw notes/transcripts into a Summary / Decisions / Action Items structure |
| Task Planner | Breaks a goal + deadline into an ordered, time-estimated plan |
| Research Assistant | Produces a short, balanced briefing (Key Points / Considerations / Open Questions) |
| Chatbot | General-purpose workplace Q&A with conversation memory |

## Why it demonstrates prompt engineering

Every module has a **"View the engineered prompt"** panel that shows:
- The exact **system prompt** (role, constraints, output format rules)
- The **user prompt**, dynamically built from your form inputs
- The specific **techniques** used (e.g. role prompting, fixed output schema, anti-hallucination guardrails, format-only output)

This makes the prompt engineering visible and gradable, not hidden inside the code.

## Two modes

- **Demo mode** (default) — works instantly, no setup, no API key. Uses realistic pre-written example outputs so the app is fully functional out of the box.
- **Live API mode** — paste your own OpenAI API key in the sidebar to get real, live model responses. The key is only ever held in the page's memory for that browser tab; it is never saved to a file, sent anywhere except OpenAI, or committed to this repo.

## Responsible & ethical use of AI

- No API key is ever hard-coded, stored, or committed to this repository.
- Live mode calls OpenAI directly from your browser using a key **you** provide and control — you can revoke it any time from your OpenAI account.
- The assistant is instructed (in its system prompts) not to invent facts, names, or figures the user didn't supply, and to flag uncertainty rather than fabricate.
- This tool is a productivity aid: outputs (especially emails and research briefings) should be reviewed by a human before being sent or acted on.

## Tech & browser support

Plain HTML/CSS/JavaScript — no build tools, no frameworks, no dependencies beyond a Google Fonts import. This keeps it working consistently across Chrome, Firefox, Safari, and Edge, and means it can be hosted directly on GitHub Pages with zero configuration.

## Running it locally

1. Clone this repo
2. Open `index.html` in any browser (double-click it, or use a local server like `npx serve`)
3. That's it — Demo mode works immediately

## Deploying with GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under "Build and deployment", set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`
4. Save — your site will be live at `https://<your-username>.github.io/<repo-name>/` within a minute or two

## Project structure

```
AI-Productivity-Assistant/
├── index.html   # the entire app (markup, styles, and logic)
└── README.md    # this file
```

## Author

Built as part of the AI Skills Program — AI-Powered Workplace Productivity Assistant project.
