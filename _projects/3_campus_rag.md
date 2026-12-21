---
layout: page
title: Campus Knowledge Base RAG Chatbot
description: Local semantic question-answering chatbot over university documents using LangChain, Ollama, and Chroma, with retrieval evaluation.
importance: 1
category: work
github: Amo-Gideon/Campus-Knowledge-Base-RAG
---

A domain-specific question-answering chatbot I built over campus knowledge-base documents, designed to run local models without sending documents to external APIs.

### What I built
- **Document indexing pipeline:** parsed and chunked campus documents and indexed them into a **Chroma** vector database for semantic similarity search.
- **Local RAG chain:** connected retrieval to a local LLM served through **Ollama**, orchestrated with **LangChain**, to generate answers grounded in retrieved passages.
- **Evaluation pipeline:** wrote scripts to assess embedding quality and retrieval performance across test queries so retrieval errors could be measured rather than guessed.

**Stack:** Python, LangChain, Ollama, Chroma.

[View source on GitHub](https://github.com/Amo-Gideon/Campus-Knowledge-Base-RAG)
