# Corrective RAG Agent with LangGraph & Gemini

This project implements a Corrective Retrieval-Augmented Generation (CRAG) agent using LangChain, LangGraph, Google Gemini models, the Chroma vector database, and Tavily Search.

The agent answers questions based on information retrieved from specific web pages. It includes a crucial self-correction mechanism: it first grades the relevance of the retrieved information. If the information isn't relevant, the agent rewrites the question for better web search, queries the Tavily API, and then generates an answer based on the web results.

## Key Concepts

* **RAG (Retrieval-Augmented Generation):** Enhancing LLM answers by first retrieving relevant text from a knowledge source and providing it as context.
* **CRAG (Corrective RAG):** Improving RAG by adding a step to evaluate the relevance of retrieved context. If context is irrelevant, corrective actions (like web search) are taken.
* **LangGraph:** A library for building robust, stateful AI applications by defining workflows as graphs with nodes (steps) and edges (transitions), including conditional logic.
* **Google Gemini:** The family of large language models used for generation, relevance grading, and question rewriting. The free tier via Google AI Studio is utilized.
* **ChromaDB:** An open-source vector database used to store and retrieve text chunks based on semantic similarity.
* **Tavily Search:** An API optimized for providing LLMs with real-time web search results.

***

## Workflow

The LangGraph implementation follows these steps:

1.  **Retrieve:** Fetch relevant text chunks from a pre-populated ChromaDB vector store based on the user's question.
2.  **Grade Documents:** Use Gemini to evaluate each retrieved chunk for relevance to the question (output: "yes" or "no").
3.  **Decide:**
    * If **any** retrieved document is marked **irrelevant** ("no"), proceed to **Transform Query**.
    * If **all** retrieved documents are marked **relevant** ("yes"), proceed directly to **Generate**.
4.  **(Corrective Path) Transform Query:** If triggered, use Gemini to rewrite the original question into a clearer, web-search-friendly version.
5.  **(Corrective Path) Web Search:** Use the Tavily Search API to get results for the (potentially transformed) query.
6.  **Generate:** Use Gemini, providing the relevant documents (either from ChromaDB or Tavily) as context, to generate the final answer.


***

## Setup

### Prerequisites

* Python 3.9+
* `uv` (or `pip`) package manager installed.
* A Google AI API Key (obtainable for free from [Google AI Studio](https://aistudio.google.com/)).
* A Tavily API Key (obtainable with a free tier from [Tavily AI](https://tavily.com/)).

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/Varad-Thikekar/corrective-rag-agent
    cd corrective-rag-agent
    ```

2.  **Create and Activate Virtual Environment:**
    ```bash
    # Using uv (recommended)
    uv venv
    source .venv/bin/activate  # On Windows: .venv\Scripts\activate

    # Or using Python's venv
    # python -m venv .venv
    # source .venv/bin/activate  # On Windows: .venv\Scripts\activate
    ```

3.  **Install Dependencies:**
    ```bash
    uv pip install langchain langchain-core langchain-community langchain-google-genai langchain-text-splitters langchain-hub chromadb beautifulsoup4 python-dotenv tavily-python langgraph ipython langchain-tavily pydantic
    ```
    *(If using pip, replace `uv pip install` with `python -m pip install`)*

### Environment Variables

Create a file named `.env` in the project root directory. Add your API keys:

```dotenv
GOOGLE_API_KEY="YOUR_GOOGLE_AI_API_KEY_HERE"
TAVILY_API_KEY="YOUR_TAVILY_API_KEY_HERE"

# Optional: For LangSmith Tracing (if you use LangSmith)
# LANGSMITH_API_KEY="YOUR_LANGSMITH_API_KEY"
# LANGSMITH_TRACING="true"
# LANGSMITH_ENDPOINT="[https://api.smith.langchain.com](https://api.smith.langchain.com)"
# LANGSMITH_PROJECT="Corrective RAG Project" # Or your preferred name