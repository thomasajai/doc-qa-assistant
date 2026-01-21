# 📄 RAG-Based Document QA Assistant

A Python application that allows users to chat with multiple PDF documents using Natural Language Processing. It leverages OpenAI's LLMs and Vector Search to provide accurate answers based on document context.

![App Demo](demo.gif)

## 🔧 Tech Stack
* **LLM Engine:** OpenAI (GPT-3.5/4)
* **Vector Database:** FAISS (Facebook AI Similarity Search)
* **Orchestration:** LangChain
* **Frontend:** Streamlit
* **Embeddings:** OpenAI Embeddings

## 🚀 Key Features
* **Multi-Document Support:** Upload and process multiple PDFs simultaneously.
* **Context-Aware:** Uses RAG (Retrieval-Augmented Generation) to maintain context and reduce hallucinations.
* **Conversational Memory:** Retains chat history for follow-up questions.

## 🛠️ Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/thomasajai/doc-qa-assistant.git
    cd chat-with-pdfs
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Set up environment variables:**
    Create a `.env` file and add your API key:
    ```
    OPENAI_API_KEY=your_api_key_here
    ```

4.  **Run the app:**
    ```bash
    streamlit run app.py
    ```

---
*Built as part of a portfolio project exploring RAG architectures.*