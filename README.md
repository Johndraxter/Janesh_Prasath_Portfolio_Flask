# Janesh Prasath — Design & Marketing

Complete Flask portfolio with green/black styling, animated background and cursor, interactive gallery, marketing channel graphics, conceptual animated growth chart, ongoing projects, WhatsApp contact, LinkedIn, portrait and downloadable PDFs.

## Run on Windows
Install Python 3.10 or newer. Extract this ZIP and open a terminal inside this folder.

```powershell
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000 in your browser. If PowerShell blocks activation, use `.venv\Scripts\python -m pip install -r requirements.txt` then `.venv\Scripts\python app.py` instead.

## macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

## Structure

- `app.py`: Flask entry point.
- `templates/index.html`: portfolio sections and links.
- `static/css/style.css`: responsive layout and theme.
- `static/js/`: gallery, cursor, motion and chart interactions.
- `static/data/work.json`: project descriptions and gallery items.
- `static/assets/`: original artwork and portrait.
- `static/files/`: downloadable resume and design portfolio PDFs.

The virtual environment is created locally and is intentionally excluded from the ZIP and Git.

## GitHub and hosting
Upload the extracted project files to your GitHub repository. Do not upload `.venv`. GitHub stores this source code; GitHub Pages does not execute Python/Flask. Deploy this version to a Python-capable host. For production, use a WSGI server such as Gunicorn (`gunicorn app:app`) on Linux after installing it; `python app.py` is for local preview.

## Update content
Edit project text in `static/data/work.json` and page copy in `templates/index.html`. Replace images in `static/assets/`. Replace `static/files/Janesh_Prasath_Resume.pdf` to update the resume while preserving existing download links. The WhatsApp number is +91 6379852548. The growth chart is an illustrative concept, not measured campaign results. Brand statistics inside artwork are the advertised brand's claims.

Animations respect reduced-motion preferences and the page includes a motion toggle. No API keys, database or build step are needed.
