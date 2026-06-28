# 🏛️ Government Scheme Chatbot

An AI-powered Government Scheme Recommendation System that helps citizens discover government schemes based on their profile and queries.

The application combines **Semantic Search (FAISS)**, **Rule-Based Eligibility Checking**, and **Retrieval-Augmented Generation (RAG)** using **Groq LLM** to provide accurate, personalized, and multilingual responses.

---

## 🚀 Features

- 🔐 Secure JWT Authentication
- 👤 User Profile Management
- 🎯 Personalized Government Scheme Recommendations
- ✅ Eligibility Checker
- 🤖 AI Chat Assistant (RAG)
- 🌍 Multilingual Support
  - English
  - Hindi
  - Telugu
  - Tamil
- 🔍 Semantic Search using FAISS
- 🌐 Automatic Web Search Fallback
- 📂 Browse Schemes by Category
- ⚡ Streaming AI Responses
- 🧪 Automated Backend Testing

---

## 🛠 Tech Stack

### Frontend
- Next.js 15
- TypeScript
- Tailwind CSS

### Backend
- FastAPI
- SQLAlchemy
- SQLite / PostgreSQL

### AI & Search
- Groq LLM
- FAISS
- Sentence Transformers

### Authentication
- JWT
- PBKDF2 Password Hashing

### Testing
- Pytest

---

## 🏗 Project Architecture

```text
User
   │
   ▼
Next.js Frontend
   │
   ▼
FastAPI Backend
   │
   ├──────── Authentication (JWT)
   ├──────── User Profile
   ├──────── Recommendation Engine
   ├──────── Eligibility Checker
   ├──────── Semantic Search (FAISS)
   └──────── Groq LLM (RAG)
                 │
                 ▼
          Government Scheme Dataset
```

---

## 📁 Project Structure

```text
Government_Scheme_Chatbot/

│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── tests/
│   └── .env.example
│
├── frontend/
│   ├── app/
│   ├── components/
│   └── next.config.ts
│
├── dataset/
│   └── govt_schemes.csv
│
├── model/
│   ├── scheme_index.faiss
│   └── scheme_embeddings.npy
│
└── README.md
```

---

# ⚙️ Installation

## 1. Clone Repository

```bash
git clone https://github.com/yourusername/Government_Scheme_Chatbot.git

cd Government_Scheme_Chatbot
```

---

## 2. Backend Setup

```bash
python -m venv venv

# Windows
venv\Scripts\activate

pip install -r backend/requirements.txt
```

Create `.env`

```env
JWT_SECRET=your_secret_key

GROQ_API_KEY=your_api_key

GROQ_MODEL=llama-3.3-70b-versatile
```

Run Backend

```bash
uvicorn backend.main:app --reload
```

---

## 3. Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

Application runs at

```
http://localhost:3000
```

---

# 💬 Chat Features

### ✔ Semantic Search

Searches the FAISS vector database for the most relevant schemes.

### ✔ AI Chat

Uses Groq LLM with Retrieval-Augmented Generation.

### ✔ Web Search Fallback

If no matching scheme exists, the chatbot automatically searches official `.gov.in` websites.

### ✔ Section Specific Answers

Supports questions like:

- Eligibility
- Benefits
- Documents Required
- Application Process

---

# 🌍 Supported Languages

| Language | Supported |
|-----------|-----------|
| English | ✅ |
| Hindi | ✅ |
| Telugu | ✅ |
| Tamil | ✅ |

---

# 🔑 API Endpoints

| Method | Endpoint |
|---------|----------|
| POST | /auth/signup |
| POST | /auth/login |
| GET | /auth/me |
| PUT | /auth/profile |
| POST | /api/search |
| POST | /api/chat |
| POST | /api/chat/stream |
| POST | /api/find-eligible |
| GET | /api/recommendations |

---

# 🧪 Testing

Run all backend tests

```bash
pytest backend/tests -v
```

---

# 📸 Screenshots

## Login Page

(Add Screenshot)

## Dashboard

(Add Screenshot)

## Chat Assistant

(Add Screenshot)

## Recommendations

(Add Screenshot)

---

# 🔮 Future Improvements

- Voice Assistant
- OCR for Government Documents
- Scheme Comparison
- Mobile Application
- Regional Language Expansion
- Admin Dashboard

---

# 👨‍💻 Author

**Mohamed Dadapeer**

GitHub: https://github.com/yourusername

LinkedIn: https://linkedin.com/in/yourprofile

---

# ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub.

---

# 📄 License

MIT License
