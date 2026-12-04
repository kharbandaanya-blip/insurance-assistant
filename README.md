# Smart Insurance Policy Q&A Assistant

A Retrieval-Augmented Generation (RAG) app that lets you upload insurance policy PDFs and ask questions in plain English. Answers are generated from the retrieved policy text.

## Overview

Insurance policies are long and hard to read. This app extracts the text from a policy PDF, finds the passages most relevant to your question, and uses an LLM to explain them in a short, readable answer. You can also upload two policies and ask comparison questions.

## Features

- Upload one insurance policy PDF for Q&A, or two for side-by-side comparison
- Semantic retrieval using embeddings, not keyword matching
- Answers generated from the retrieved passages, which are shown in an expandable section so you can check them
- Interactive UI built with Streamlit

## How It Works

1. **Text extraction:** policy text is extracted from the PDF with PyPDF2.
2. **Chunking:** the text is split into fixed-size chunks of 1,500 characters.
3. **Embedding:** each chunk is embedded with Gemini `text-embedding-004` (768 dimensions).
4. **Retrieval:** the question is embedded the same way, and the top 3 chunks are selected by cosine similarity (scikit-learn).
5. **Answer generation:** the retrieved chunks and the question are sent to Gemini 2.5 Flash, which writes a short answer.
6. **Comparison mode:** relevant chunks are retrieved separately from each policy, and the LLM compares them for the question asked.

## Tech Stack

Python, Streamlit, PyPDF2, NumPy, scikit-learn, Google Generative AI (Gemini embeddings and Gemini 2.5 Flash)

## Setup

```bash
pip install -r requirements.txt
```

Add your Gemini API key to `.streamlit/secrets.toml`:

```toml
[general]
GEMINI_API_KEY = "your-key-here"
```

Run the app:

```bash
streamlit run app.py
```

## Limitations

- Fixed-size chunking can split a clause across two chunks, and chunks do not overlap.
- If an embedding call fails, that chunk is replaced with a zero vector, which can reduce retrieval quality.
- Scanned PDFs without a text layer are not supported (no OCR).
- The system has not been formally evaluated for answer accuracy.

## Possible Improvements

- Overlapping or section-aware chunking
- Retrieval evaluation on a set of labeled policy questions
- OCR support for scanned policies
