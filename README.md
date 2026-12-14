# 🥗 Nutrition Chatbot
### AI-Powered Nutrition Assistant Using RAG

**Developed by Salman Shamim**

An AI-powered Nutrition Chatbot that uses **Retrieval-Augmented Generation (RAG)** to answer nutrition-related questions using information extracted from uploaded PDF documents.

## 📌 Project Overview

This project allows users to upload nutrition-related PDF documents and ask questions about their content. The system retrieves relevant information using semantic search and generates contextual answers through a Large Language Model (LLM).

It demonstrates practical implementation of Generative AI, document processing, vector embeddings, and RAG architecture.

## ✨ Key Features

- Upload nutrition-related PDF documents.
- Extract and process PDF text.
- Split documents into smaller text chunks.
- Generate embeddings using Sentence Transformers.
- Retrieve relevant information using FAISS.
- Generate AI responses using Groq API and Llama.
- Display relevant source excerpts.
- Interactive chatbot interface built with Streamlit.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core development |
| Streamlit | User interface |
| PyPDF | PDF text extraction |
| Sentence Transformers | Text embeddings |
| FAISS | Vector similarity search |
| Groq API | AI inference |
| Llama | Response generation |

## ⚙️ How It Works

1. **Upload PDF:** User uploads a nutrition document.
2. **Text Extraction:** The application extracts text from the PDF.
3. **Chunking:** Text is divided into smaller sections.
4. **Embeddings:** Text is converted into vector embeddings.
5. **Retrieval:** FAISS finds relevant document sections.
6. **Generation:** Retrieved context is sent to the Llama model through Groq.
7. **Response:** The chatbot displays an AI-generated answer with relevant source excerpts.

## 📂 Project Structure

```text
Nutrition-Chatbot/
│
├── app.py
├── nutrition_rag.py
├── requirements.txt
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

## 🚀 Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/Salman-AI24/Nutrition-Chatbot-.git
cd Nutrition-Chatbot-
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure API key**

Create a `.env` file and add:

```env
GROQ_API_KEY=your_groq_api_key
```

**5. Run the application**

```bash
streamlit run app.py
```

## 💬 Example Questions

- What are the benefits of protein?
- Which foods contain dietary fibre?
- What are the major vitamins?
- What does the document say about carbohydrates?

## 🔮 Future Improvements

- Conversation memory.
- Multiple document support improvements.
- Better source citations.
- Advanced retrieval and reranking.
- Cloud deployment.
- Improved answer evaluation.

## ⚠️ Disclaimer

This project is developed for educational purposes. Its responses are based on uploaded documents and AI-generated content. It is not a substitute for professional medical or dietary advice.

## 👨‍💻 Developer

**Salman Shamim**

Interested in Generative AI, Retrieval-Augmented Generation, Large Language Models, and AI Engineering.

---

⭐ If you find this project interesting, consider giving the repository a star.
