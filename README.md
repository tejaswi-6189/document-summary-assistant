# Document Summary Assistant

A full-stack document summarization application with a **React + Vite** frontend and a **Python Flask** backend. Users can upload supported documents, extract readable text, generate summaries in different lengths, and review key points.

## Features

- Upload PDF, PNG, JPG, JPEG, and WEBP files
- Drag-and-drop or file-picker upload
- Extract text from PDFs with PyMuPDF
- Extract text from images and scanned PDFs with Tesseract OCR via `pytesseract`
- Generate short, medium, and long summaries
- Display concise key points
- Provide loading states and user-facing errors for unsupported or unreadable files

## Project structure

```text
frontend/   React + Vite client
backend/    Flask API for extraction and summarization
```

## Prerequisites

- Python 3.10+
- Node.js and npm
- Tesseract OCR installed and available on your `PATH`

On macOS, Tesseract can be installed with:

```bash
brew install tesseract
```

On Debian/Ubuntu:

```bash
sudo apt-get update
sudo apt-get install -y tesseract-ocr
```

## Setup

Clone the repository and create a Python virtual environment:

```bash
git clone https://github.com/tejaswi-6189/document-summary-assistant.git
cd document-summary-assistant
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
```

Install the frontend dependencies:

```bash
cd frontend
npm install
cd ..
```

## Run locally

Start the Flask backend from the repository root:

```bash
source .venv/bin/activate
cd backend
flask --app app run --debug --host 0.0.0.0 --port 5001
```

In a second terminal, start the Vite development server:

```bash
cd frontend
npm run dev
```

Open the frontend at `http://localhost:5173`. The Vite proxy forwards `/api` requests to the Flask backend on port `5001`.

## API examples

Health check:

```bash
curl http://localhost:5001/
```

Summarize a document:

```bash
curl -X POST http://localhost:5001/api/summarize \
  -F "file=@example.pdf" \
  -F "length=medium"
```

## Backend dependencies

The backend uses Flask, PyMuPDF, pytesseract, and Pillow. See [`backend/requirements.txt`](backend/requirements.txt) for pinned versions.
