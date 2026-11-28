# Text Summarization Using T5

An AI-powered Text Summarization application built using Python, FastAPI, and the T5 (Text-to-Text Transfer Transformer) model.

## Features
- Summarizes lengthy text into concise summaries.
- Uses a pretrained/fine-tuned T5 model.
- Simple and user-friendly web interface.
- FastAPI backend for text summarization.

## Technologies Used
- Python
- FastAPI
- Hugging Face Transformers
- PyTorch
- T5 Model
- HTML, CSS, JavaScript

## Project Structure
- `app.py` – FastAPI application
- `index.html` – Web interface
- `saved_summary_model/` – Trained model and tokenizer files

## How to Run Locally

1. Clone the repository.
2. Create a virtual environment:
   `python -m venv venv`
3. Activate it:
   `.\venv\Scripts\Activate.ps1`
4. Install dependencies:
   `pip install -r requirements.txt`
5. Start the application:
   `uvicorn app:app --reload`
6. Open `http://127.0.0.1:8000/` in your browser.