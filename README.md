# AI_PDF_Chatbot
# AI PDF Document Chatbot

An AI-powered PDF chatbot built using Python, Google Gemini, FAISS, and Streamlit.

The goal of this project is to allow users to upload PDF documents and ask questions about their content using Retrieval-Augmented Generation (RAG).

## Project Overview

This project uses RAG to retrieve relevant information from PDF documents and generate answers using Google's Gemini models.

### Technologies Used

- Python 3.13
- Google Gemini API
- Streamlit
- FAISS
- NumPy
- PyPDF
- python-dotenv

## Project Architecture

The planned application workflow is:

1. Upload a PDF document.
2. Extract text from the PDF.
3. Divide the extracted text into smaller chunks.
4. Generate embeddings using Gemini.
5. Store embeddings in a FAISS vector index.
6. Convert the user's question into an embedding.
7. Retrieve relevant document chunks using FAISS.
8. Send the retrieved context and question to Gemini.
9. Generate an answer based on the document.

## Current Project Progress

### Completed

- Python development environment setup.
- Gemini API configuration and testing.
- PDF text extraction using PyPDF.
- Text chunking with overlapping sections.
- Text embeddings using Gemini.
- FAISS vector index creation.
- Semantic search implementation.
- RAG-based answer generation.
- Initial Streamlit application setup.
- Local Gemini integration code added to Streamlit.

### In Progress

- Integrating the complete RAG pipeline into Streamlit.
- PDF upload interface.
- Interactive chatbot and chat history.
- Application testing and improvements.

## Project Structure

```text
AI_PDF_Chatbot/
│
├── app.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the project folder

```bash
cd AI_PDF_Chatbot
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

Windows PowerShell:

```bash
.\venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure the Gemini API key

Create a `.env` file in the project directory:

```text
GEMINI_API_KEY=your_gemini_api_key
```

Never share or upload your API key.

### 7. Run the application

```bash
streamlit run app.py
```

The application will run locally in your browser.

## Learning Objectives

Through this project, I am exploring:

- Retrieval-Augmented Generation (RAG).
- Large Language Models (LLMs).
- Text embeddings and semantic search.
- Vector databases and FAISS.
- PDF processing.
- Python application development.
- Streamlit application development.

## Future Improvements

- Complete PDF chatbot interface.
- Support multiple PDF documents.
- Improve document retrieval.
- Add conversation history.
- Deploy the application online.

## Project Status

Currently under development.

