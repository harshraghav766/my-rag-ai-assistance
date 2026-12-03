# RAG AI Teaching Assistant

A local retrieval-augmented question-answering project intended to help users ask questions about supplied course material. The project is part of my applied-AI learning work alongside my Data Analyst portfolio.

## Project idea

A user supplies learning material, the application prepares searchable chunks, and a retrieval step finds relevant context for a question. A language model then uses that context to draft an answer.

## High-level RAG flow

```text
Course material
      |
      v
Text extraction and chunking
      |
      v
Embeddings and vector index
      |
      v
Retrieve relevant passages
      |
      v
Language model response
```

## Technologies

The project has been developed around these tools:

- **Python** — application logic
- **Streamlit** — user interface
- **Ollama** — local model runtime
- **FAISS** — vector similarity search

The exact model name, dependency versions, entry-point file and setup commands should be checked against the current repository files before running the application. This README avoids guessing those details.

## Intended usage

1. Prepare course material that you are permitted to use.
2. Run the project in the environment configured for your machine.
3. Load the material through the application.
4. Ask a question grounded in the supplied material.
5. Verify the answer against the original source before using it.

## Responsible use and limitations

- Retrieval can miss relevant passages, especially when PDFs have poor text extraction or unusual layouts.
- A language model can still produce an unsupported answer; do not assume every response is guaranteed to come only from the source.
- Check important answers against the original course material.
- Do not upload copyrighted or confidential course documents unless you have permission.
- Local inference depends on available RAM, storage and the model selected.

## Roadmap

- Document the exact install and run commands from the current source files.
- Add a dependency file with tested package versions.
- Display retrieved source passages alongside answers.
- Add a small set of sample questions and expected source references.
- Add clear handling for scanned PDFs, empty files and unsupported formats.

## Author

Harshit Kumar
