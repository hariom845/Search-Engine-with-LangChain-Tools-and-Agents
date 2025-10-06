# 🔎 LangChain – Chat with Search

This project is an **AI-powered search assistant** built using **LangChain**, **Streamlit**, and the **Groq Llama 3.1 model**.
It allows users to ask natural language questions and get **context-aware answers** powered by web search, Wikipedia, and Arxiv tools.

---

## 🚀 Features

* 💬 Interactive **chat-based interface** (Streamlit)
* 🔍 Integrated **search tools**:

  * **DuckDuckGoSearchResults** for general web information
  * **WikipediaQueryRun** for encyclopedic summaries
  * **ArxivQueryRun** for scientific research papers
* ⚙️ **LangChain Agents** (ReAct pattern): the model decides *which tool to use* for each query
* 🧠 Uses **Hugging Face embeddings** and **FAISS** for vector operations (extendable for RAG)
* 🔑 Uses **Groq API (Llama-3.1-8B-Instant)** for fast and efficient reasoning
* 🧩 Live reasoning trace via **StreamlitCallbackHandler** (shows the agent’s thoughts & actions)

---

## 🧠 Architecture Overview

```
User Query ──► Streamlit UI
               │
               ▼
           LangChain Agent
               │
      ┌────────┼────────────┐
      ▼        ▼            ▼
  Wikipedia   Arxiv       Web Search
      │        │            │
      └────────┼────────────┘
               ▼
            LLM (Groq)
               │
               ▼
         Final Answer
```

---

## 🧰 Tech Stack

| Component                         | Description                                |
| --------------------------------- | ------------------------------------------ |
| **LangChain**                     | Framework for building LLM apps            |
| **Groq (Llama 3.1)**              | Fast, low-latency LLM used for reasoning   |
| **Streamlit**                     | Web-based UI for interactive chat          |
| **DuckDuckGoSearchResults**       | Web search API                             |
| **WikipediaQueryRun**             | Wikipedia data access                      |
| **ArxivQueryRun**                 | Research paper summaries                   |
| **FAISS + HuggingFaceEmbeddings** | Semantic similarity and text vectorization |
| **dotenv**                        | Environment variable management            |

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/langchain-chat-with-search.git
cd langchain-chat-with-search
```

### 2️⃣ Create a Virtual Environment

```bash
python -m venv venv
source venv/bin/activate      # Mac/Linux
venv\Scripts\activate         # Windows
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

Example dependencies:

```
streamlit
langchain
langchain-community
langchain-groq
langchain-huggingface
faiss-cpu
python-dotenv
```

### 4️⃣ Add Environment Variables

Create a `.env` file in the project root:

```
HF_TOKEN=your_huggingface_token
GROQ_API_KEY=your_groq_api_key
```

---

## ▶️ Run the App

Start the Streamlit app:

```bash
streamlit run app.py
```
## 💬 Example Queries

* “Who won the Nobel Prize in Physics 2024?”
* “Find papers about diffusion models from Arxiv.”
* “Summarize machine learning from Wikipedia.”
* “What’s the GDP growth rate of India in 2023?”

---

## 🧩 How It Works Internally

1. The user’s message is captured in Streamlit.
2. The **LangChain Agent** (ReAct pattern) sends the query to the **LLM**.
3. The LLM decides which **tool** (search, Wikipedia, or Arxiv) to use.
4. The tool executes and returns an **Observation**.
5. The LLM uses that observation to produce the **Final Answer**.
6. The StreamlitCallbackHandler displays the reasoning and result in the chat UI.

---

## 🛠️ Customization

You can:

* Add more tools (SQL, Calculator, RetrievalQA)
* Swap out the LLM (OpenAI, Anthropic, Gemini)
* Integrate your own vector database (Pinecone, Chroma, Weaviate)
* Log user interactions for analytics

---

## 📄 Example Output

**User:** What is machine learning?
**AI:** Machine learning is a field of artificial intelligence that enables systems to learn from data and improve performance over time without explicit programming.
*(Source: Wikipedia)*

---