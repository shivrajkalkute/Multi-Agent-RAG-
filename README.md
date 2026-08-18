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

🧰 Tech Stack
Python Streamlit LangChain LangGraph Groq LLMs Google Generative AI ChromaDB Tavily Search API

📦 Installation & Setup
1. Clone the Repository
git clone https://github.com/shivrajkalkute/Multi-Agentic-RAG.git
cd Multi-Agentic-RAG
2. Create a Virtual Environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
3. Install Dependencies
pip install -r requirements.txt
Requires Python 3.9+
4. Set Up API Keys
Create a .streamlit/secrets.toml file in the project root:
LANGCHAIN_API_KEY = "your_langchain_api_key"
TAVILY_API_KEY = "your_tavily_api_key"
GOOGLE_API_KEY = "your_google_api_key"
GROQ_API_KEY = "your_groq_api_key"
Get free API keys from: LangChain · Tavily · Google AI Studio · Groq
5. Run the Application
streamlit run app.py

💡 Usage
Configure Knowledge Sources — add URLs and/or upload PDF/DOCX/TXT files in the sidebar, then click "Apply Parameters & Update Knowledge."
Chat — ask a question; the query is routed through the agent graph and answered.
Inspect — expand "Execution Details" to see the workflow diagram, logs, and sources used for each response.
Reset — use "Clear Chat History" to start a fresh session.


📁 Project Structure
Multi-Agentic-RAG/
├── app.py              # Main Streamlit app + LangGraph agent workflow
├── requirements.txt    # Python dependencies
├── .gitignore
├── LICENSE
└── README.md


🧩 Customization
Add More Agents — extend the graph with new nodes and routing logic in app.py.
Swap LLMs — change the model/provider inside the agent functions.
Add Tools — plug in additional retrieval or search tools.


📄 License
This project is licensed under the MIT License.

🙏 Acknowledgements
LangChain · LangGraph · Streamlit · Groq · Tavily · Google Generative AI

👤 Author
Shivraj Kalkute — AI/ML Engineer
GitHub · LinkedIn
