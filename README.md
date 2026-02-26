# Website Downloader

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.x-000000.svg)](https://flask.palletsprojects.com/)
[![Playwright](https://img.shields.io/badge/Playwright-Chromium-2EAD33.svg)](https://playwright.dev/python/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED.svg)](Dockerfile)

Download complete website replicas as ZIP files — use them as visual references for AI-powered frontend development (v0, Cursor, Lovable, bolt.new, etc.).

## Why?

When building UIs with AI tools, providing a real website as visual reference is one of the most effective workflows. But AI often can't access the URL directly, the site may require login, or you need offline access.

This tool solves that: paste any URL and get a complete replica with HTML, CSS, images, and fonts ready to use as context for AI.

**Workflow:**
1. Find a site with the layout or style you want
2. Download the replica with this tool
3. Give the ZIP to your AI as a reference

## Features

- Complete downloads (HTML, CSS, JS, images, fonts)
- JavaScript rendering via Playwright/Chromium
- Lazy-loaded image capture (auto-scrolls the page)
- SPA support (Next.js, Gatsby, Nuxt)
- ZIP export ready for use
- Real-time progress logs via SSE
- Auto-cleanup of temporary files

## Quick Start

### Local

```bash
uv sync
uv run playwright install chromium
uv run python app.py
```

Open `http://localhost:5001`, paste the URL, and click **Download**.

### Docker

```bash
docker build -t website-downloader .
docker run -p 8080:8080 website-downloader
```

Open `http://localhost:8080`.

## How It Works

1. **Capture** — Playwright opens the site and intercepts all network resources
2. **Scroll** — Auto-scrolls to trigger lazy-loaded images
3. **Process** — BeautifulSoup rewrites asset URLs to local paths
4. **Clean** — Removes hydration scripts and scroll libraries that break offline viewing
5. **Package** — Generates a ZIP with everything organized

## Project Structure

```
├── app.py             # Flask API with SSE for real-time logs
├── downloader.py      # Core capture and processing logic
├── templates/
│   └── index.html     # Web UI
├── Dockerfile         # Container config
├── requirements.txt   # Python dependencies (pinned)
└── pyproject.toml     # Project metadata
```

## Deploy

See [DEPLOY.md](DEPLOY.md) for Railway, Render, and other platforms.

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Backend | Flask 3.x + Gunicorn |
| Browser | Playwright (Chromium, headless) |
| HTML parsing | BeautifulSoup 4 |
| Real-time | Server-Sent Events (SSE) |
| Container | Docker (python:3.11-slim) |

## License

[MIT](LICENSE)
