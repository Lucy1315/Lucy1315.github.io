# CLAUDE.md

## Project Overview

A Python web scraping application that fetches engineering job listings from [berlinstartupjobs.com](https://berlinstartupjobs.com/engineering/) and displays them via a Flask web interface. The project is in early development.

## Repository Structure

```
Lucy1315.github.io/
├── README.md          # Contains the full Flask application source code
├── CLAUDE.md          # This file
└── .git/
```

**Note:** The application code lives directly in `README.md` rather than a separate `.py` file. There are no template files, static assets, or dependency files committed yet.

## Tech Stack

- **Python 3** with Flask (web framework)
- **Requests** (HTTP client for scraping)
- **BeautifulSoup** (`bs4`) for HTML parsing
- **Jinja2** templates (referenced but not yet created)

## Key Components

| Component | Location | Description |
|-----------|----------|-------------|
| `scrape_berlin_startup_jobs()` | README.md:11 | Scrapes job listings; returns list of dicts with `company`, `title`, `description`, `link` |
| `GET /` | README.md:51 | Serves `index.html` template |
| `POST /search` | README.md:55 | Accepts `search_term` form field, returns scraped jobs via `results.html` |

## Missing / Incomplete

- `templates/index.html` and `templates/results.html` are referenced but do not exist
- `requirements.txt` not present (dependencies: `flask`, `requests`, `beautifulsoup4`)
- Search filtering is stubbed — `search_term` is captured but not used in scraping logic
- No `app.py` file — code is embedded in README.md

## Development

To run locally (once code is extracted to `app.py`):

```bash
pip install flask requests beautifulsoup4
python app.py
# Runs on http://127.0.0.1:5000 with debug mode enabled
```

## Git Conventions

- **Author:** Lucy1315 (popice76@gmail.com)
- **Branch strategy:** Feature branches prefixed with `claude/`
- **No CI/CD** configured
- **No `.gitignore`** — be careful not to commit virtual environments or `.env` files
