# Intelligent Document Question Answering System (RAG + LLM)

## Description

**Intelligent Document Question Answering System (RAG + LLM)** is a local Streamlit web application that lets users upload a PDF document and ask context-aware questions grounded in its contents. It extracts text with `PyPDF2`, splits it into overlapping chunks, encodes chunks into embeddings using `SentenceTransformer` (`all-MiniLM-L6-v2`), indexes them in a `FAISS` (`IndexFlatL2`) vector store for semantic retrieval, and passes only the top matching chunks to a local **Ollama** model (`llama3`) so answers stay anchored to the uploaded PDF.

## Install Python dependencies:
pip install streamlit PyPDF2 faiss-cpu numpy requests sentence-transformers

ollama pull llama3
ollama list

## Project Flow


```text
PDF Upload
  -> Extract Text (PyPDF2)
  -> Split into Overlapping Chunks
  -> Embed Chunks (all-MiniLM-L6-v2)
  -> Index Vectors (FAISS IndexFlatL2)
  -> Embed Question & Retrieve Top-K Chunks
  -> Generate Grounded Answer (Ollama)
  ```

## Starting Streamlit
streamlit run Intell_Document_QA.py


## How to Use the Project
Open the app at the Streamlit URL shown in your terminal.

Go to the Upload PDF tab and upload a text-based PDF (scanned image-only PDFs without an OCR text layer will not yield readable text).

Review extraction & indexing:

Check the preview of the extracted text.

Confirm the chunk count and FAISS vector database status message.

Ask a question:

Type your question in Enter Your Question.

The app retrieves the top-matching chunks (top_k=3) and sends them as context to Ollama.

Read the generated answer (if the context lacks the answer, the prompt instructs the model to say it could not find it in the PDF).

Explore supporting tabs:

Project Flow: View the end-to-end RAG pipeline diagram.

Technical Concepts: Review PDF chunking, embeddings, FAISS search, RAG, and prompt engineering notes.
