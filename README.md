# VIRAL DOCK AI

Turns long videos into captioned 9:16 clips. Everything runs on your own server: no paid APIs.

## Run it from an iPhone (GitHub Codespaces)

Use Safari.

1. **Save the zip.** Download `viral-dock-ai.zip`. It lands in the Files app. Do not unzip it.
2. **Make an account** at github.com (free).
3. **Create a repository:** github.com/new → name it `viral-dock` → choose **Private** → tick **Add a README** → Create.
4. **Upload the zip:** in the repository tap **Add file → Upload files** → choose the zip → **Commit changes**. (If the button is hidden, tap "aA" in Safari and choose Request Desktop Website.)
5. **Open a server:** tap **Code → Codespaces → Create codespace on main**. Choose the 2-core machine. Wait for the editor to load. Turning the phone sideways helps.
6. **Start the app:** open the terminal (menu ☰ → Terminal → New Terminal) and paste:

       unzip -o viral-dock-ai.zip && cd viral-dock-ai && bash start.sh

   The first run installs FFmpeg and downloads the speech model (about 450 MB), so it takes several minutes.
7. **Open the site:** when it says "Uvicorn running", tap the **PORTS** tab → tap the globe / address next to port **8000**. Bookmark that page. Only you can open it while signed in to GitHub (keep the port visibility **Private**).

### Next time

Open github.com/codespaces, resume your codespace, then run:

    cd /workspaces/viral-dock/viral-dock-ai && bash start.sh

## Using it

1. **Upload** a video, keeping Safari open until it says complete.
2. Tap **Choose clip settings**, pick a length, then **Generate clips**.
3. **Edit** a clip to fix words, star highlights, trim or restyle, then **Save & render**.
4. **Download** saves to the Files app. For Photos: tap **Save / Share**, wait, tap **Tap to share**, then **Save Video**.

## Costs and limits

- GitHub Free includes 120 core-hours (60 hours on a 2-core machine) and 15 GB-month of storage each month. Without a payment method it stops at the limit instead of charging you. Check current terms: https://docs.github.com/en/billing/concepts/product-billing/github-codespaces
- A codespace is a workshop, not a public website. It sleeps when idle (keep it open while processing) and GitHub removes long-unused codespaces. **Download the clips you want to keep.**
- Stop it when finished: github.com/codespaces → ⋯ → Stop codespace. Delete old projects to free storage.
- A public, always-on site needs a paid server (plan on at least 4 GB RAM). The included `Dockerfile` is for that and has **not been tested**. Set `VD_PASSWORD` on any public server. All users would share one library; there are no separate accounts.

## What the "AI" does

- **Transcription:** NVIDIA Parakeet TDT 0.6B v2 (CC BY 4.0) through sherpa-onnx, with Silero voice detection. **English only.** I used it instead of Whisper.
- **Highlight picking:** written rules that look for hooks, questions, stories, strong words, numbers, loud moments and natural pauses. It is not a language model. It cannot truly understand humour or see reactions, so review every clip. The score only ranks moments; it does not predict views.
- **Framing:** OpenCV face detection. It follows the largest face, which is not always the person speaking. Side-on faces can be missed. If no face is found it keeps the whole picture on a blurred background.
- **1080p:** a lower-resolution source is upscaled, which adds no detail.

## Settings (environment variables)

| Name | Default | Meaning |
|---|---|---|
| `VD_PASSWORD` | none | ask for a password (any username) |
| `VD_MAX_GB` | 2 | largest upload |
| `VD_DATA` | `./data` | where videos and the SQLite database live |

## Manual install (Linux / Mac)

    sudo apt-get install -y ffmpeg     # Mac: brew install ffmpeg
    python3 -m venv .venv
    .venv/bin/pip install -r requirements.txt
    bash download_models.sh
    .venv/bin/uvicorn app.main:app --port 8000

FFmpeg needs libass (the standard Ubuntu package has it).

## Tests

    .venv/bin/pip install pytest && .venv/bin/python -m pytest tests

## Layout

    app/main.py        API, upload, downloads
    app/worker.py      job queue: analyse and render
    app/transcribe.py  speech to text
    app/highlights.py  moment finding and scoring
    app/captions.py    animated captions
    app/reframe.py     9:16 face following
    app/media.py       FFmpeg helpers
    app/db.py          SQLite
    static/            website (HTML, CSS, JavaScript)
    fonts/             caption fonts (Anton and Archivo Black: SIL OFL; DejaVu: DejaVu licence)
