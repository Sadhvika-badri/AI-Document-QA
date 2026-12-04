
# AI Document Q&A System (RAG-Based)

An AI-powered Document Question Answering application built using Python and Retrieval-Augmented Generation (RAG). The system retrieves relevant information from PDF documents and generates context-based responses to user queries.

## Features

- PDF document processing using PyPDF
- Text extraction and document chunking
- Embedding generation using Hugging Face models
- Vector storage and similarity search using FAISS
- Semantic retrieval of relevant document content
- Context-based question answering using language-model components

## Technology Stack

- Python
- LangChain
- FAISS
- Hugging Face Transformers
- Sentence Transformers
- PyPDF
- Google Colab / Jupyter Notebook

## Project Structure

```text
AI-Document-QA-System/
│
├── AI_Document_QA_System.ipynb
├── ai_document_qa_system.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/sadhvika-badri/AI-Document-QA.git
   ```

2. Navigate to the project directory:

   ```bash
   cd AI-Document-QA
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Execution

Run the Python implementation:

```bash
python ai_document_qa_system.py
```

Alternatively, open `AI_Document_QA_System.ipynb` in Jupyter Notebook or Google Colab and execute the notebook cells.

## How It Works

1. Extracts text from PDF documents.
2. Splits the extracted text into manageable chunks.
3. Generates embeddings for document chunks.
4. Stores embeddings in a FAISS vector index.
5. Retrieves relevant chunks based on user queries.
6. Uses language-model components to generate context-based answers.

## Applications

- Document-based question answering
- Information retrieval from reports
- Resume and document analysis
- AI-powered knowledge assistants

## Author

**Sadhvika Badri**
