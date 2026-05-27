# ChatGroq + Ollama + Streamlit RAG Demo

This project demonstrates a **Retrieval-Augmented Generation (RAG)** pipeline using:
- **Streamlit** → interactive web UI
- **LangChain** → chaining prompts, loaders, and retrieval logic
- **FAISS** → vector database for fast similarity search
- **Ollama** → local embeddings (`mxbai-embed-large`)
- **Groq** → large language models (`mistral` or `llama3.2`)

---

##  Features
- Load documents from the web (`WebBaseLoader`)
- Split text into chunks (`RecursiveCharacterTextSplitter`)
- Generate embeddings with Ollama (`mxbai-embed-large`)
- Store vectors in FAISS for retrieval
- Query documents using Groq LLM (`mistral` or `llama3.2`)
- Interactive Q&A interface built with Streamlit

---

##  Project Structure

├── app.py              # Main Streamlit app
├── .env                # Placing the groq_api_key
├── requirements.txt    # Python dependencies
└── README.md           # Project guide

## code

---

## Setup Instructions

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

## 2. Install and Run Ollama
```ollam serve```

## 3. Pull required models 
```ollama pull mxbai-embed-large```


## 4. Set Groq api key in .env
```GROQ_API_KEY="your_api_key_here"```


## 5 Run the app using streamlit
```streamlit run app.py```

## Why these components?
Ollama (mxbai-embed-large) → Embedding model for document similarity search.

FAISS → Efficient vector database for fast retrieval.

Groq LLM (mistral/llama3.2) → Large language models for generating accurate answers.

LangChain → Provides document loaders, text splitters, and retrieval chains.

Streamlit → Simple, interactive UI for experimentation.
