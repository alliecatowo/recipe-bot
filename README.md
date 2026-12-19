# Recipe Bot

[![CI](https://github.com/alliecatowo/recipe-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/alliecatowo/recipe-bot/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Turn Instagram cooking videos into structured, actionable Markdown recipes. Pass one or more Instagram post URLs and Recipe Bot downloads the video, extracts and transcribes the spoken audio with Whisper, checks whether the post actually contains a recipe with GPT, extracts the title, ingredients, steps, notes, and tags as structured JSON, and saves the formatted recipe to Firestore/Firebase Storage or local disk (`--local`).

![Recipe Bot CLI help output showing --debug, --local, and post_urls arguments](docs/media/preview.webp)

A browser UI is planned; today this is a Python CLI tool. [recipe-bot on allisons.dev](https://allisons.dev/projects/recipe-bot/)

## Features

- **Instagram video & caption ingestion**: Fetches post captions and video streams via `instaloader`, then converts video to 192 kbps MP3 audio with `pydub` and FFmpeg.
- **Local Whisper transcription**: Transcribes spoken recipe instructions locally using OpenAI Whisper (`small` model, English) via the optional `transcribe` extra.
- **Confidence-gated GPT extraction**: Uses OpenAI `gpt-4o-mini` to score whether the transcript and caption contain a recipe (skipping posts below 85% likelihood) and extract structured JSON (`title`, `ingredients`, `instructions`, `categories`, `notes`).
- **Dual storage backends**: Persists users, cookbooks, transcripts, audio metadata, and formatted `recipe_<shortcode>.md` files to Cloud Firestore + Firebase Storage, or mirrors the exact layout on local disk with `--local`.
- **Shortcode caching**: Reuses cached MP3 audio and transcripts when re-running a post shortcode.
- **Interactive terminal recipe viewer**: Browse saved cookbook recipes with `recipe-bot-view` (`prompt-toolkit`) and open them directly in `$EDITOR`.

## How It Works

```text
Instagram Post URL
       │
       ▼
InstagramDownloader (instaloader + pydub/FFmpeg) ──► MP3 audio + caption
       │
       ▼
Transcriber (Whisper `small` model) ────────────────► Spoken transcript
       │
       ▼
RecipeGenerator (OpenAI `gpt-4o-mini`)
  ├─ Likelihood < 85% ──► Skip non-recipe post
  └─ Likelihood >= 85% ─► Extract JSON & render Markdown
       │
       ▼
FirebaseClient (Firestore + Storage, or `--local` JSON & `recipes/*.md`)
```

## Setup & Usage

### Prerequisites

- [uv](https://docs.astral.sh/uv/) (manages Python 3.12 automatically per `requires-python = ">=3.12,<3.13"`)
- [FFmpeg](https://ffmpeg.org) available on your `PATH` for MP4-to-MP3 extraction

### Install

```bash
git clone https://github.com/alliecatowo/recipe-bot.git
cd recipe-bot
uv sync --extra transcribe   # adds local Whisper + PyTorch (several GB)
```

### Configure

```bash
export OPENAI_API_KEY="sk-..."

# Required only when using Firebase mode (omit for --local):
export GOOGLE_APPLICATION_CREDENTIALS=".private/firebasekey.json"
export RECIPE_BOT_PROJECT_ID="your-firebase-project-id"
export RECIPE_BOT_STORAGE_BUCKET="your-project.firebasestorage.app"
```

In `--local` mode, no Firebase project or service account credentials are required: state is saved under the current working directory (`users/`, `recipes/`, `transcripts/`, `audio_metadata/`, `audio/`, and `downloads/`).

### Run

```bash
# Process one or more Instagram posts locally
uv run recipe-bot --local https://www.instagram.com/p/Cabc123/

# Enable verbose debug logging
uv run recipe-bot --local --debug https://www.instagram.com/p/Cabc123/

# Browse and edit saved recipes in $EDITOR
uv run recipe-bot-view --local
```

When prompted, enter an existing user ID or press `Enter` to generate a new UUID, then name your cookbook. Generated Markdown files are written to `recipes/recipe_<shortcode>.md`:

```markdown
# Weeknight Dal

## Ingredients
- 1 cup red lentils
- 3 cups water

## Instructions
1. Rinse the lentils...

## Tags
- vegetarian
```

## Development

For linting, type checking, and unit tests without downloading PyTorch/Whisper:

```bash
uv sync
uv run ruff check src tests && uv run ruff format --check src tests
uv run mypy
uv run pytest
```

CI runs Ruff, Mypy, and Pytest on every change. Dependabot keeps dependencies and workflows current and auto-merges patch/minor updates once CI passes.

| Path | Responsibility |
| --- | --- |
| `src/recipe_bot/main.py` | `recipe-bot` CLI entrypoint and post processing pipeline |
| `src/recipe_bot/viewer.py` | `recipe-bot-view` interactive `prompt-toolkit` recipe browser |
| `src/recipe_bot/scraper/` | `downloader.py`, `transcriber.py`, and `recipe_generator.py` |
| `src/recipe_bot/models/` | `User`, `Cookbook`, and `Recipe` domain models |
| `src/recipe_bot/firebase/client.py` | `FirebaseClient` for Firestore/Storage with `--local` disk mirror |
| `src/recipe_bot/config/config.py` | Environment variable configuration (`OPENAI_API_KEY`) |

## License

[MIT](LICENSE)
