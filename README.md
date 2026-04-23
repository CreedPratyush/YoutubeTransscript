# Youtube Transcript Summarizer

A small Flask app that fetches a YouTube video's transcript and returns a summarised version using Hugging Face Transformers.

## Contents
- `app.py` — Flask application exposing GET `/summary?url=<youtube_watch_url>`
- `extension/` — browser extension UI (popup) files

## Prerequisites
- Windows, PowerShell (these instructions use PowerShell)
- Python 3.10+ (your project contains a virtualenv at `env/`)

## Quick start (PowerShell)
1. Open PowerShell and change to the project folder:
```powershell
Set-Location 'C:\Users\stark\Youtube transcript Summerizer Project'
```
2. (If you don't have the virtualenv) Create and activate a virtual environment:
```powershell
python -m venv env
.\env\Scripts\Activate.ps1
```
3. Install dependencies:
```powershell
pip install -r requirements.txt
```
4. Run the app:
```powershell
python .\app.py
```
The app will by default listen on http://127.0.0.1:5000

## Example request
Replace VIDEO_ID in the URL below with the video's id (the v=... query value):
```powershell
Invoke-RestMethod "http://127.0.0.1:5000/summary?url=https://www.youtube.com/watch?v=VIDEO_ID"
```

Or with curl:
```powershell
curl "http://127.0.0.1:5000/summary?url=https://www.youtube.com/watch?v=VIDEO_ID"
```

## Notes & gotchas
- The summarizer uses the Hugging Face `transformers` pipeline which will download a pretrained model the first time it runs. Expect a several-hundred-MB download and some startup time.
- `YouTubeTranscriptApi.get_transcript` will raise an error if captions/transcript are not available for the video. Use public videos with captions enabled.
- `app.py` currently expects a standard watch URL and extracts the id with `url.split('=')[1]`. If you need more robust URL handling we can update the code to parse query parameters safely.
- The repository `.gitignore` excludes the `env/` folder so you don't accidentally commit your virtualenv.

## Next improvements (optional)
- Add better error handling and JSON responses in `app.py`.
- Initialize and cache the summarization pipeline once (now the pipeline is created per request).
- Add a small test script or GitHub Actions workflow for a smoke test.

If you want, I can implement any of the improvements above and add a `README` section with troubleshooting for model installation on Windows.
