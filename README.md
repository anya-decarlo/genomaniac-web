# Genomaniac — Community Web Version

A **community-built** single-page browser port of
[omkarko10/Genomaniac](https://github.com/omkarko10/Genomaniac)
by Omkar Revankar (original: Python CLI + Streamlit, MIT licensed).

**Official app:** https://genomaniac.streamlit.app

Open `index.html` over HTTP and it replicates the Streamlit app:

- Parse FastQC ZIP reports entirely client-side (JSZip)
- Extract sequencing statistics and module results
- Rule-based quality assessment (findings + recommendations)
- AI interpretation via Google Gemini — enter your own API key
  (kept in browser localStorage only, sent only to Google)
- Pre-generated Gemini report for the demo dataset, exactly like
  the public Streamlit demo (SHA-256 verified, no API call)
- JSON + Markdown report export

## Files

- `index.html` — the whole app (JS ports of `modules/` + `web_app.py`)
- `demo_reads_fastqc.zip` — synthetic demo dataset from the original repo
- `demo_ai_report.json` — author's pre-generated Gemini interpretation

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

For live AI interpretation, paste a Gemini API key in the AI Report tab.
For research and educational use only.
