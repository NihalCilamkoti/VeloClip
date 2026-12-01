# VeloClip

Turn long videos into captioned vertical clips with AI. Run it locally on your own machine or server with your own AI API key.

Paste a YouTube, Twitch, or Kick link (or upload a video file) and VeloClip transcribes the audio locally, uses AI to pick the strongest moments, renders 9:16 vertical clips with word-by-word captions and hooks, and lets you preview, edit, and export them from a clean studio dashboard.

## Features

- **AI-powered highlight selection.** Transcribes speech locally with `sherpa-onnx` (audio never leaves your machine) and uses your chosen AI model to select engaging moments and write hooks, titles, and captions.
- **9:16 vertical rendering & caption styles.** Cuts clips to vertical format with animated word-by-word captions, customizable layouts (blurred fill, zoom, crop, split, gameplay), and reusable style templates.
- **Clip editor.** Open any finished clip to trim start/end times, edit titles/hooks/captions, switch caption styles or layouts, and re-render.
- **Bring your own AI.** Works with Gemini, OpenAI, Grok (xAI), Groq, OpenRouter, Claude (Anthropic), Ollama (local), or any OpenAI-compatible endpoint.
- **Local-first & private.** No sign-in required when running locally — opens straight into the dashboard. All videos, clips, and settings stay in your local storage folder.

## Quick start

You need **Python 3.10+** and **FFmpeg** (with `libass` support for captions).

- **macOS:** `brew install ffmpeg-full && brew link --force --overwrite ffmpeg-full`
- **Windows:** `winget install Gyan.FFmpeg`
- **Linux:** `sudo apt install ffmpeg`

Clone and install dependencies:

```bash
git clone https://github.com/NihalCilamkoti/VeloClip.git
cd VeloClip
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Start the server:

```bash
python -m studio.server
```

On first start, VeloClip downloads the local English speech-to-text model (~480 MB, once).

Open **http://127.0.0.1:8765**, go to **Settings → AI**, choose your AI provider, paste your API key, pick a model (you can list multiple comma-separated models for fallback, e.g. `gemini-2.5-flash, gemini-3.1-flash-lite`), and click **Save and test**.

## Configuration

Settings can be configured in the dashboard (**Settings → AI** and **Settings → Storage**) or via environment variables in a `.env` file (see [`.env.example`](.env.example)):

| Setting | Description |
|---|---|
| `VELOCLIP_AI_PROVIDER` | AI provider (`gemini`, `openai`, `xai`, `groq`, `openrouter`, `anthropic`, `ollama`, `custom`) |
| `VELOCLIP_AI_MODELS` | Comma-separated model IDs tried in order |
| `VELOCLIP_AI_KEY` | Your AI API key |
| `VELOCLIP_DATA` | Storage directory for videos, clips, models, and database (default `./data`) |
| `VELOCLIP_PORT` | Server port (default `8765`) |
| `VELOCLIP_ACCOUNTS` | Set to `1` to enable multi-user accounts and sign-in |

## Project structure

- `studio/` — FastAPI backend, video download/probing (`yt-dlp`), local speech transcription (`sherpa-onnx`), AI highlight selection, and FFmpeg clip rendering.
- `web/` — Frontend UI (`index.html`, `landing.html`, `auth.html`, `admin.html`, `legal.html`, `reset.html`) and brand assets (`web/brand/`).
- `tests/` — Automated test suite.

## Tests

```bash
python tests/run.py
```

## License

[MIT](LICENSE)
