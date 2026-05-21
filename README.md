# WikiQuiz — AI-Powered Wikipedia Quiz Generator

An AI-powered full-stack application that generates quizzes automatically from Wikipedia article URLs using Large Language Models (LLM). Built as part of a Fullstack Developer Assessment.

## Project Objective

The system accepts a Wikipedia article URL, scrapes the article content, and generates an intelligent quiz using Google Gemini via LangChain.

The application contains two tabs:

### Tab 1 — Generate Quiz
- Input Wikipedia article URL
- Extract article content using BeautifulSoup
- Generate AI-based quiz (5–10 questions)
- Display:
  - Question text
  - Multiple-choice options (A–D)
  - Correct answer
  - Explanation
  - Difficulty level
- Suggest related Wikipedia topics

### Tab 2 — Quiz History
- View previously generated quizzes
- Open full quiz details in modal
- Reuse structured quiz UI

---

## Features

✅ AI-powered quiz generation using Gemini LLM  
✅ Wikipedia HTML scraping using BeautifulSoup  
✅ Quiz difficulty levels (Easy / Medium / Hard)  
✅ Related topics recommendation  
✅ Entity extraction:
- People
- Organizations
- Locations

✅ Quiz history storage  
✅ Interactive Take Quiz mode with scoring  
✅ URL preview support  
✅ Caching for duplicate URLs  

---

## Tech Stack

### Backend
- Python
- FastAPI
- SQLAlchemy
- LangChain
- Google Gemini API
- BeautifulSoup4

### Frontend
- React (Vite)
- Axios
- CSS

### Database
- PostgreSQL (Supported)
- SQLite (Used for local testing)

---

## Project Structure

```txt
wiki-quiz-generator/
│
├── backend/
│   ├── app/
│   │   ├── routers/
│   │   ├── main.py
│   │   ├── models.py
│   │   ├── database.py
│   │   ├── scraper.py
│   │   ├── llm_service.py
│   │   └── crud.py
│   │
│   ├── requirements.txt
│   └── .env
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── api.js
│   │
│   ├── package.json
│   └── .env.local
│
├── sample_data/
├── screenshots/
└── README.md
Installation & Setup
Prerequisites

Install:

Python 3.10+
Node.js 18+
Git
Google Gemini API Key
Backend Setup
1. Clone Repository
git clone https://github.com/gattujahnavi/wiki-quiz-generator.git
cd wiki-quiz-generator/backend
2. Create Virtual Environment
Windows
python -m venv venv
venv\Scripts\activate
3. Install Dependencies
pip install -r requirements.txt
4. Create .env
DATABASE_URL=sqlite:///./wikiquiz.db

GEMINI_API_KEY=your_gemini_api_key

CORS_ORIGINS=http://localhost:5173
5. Run Backend
python -m uvicorn app.main:app --reload --port 8000

Backend:

http://localhost:8000

API Docs:

http://localhost:8000/docs
Frontend Setup

Open new terminal:

cd frontend
npm install

Create .env.local

VITE_API_URL=http://localhost:8000

Run frontend:

npm run dev

Frontend URL:

http://localhost:5173
API Endpoints
Generate Quiz
POST /api/generate

Example Request:

{
  "url": "https://en.wikipedia.org/wiki/Alan_Turing"
}

Returns:

Summary
Quiz Questions
Key Entities
Related Topics
History
GET /api/history

Returns previously generated quizzes.

Details
GET /api/history/{quiz_id}

Returns full quiz details.

Sample Tested URLs
https://en.wikipedia.org/wiki/Alan_Turing
https://en.wikipedia.org/wiki/Python_(programming_language)
https://en.wikipedia.org/wiki/Mahatma_Gandhi
Screenshots

The screenshots/ folder contains:

Quiz Generation Page
Take Quiz Mode
History Tab
Details Modal
Prompt Templates

Prompt templates used for quiz generation and related-topic extraction are available in:

backend/app/llm_service.py
Local Testing

Tested locally by:

Running FastAPI backend
Running React frontend
Providing Wikipedia URLs
Generating quizzes
Verifying:
Quiz generation
Difficulty levels
History tab
Details modal
Take quiz mode