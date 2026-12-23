# Audience Insights

A single-page research tool that turns public web discussion into a short daily report on what an audience is talking about. Built in June 2026 for Arré Voice.

## What it does

- **Research:** choose an audience segment, focus areas, platforms and a time window, and get the top 10 topics being discussed.
- **Compare:** run the same research on two segments and see the differences.
- **Competitor monitor:** scan what people say about competing audio and short-video apps.
- **Share:** copy the report, format it for WhatsApp, or open it as a Gmail draft.
- **History:** the last seven reports stay in the browser.

## How it works

| Mode | What happens |
|---|---|
| Gemini only | Gemini 2.5 Flash searches the web and writes the report |
| OpenAI only | GPT-4o searches the web and writes the report |
| Dual | Gemini gathers findings, then GPT-4o turns them into the final report |

The model is asked for JSON, which the page parses, checks and renders. Everything is plain HTML, CSS and JavaScript in `index.html`, with no build step or server.

## Run it

Open `index.html` in a browser, go to **Settings**, and add your own [Gemini](https://aistudio.google.com/apikey) or [OpenAI](https://platform.openai.com/api-keys) API key.

## Limits

- Keys are stored in the browser's `localStorage` and sent straight to the provider. Fine for personal use, not for a shared deployment, which would need a small server to hold the keys.
- Reports are written by a language model, so check important claims against the original posts.
