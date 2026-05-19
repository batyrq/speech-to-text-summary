# Speech-to-Text + Summary

Upload any audio file and get an instant transcript + AI-powered summary — powered by Groq Whisper API.

## Features

- **Audio transcription** via Groq Whisper (whisper-large-v3)
- **Auto language detection** — or manually select from 8 languages
- **AI-powered summary** — 3–5 sentence overview of the content
- **Key points extraction** — up to 5 bullet points
- **Sentiment analysis** — Positive / Negative / Neutral / Mixed
- **Topic tags** — main themes from the audio
- **Word count & estimated read time**
- **Export to TXT** — transcript only, summary only, or combined
- **Embedded audio player** — listen while reading the transcript
- **No install, no build tools** — single HTML file

## Supported Formats

mp3 · mp4 · wav · m4a · ogg · webm &nbsp;·&nbsp; **Max 25 MB**

## How to Use

1. Get a free Groq API key at [console.groq.com](https://console.groq.com)
2. Open `index.html` in any modern browser
3. Paste your API key into the key field (saved automatically)
4. Upload an audio file (drag & drop or click to browse)
5. Choose a language or leave on Auto-detect
6. Click **Transcribe & Summarize**

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla JavaScript, HTML5, CSS3 |
| Transcription | Groq Whisper API (`whisper-large-v3`) |
| Summarization | Groq Chat API (`llama-3.3-70b-versatile`) |
| Storage | Browser `localStorage` (API key only) |

No frameworks, no npm, no build step.

## License

MIT
