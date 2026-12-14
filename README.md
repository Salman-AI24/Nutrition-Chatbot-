Nutrition Chatbot — RAG + Generative AI
A document-grounded nutrition question-answering assistant built as an AI/ML portfolio project. The application lets users upload nutrition PDF documents and ask questions about their contents. It uses Retrieval-Augmented Generation (RAG) to retrieve relevant passages before generating an answer.
Project Overview
Many general-purpose chatbots can produce answers that sound confident but are not grounded in a user's own reference material. This project addresses that problem by building a small knowledge base from uploaded nutrition PDFs and retrieving relevant text before answering a question.

The system is designed as an educational demonstration of a practical Generative AI workflow. It is not a medical device and does not replace a qualified doctor or registered dietitian.
Main Features
- Upload one or more nutrition PDF documents through a Streamlit interface.
- Extract text from PDF pages using PyPDF.
- Split extracted text into overlapping chunks for retrieval.
- Convert text chunks into semantic vectors using Sentence Transformers (all-MiniLM-L6-v2).
- Store and search embeddings with FAISS.
- Retrieve the most relevant passages for each user question.
- Generate context-grounded answers using a Groq-hosted Llama model when an API key is configured.
- Display source filenames and excerpts to make retrieved context easier to inspect.
- Provide a fallback response with retrieved excerpts when the Groq API key is not configured.
Architecture and Workflow
1. Document upload: The user uploads nutrition PDFs.
2. Text extraction: PyPDF extracts readable text from each document.
3. Chunking: The text is divided into smaller, overlapping passages.
4. Embedding generation: Sentence Transformers converts each passage into a vector.
5. Vector indexing: FAISS stores the vectors for similarity search.
6. Question retrieval: The user's question is embedded and compared with stored vectors.
7. Answer generation: Retrieved passages are supplied as context to the Groq Llama model.
8. Source display: The app shows the source filenames and short excerpts.
Nutrition PDF files
       |
       v
   PDF extraction
       |
       v
 Text chunking
       |
       v
 Sentence Transformers
    (embeddings)
       |
       v
    FAISS index
       ^
       |
User question -> query embedding -> similarity search
                                      |
                                      v
                               Retrieved context
                                      |
                                      v
                                Groq / Llama
                                      |
                                      v
                                  Answer
Technology Stack
Technology	Purpose
Python	Main programming language
Streamlit	Web-based user interface
PyPDF	PDF text extraction
Sentence Transformers	Text embedding generation
all-MiniLM-L6-v2	Pre-trained embedding model
FAISS	Vector storage and similarity search
Groq API	LLM inference
Llama	Context-based answer generation
NumPy	Vector and metadata handling


Repository Structure
nutrition-chatbot/
├── app.py                 # Streamlit application and chat interface
├── nutrition_rag.py       # PDF processing, chunking, embeddings, FAISS retrieval, and LLM response
├── requirements.txt       # Python dependencies
├── .env.example           # Example environment configuration
├── .gitignore             # Files and folders excluded from Git
├── LICENSE                # Project usage and copyright notice
└── README.md              # Project documentation
Installation and Setup
1. Clone the repository
git clone https://github.com/Salman-AI24/Nutrition-Chatbot-.git
cd Nutrition-Chatbot-
2. Create a virtual environment
python -m venv .venv
Activate it:

Windows
.venv\Scripts\activate
macOS / Linux
source .venv/bin/activate
3. Install dependencies
pip install -r requirements.txt
4. Configure the Groq API key
Copy .env.example to .env and add your own Groq API key:
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=llama-3.3-70b-versatile
Keep .env private. Do not upload API keys or secrets to GitHub.
5. Run the application
streamlit run app.py
Open the local URL shown in the terminal, upload nutrition PDFs, click Index uploaded PDFs, and ask questions in the chat interface.
Example Questions
- What are common food sources of dietary fibre in the uploaded documents?
- What does the reference material explain about hydration?
- Summarize the document's guidance about balanced meals.
- Which uploaded document contains information about carbohydrates?
The answer quality depends on the content and quality of the PDFs provided.
Current Limitations
- Scanned or image-only PDFs may not produce extractable text; OCR is not included.
- The vector index is stored locally and is not a hosted multi-user database.
- Generated answers depend on retrieved passages and the configured LLM.
- This project is for learning and demonstration, not diagnosis or personalized medical treatment.
Future Improvements
- Add OCR support for scanned PDFs.
- Add document metadata filters and per-document management.
- Build a question-answer evaluation dataset to measure retrieval quality.
- Add conversation memory and user feedback.
- Add automated tests and error handling for malformed PDFs.
- Deploy the application using Streamlit Community Cloud or another hosting platform.
Author
Salman Shamim
License
See the LICENSE file for the project's usage and copyright terms.
