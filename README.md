# 🧠 Smart Document Retrieval with LangChain

A hands-on walkthrough of building a **Retrieval-Augmented Generation (RAG)** pipeline using **LangChain**, **FAISS**, and **OpenAI's GPT models**. This project demonstrates how to semantically search documents and generate answers grounded in retrieved context.

---

## 🚀 What the code covers?

- How to load and index documents using FAISS
- How to perform semantic similarity search
- How to build a LangChain retriever → prompt → LLM pipeline
- How to use the "stuff" strategy to combine retrieved chunks
- How to invoke the full RAG chain with a user query

---

## 🧱 Project Structure
smart_document_retrieval_with_langchain
├── Smart_Document_Retriever.ipynb   # Jupyter notebook with the full RAG pipeline walkthrough
├── requirements.txt                 # Python dependencies for LangChain, FAISS, OpenAI, etc.
├── .env                             # Environment variables (e.g., OpenAI API key) — not invoked directly in  notebook
├── .gitignore                       # Excludes venv/, .ipynb_checkpoints/, and other unnecessary files from version control
└── README.md                        # Project overview, setup instructions, and teaching notes

## 🧱 Project Structure
smart_document_retrieval_with_langchain
├── Smart_Document_Retriever.ipynb  
├── requirements.txt                 
├── .env                             
├── .gitignore                       
└── README.md                        
