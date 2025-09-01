Rag with Memory is an application utilizing the Llama 2 7b chat model to perform Retrieval-Augmented Generation (RAG) on uploaded documents within a conversational interface. The app incorporates short-term memory by summarizing previous K exchanges into a single coherent conversation, enhancing follow-up interactions. The system is inspired by LangChain's memory utilities and employs a powerful, NumPy-based document database from Vlite.

A user-friendly interface allows easy prompt customization and experimentation with key text generation parameters. Additionally, a token usage tracker is displayed on the UI for transparency during sessions.

Table of Contents
Installation

Usage

Features

Contributing

License

Contact

Installation
To set up Rag with Memory:

bash
git clone https://github.com/shreyansh-245/RAG-Based-chat-with-memory
cd rag-with-memory
streamlit run app.py
Be sure to add your HuggingFace token in the .env file.

Open the application in your browser.

Upload a document to enable RAG processing.

Interact in the chat interface and explore memory features.

Adjust prompts and text generation parameters through the UI.

Features
RAG processing for uploaded documents using a NumPy/Vlite backend.

Conversational environment with short-term session memory.

UI-driven prompt and parameter customization.

Real-time token count tracking in the user interface.

Email- connectwithshreyansh24@gmail.com


