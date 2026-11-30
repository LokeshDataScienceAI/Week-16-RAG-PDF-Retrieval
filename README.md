# Week 16 – RAG PDF Document Retrieval System

## Project Overview

This project demonstrates a PDF document retrieval system using **Retrieval-Augmented Generation (RAG)** concepts with LangChain and Google Gemini Embeddings.

The system loads a PDF document, extracts its content, splits the text into smaller chunks, converts the chunks into numerical embeddings, and stores them in vector databases.

It uses **ChromaDB and FAISS** to perform semantic similarity searches and retrieve relevant information from the PDF.

## Project Objectives

- Load and extract text from PDF documents.
- Split large documents into smaller text chunks.
- Generate text embeddings using Google Gemini.
- Store embeddings in ChromaDB and FAISS.
- Perform semantic similarity searches.
- Understand the differences between ChromaDB and FAISS.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| LangChain | Document processing and vector store integration |
| Google Gemini API | Text embedding generation |
| PyPDFLoader | PDF document loading |
| RecursiveCharacterTextSplitter | Text splitting |
| ChromaDB | Vector storage and retrieval |
| FAISS | Vector similarity search |
| python-dotenv | Secure API key configuration |
| Jupyter Notebook | Development environment |

## Project Workflow

1. Configure Google Gemini API key using `.env`.
2. Initialize Gemini Embeddings.
3. Load the PDF using PyPDFLoader.
4. Split PDF content into smaller text chunks.
5. Generate embeddings using Gemini.
6. Create a ChromaDB vector database.
7. Perform similarity search using ChromaDB.
8. Create a FAISS vector database.
9. Perform similarity search using FAISS.
10. Compare the retrieval results.

## Dataset / Document

**Document:** Attention Is All You Need (Research Paper)

The PDF contains 15 pages.

Source: https://arxiv.org/abs/1706.03762

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Week-16-RAG-PDF-Retrieval.git
```

Navigate to the project folder:

```bash
cd Week-16-RAG-PDF-Retrieval
```

Install the required packages:

```bash
pip install -r requirements.txt
```

## Gemini API Configuration

Create a `.env` file in the project directory:

```env
GEMINI_API_KEY=your_actual_gemini_api_key
```

Never upload your actual API key to GitHub.

## Run the Project

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Open the assignment notebook and execute the cells sequentially.

## Sample Query

```python
query = "Who are the authors of Attention Is All You Need?"
```

The system retrieves relevant PDF content using ChromaDB and FAISS.

## Assignment Results

- PDF pages loaded: 15
- Text chunks created: 52
- Gemini Embeddings: Successfully initialized
- ChromaDB: Successfully created
- ChromaDB Similarity Search: Successful
- FAISS: Successfully created
- FAISS Similarity Search: Successful

**Note:** ChromaDB was created using all 52 chunks, whereas FAISS was created using the first 15 chunks. Therefore, this assignment demonstrates both retrieval workflows but is not a controlled performance comparison.

## Key Learnings

- Understanding RAG fundamentals.
- Working with Google Gemini Embeddings.
- Loading and processing PDF documents.
- Understanding vector embeddings.
- Creating vector databases.
- Performing semantic similarity search.
- Exploring ChromaDB and FAISS.

## Future Improvements

- Build a complete RAG question-answering application.
- Integrate a Gemini chat model for answer generation.
- Support multiple PDF documents.
- Develop a user-friendly interface using Flask or Streamlit.

## Author

**Lokeshwaran R**

Aspiring Data Scientist | AI & Machine Learning Enthusiast

GitHub: https://github.com/LokeshDataScienceAI

---

⭐ If you find this project useful, feel free to star the repository!
