# 🤖 Advanced Multi-Agentic RAG System

[

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)

](https://www.python.org/)
[

![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B.svg)

](https://streamlit.io/)
[

![LangChain](https://img.shields.io/badge/LangChain-Agentic%20Workflow-1C3C3C.svg)

](https://www.langchain.com/)
[

![LangGraph](https://img.shields.io/badge/LangGraph-Orchestration-green.svg)

](https://www.langchain.com/langgraph)
[

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

](LICENSE)

A production-style, **self-correcting multi-agent RAG system** built with **LangGraph, LangChain, and Groq LLMs**. Unlike a standard RAG pipeline, this system routes every query through a graph of specialized agents that retrieve, reformulate, fact-check, and safety-check their own output before responding — combining internal document knowledge with real-time web search.

🔗 **Live Demo:** _[add your Streamlit Cloud link here after deployment]_
📸 **Screenshot:** _[add a screenshot or short GIF of the chat UI here]_

---

## 🧠 Why This Project

Most RAG demos stop at "retrieve chunks → generate answer." This project goes further by implementing an **agentic workflow** that mimics how a careful human researcher would work: check the question, look for the best source, verify the retrieved context is actually relevant, reformulate and retry if not, generate an answer, then fact-check and safety-check it before responding.

---

## 🚀 Key Features

- **Multi-Agent Workflow** — modular agents for routing, retrieval, query reformulation, web search, synthesis, generation, fact-checking, and safety-checking, orchestrated with LangGraph.
- **Hybrid Knowledge Sources** — ingest PDFs, DOCX, TXT files, or URLs, with automatic fallback to web search when internal knowledge is insufficient.
- **Self-Correcting Retrieval** — grades retrieved documents for relevance and reformulates the query automatically before falling back to the web.
- **Fact-Checking Agent** — extracts factual claims from generated answers and verifies them with live web search.
- **Safety-Checking Agent** — screens generated content for harmful or inappropriate material before it reaches the user.
- **Interactive Streamlit UI** — chat interface with live workflow visualization, execution logs, and a configuration sidebar.
- **Configurable Parameters** — chunk size, retriever top-K, and LLM temperature adjustable at runtime.

---

## 🛠️ Architecture & Workflow

```mermaid
flowchart TD
    Start([Start]) --> Router
    Router -->|retrieve| Retriever
    Router -->|reformulate| Reformulator
    Router -->|web_search| WebSearcher
    Router -->|clarify| Clarifier
    Router -->|generate| Generator
    Retriever --> Grader
    Grader -->|relevant| Synthesizer
    Grader -->|reformulate| Reformulator
    Grader -->|web_search| WebSearcher
    Grader -->|clarify| Clarifier
    Reformulator --> Retriever
    Reformulator -->|fallback| WebSearcher
    WebSearcher --> Synthesizer
    Synthesizer --> Generator
    Generator --> FactChecker
    FactChecker --> SafetyChecker
    SafetyChecker --> End([End])
    Clarifier --> End
