# Shot Search 🔎

A Python-based screenshot search tool that uses OCR (Optical Character Recognition) to extract text from images and lets you search through your screenshots in milliseconds, from the command line or a web UI.

![Shot Search web interface](docs/demo1.png)
![Shot Search web interface](docs/demo2.png)

## Features

- Extract text from screenshots using Tesseract OCR
- English and Hindi OCR support
- Store extracted text in an SQLite database
- Fast full-text search using SQLite FTS5
- Normal, prefix and exact-phrase matching
- Command-line interface for indexing and searching
- Streamlit web interface for visual screenshot search
- Automated tests using pytest

## Tech Stack

Python · SQLite (FTS5) · Tesseract OCR · pytesseract · Pillow · Streamlit · pytest

## How It Works

```
screenshots ──► ocr.py (Pillow + Tesseract) ──► extracted text
                                                     │
                                    indexer.py ──────┤
                                                     ▼
                                 db.py ── SQLite + FTS5 index
                                                     ▲
                         search.py / main.py / app.py ┘  (queries)
```

1. `indexer.py` finds images in a folder and sends each one to `ocr.py`.
2. `ocr.py` extracts the text with Tesseract (English, Hindi, or both).
3. `db.py` stores the text in SQLite and keeps an FTS5 full-text index.
4. `search.py` queries that index. `main.py` (CLI) and `app.py` (Streamlit) are the two front ends.

## Project Structure

```
shot-search/
├── app.py                 # Streamlit web interface
├── main.py                # Command-line interface
├── search.py              # Search logic
├── db.py                  # SQLite + FTS5 storage
├── indexer.py             # Finds images and indexes them
├── ocr.py                 # Tesseract OCR wrapper
├── tests/                 # pytest tests
├── docs/                  # README screenshots
├── images/                # Local screenshots (not committed)
├── requirements.txt
├── requirements-dev.txt
├── LICENSE
└── README.md
```

## Requirements

- Python 3.9+
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract)
- Tesseract language data for English (`eng`) and Hindi (`hin`)

### Installing Tesseract

- **Windows:** download the installer from the [UB-Mannheim builds](https://github.com/UB-Mannheim/tesseract/wiki). During setup, tick **Hindi** under additional language data, then add the install folder to your `PATH`.
- **macOS:** `brew install tesseract tesseract-lang`
- **Ubuntu/Debian:** `sudo apt install tesseract-ocr tesseract-ocr-hin`

Check it works with `tesseract --list-langs`. You should see `eng` and `hin`.

## Installation

```bash
git clone https://github.com/husainabazmi/shot-search.git
cd shot-search
python -m venv venv
```

Activate the virtual environment:

```bash
# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Usage

Index screenshots:

```bash
python main.py index images
```

Index with English and Hindi OCR:

```bash
python main.py index images --lang eng+hin --force
```

Search from the command line:

```bash
python main.py search "keyword"
```

Launch the web interface:

```bash
python -m streamlit run app.py
```

## Search Examples

| You type | What it does |
|----------|--------------|
| `invoice` | Normal word match |
| `inv*` | Prefix match (finds invoice, invite, ...) |
| `"payment failed"` | Exact phrase match |

## Running Tests

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -v
```

## Future Improvements

- Automatically index new screenshots as they appear in a folder
- Image preprocessing to improve OCR on small or low-contrast text
- Support for more OCR languages
- Show thumbnails with highlighted matches in the web UI

## Note

Personal screenshots and local database files are excluded from version control.

## License

Released under the [MIT License](LICENSE).
