# Telegram Video Compressor Bot (`maxiecompressbot`)

Modernized for **Python 3.11 (Debian Bookworm)**, **modern Telethon**, `ffmpeg`, and a built-in `$PORT` healthcheck for **free container hosting** (Koyeb / Render / local Linux).

> **Note on free tiers (512 MB RAM):** Short or medium clips compress fine, while large 1080p/4K videos can hit memory limits on 512 MB free instances. For heavy encoding, run locally or on a larger VM.

## Deploy for Free (Koyeb / Render)
1. Create a **Docker** Web Service pointing to this repo (`Dockerfile` included).
2. Set environment variables (`API_ID`, `API_HASH`, `BOT_TOKEN`, `AUTH`, etc. from `app.json`).
3. Deploy!
