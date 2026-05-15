# Multi-PDF RAG Chatbot

A chatbot that answers questions from uploaded PDF and DOCX files
using LangChain, FAISS, and Groq LLaMA-3.3.

## Tech Stack
- LangChain
- FAISS
- Google Generative AI Embeddings
- Groq LLaMA-3.3-70b
- Streamlit

## Features
- Upload multiple PDF and DOCX files
- Ask questions based on uploaded documents
- Real-time conversational Q&A interface

## How to Run
1. Clone this repository
2. Create a .env file with your API keys:
   GOOGLE_API_KEY=your_key_here
   GROQ_API_KEY=your_key_here
3. Install dependencies: pip install -r requirements.txt
4. Run: streamlit run app.py