# PDF Document Assistant with RAG

This project is a Retrieval-Augmented Generation (RAG) application that allows users to chat with a PDF document. It uses Google's Gemini model for generation and ChromaDB for vector storage, wrapped in a user-friendly Gradio interface.

## Features

*   **PDF Text Extraction**: Automatically extracts and cleans text from PDF documents.
*   **Chunking & Embedding**: Splits text into manageable chunks and generates vector embeddings using `sentence-transformers`.
*   **Vector Search**: Uses ChromaDB to store and retrieve relevant document context.
*   **Context-Aware Chat**: Maintains conversation history to provide context-aware responses.
*   **AI-Powered Answers**: Utilizes Google Gemini 2.5 Flash to generate accurate answers based on the retrieved context.
*   **Interactive UI**: Provides a simple chat interface using Gradio.

## Prerequisites

*   Python 3.8 or higher
*   A Google Cloud API Key (for Gemini)

## Installation

1.  Clone the repository:
    ```bash
    git clone <your-repo-url>
    cd <your-repo-name>
    ```

2.  Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```

## Configuration

1.  Create a `.env` file in the root directory. You can use `.env.example` as a template:
    ```bash
    cp .env.example .env
    ```

2.  Open the `.env` file and update the following variables:
    ```env
    GOOGLE_API_KEY=your_actual_api_key_here
    PDF_PATH=docs/abc.pdf # Path to your PDF file
    CHROMA_DB_PATH=chroma_db             # Path to store the vector database
    ```

## Usage

1.  Open the Jupyter Notebook `chatdoc_RAG.ipynb` in VS Code or Jupyter Lab.
2.  Run all the cells in the notebook.
3.  The Gradio interface will launch. You can interact with the chatbot directly in the notebook or via the provided local URL (usually `http://127.0.0.1:7860`).

## Technologies Used

*   **Python**: Primary programming language.
*   **LangChain**: For text splitting and processing.
*   **ChromaDB**: Vector database for storing embeddings.
*   **Sentence Transformers**: For generating text embeddings (`all-MiniLM-L6-v2`).
*   **Google Generative AI (Gemini)**: LLM for generating responses.
*   **Gradio**: For the web-based chat interface.
*   **PyPDF2**: For PDF text extraction.
