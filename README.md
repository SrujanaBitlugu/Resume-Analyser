# 📄 Smart Resume Analyzer & Job Matcher

A full-stack, AI-powered Resume Analysis and ATS (Applicant Tracking System) Compatibility Scoring platform. The platform parses candidate resumes (PDF/DOCX), evaluates them against job descriptions using TF-IDF cosine similarity and skill matching, and provides actionable recommendations, dashboard analytics, and an AI Career Assistant chatbot.

---

## 🌟 Features

- 📄 **Resume Parsing**: Automatically extracts text, contact information, sections, and technical skills from PDF and DOCX files.
- 🎯 **ATS Compatibility Scoring**: Calculates a weighted score based on:
  - **45%** Text Cosine Similarity (TF-IDF vectorizer).
  - **45%** Skill Coverage vs. Job Description requirements.
  - **10%** Structural Resume Layout completeness.
- 💡 **Actionable Feedback**: Highlights missing skills, suggests section additions, and provides strong action verbs.
- 📊 **Interactive Dashboard**: Visual breakdown of score distribution, past analysis history, and performance metrics.
- 🛡️ **Role-Based Access Control**:
  - **Candidate Portal**: Upload resumes, compare with JDs, view detailed reports and history.
  - **Admin Panel**: Manage registered users, system analytics, and system-wide reports.
- 🤖 **AI Career Chatbot**: Built-in career advisor to assist with interview prep, resume layout tips, and skill development.

---

## 🏗️ Tech Stack

### Backend
- **Framework**: Python 3.10+ / Flask
- **Database**: SQLite3
- **Authentication**: JWT (JSON Web Tokens) with standard SHA256 password hashing
- **NLP / ML**: `scikit-learn` (TF-IDF Vectorizer & Cosine Similarity), `PyPDF2`, `pdfplumber`, `python-docx`
- **CORS**: `flask-cors`

### Frontend
- **Framework**: React 18 (Vite)
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Data Visualization**: Recharts / Chart.js
- **Routing**: React Router v6
- **HTTP Client**: Axios

---

## 🚀 Quick Start Guide

### Prerequisites
- **Python**: 3.10 or higher
- **Node.js**: v18 or higher (v20+ recommended)
- **npm**: 9+

---

### 1. Backend Setup

```bash
# Navigate to backend directory
cd backend

# (Optional) Create virtual environment
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start the Flask API server (runs on http://localhost:5000)
python start.py
```

---

### 2. Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install node dependencies
npm install

# Start Vite development server (runs on http://localhost:5173)
npm run dev
```

---

## 📡 REST API Reference

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Register a new Candidate or Admin user | No |
| `POST` | `/api/auth/login` | Authenticate user and receive JWT token | No |
| `GET` | `/api/auth/me` | Fetch current authenticated user profile | Yes |
| `POST` | `/api/upload-resume` | Upload a PDF/DOCX resume file | Yes |
| `POST` | `/api/analyze` | Submit resume & job description for ATS analysis | Yes |
| `GET` | `/api/reports` | Fetch candidate's analysis history | Yes |
| `GET` | `/api/reports/:id` | Fetch specific report details | Yes |
| `GET` | `/api/dashboard/stats` | Fetch aggregate metrics for user dashboard | Yes |
| `POST` | `/api/chat` | AI Career Assistant endpoint | No |
| `GET` | `/api/admin/users` | List all system users (Admin only) | Yes (Admin) |
| `GET` | `/api/admin/stats` | System-wide statistics (Admin only) | Yes (Admin) |

---

## 📂 Project Structure

```
Project-1/
├── backend/
│   ├── app.py                   # Main Flask application factory & routes registration
│   ├── config.py                # App environment configuration & secrets
│   ├── start.py                 # Server startup entry point
│   ├── requirements.txt         # Python dependencies
│   ├── smart_resume.db          # SQLite database file
│   ├── models/
│   │   └── database.py          # Database helper functions & schema initialization
│   ├── resume_parser/
│   │   ├── parser.py            # PDF/DOCX text & skill extraction
│   │   └── analyzer.py          # TF-IDF Cosine similarity & ATS scoring
│   ├── routes/
│   │   ├── admin_routes.py      # Admin panel management endpoints
│   │   ├── analysis_routes.py   # Resume upload, ATS analysis & report endpoints
│   │   ├── auth_routes.py       # JWT registration & login endpoints
│   │   ├── chat_routes.py       # Career chatbot assistant route
│   │   └── resume_routes.py     # Resume metadata management
│   └── utils/
│       └── auth.py              # Password hashing & JWT token verification helpers
├── database/
│   ├── schema.sql               # Database creation script
│   └── seed.sql                 # Initial seed data for testing
├── frontend/
│   ├── src/
│   │   ├── components/          # Reusable UI components (Navbar, Sidebar, Chatbot, etc.)
│   │   ├── pages/               # Application pages (Home, Login, Dashboard, Upload, etc.)
│   │   ├── services/            # Axios API & Auth services
│   │   ├── App.jsx              # Main React routing container
│   │   └── main.jsx             # React entry point
│   ├── package.json             # Frontend dependencies & scripts
│   └── vite.config.js           # Vite development server configuration
└── README.md                    # Project documentation
```

---

## 🧪 Testing

Run backend automated unit and integration tests:

```bash
cd backend
pytest tests/
```

---

## 🌐 Deploying to Vercel

### Step 1: Deploy Frontend on Vercel
1. Push your repository to **GitHub**.
2. Go to [vercel.com](https://vercel.com) and click **"Add New Project"**.
3. Import your repository and set the **Root Directory** to `frontend`.
4. Vercel will automatically detect **Vite**:
   - **Framework Preset**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
5. Under **Environment Variables**, add:
   - `VITE_API_URL`: `https://your-backend-api-url.com/api` (URL of your live Flask API)
6. Click **Deploy**.

[`frontend/vercel.json`](file:///c:/Users/Dell/OneDrive/Documents/Project-1/frontend/vercel.json) has been configured to automatically support client-side routing on Vercel.
