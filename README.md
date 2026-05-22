# 🚀 Full Stack Gen AI Job Preparation Web App

> A production-ready full-stack Gen AI web application that helps users prepare for jobs using AI — upload resumes, analyze job descriptions, identify skill gaps, and generate AI-powered interview questions and ATS-optimized resumes.

---

## 📌 Features

### 🔐 Authentication
- JWT-based secure login/signup
- Password hashing with bcrypt
- Protected routes (frontend + backend)

### 📄 Resume Processing
- Upload resume (PDF/DOCX)
- Extract text using parsing tools
- Analyze skills, experience, and keywords

### 💼 Job Description Analysis
- Paste or upload a job description
- Compare with your resume
- Detect missing skills (Skill Gap Analysis)

### 🤖 AI-Powered Features (Gemini AI)
- Generate role-based interview questions
- Create personalized answers
- Suggest resume improvements
- ATS score estimation

### 📊 ATS Resume Builder
- Optimize resume for ATS systems
- Keyword enhancement
- Format suggestions

### 🧠 Interview Preparation
- Role-based interview questions
- Technical + HR questions
- Dynamic difficulty levels

### 🌐 Web Scraping (Puppeteer)
- Extract job descriptions from URLs
- Auto-fetch job data

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React.js, Tailwind CSS / Bootstrap, Axios, React Router |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB (Mongoose) |
| **AI** | Gemini AI API (Google) |
| **Auth** | JWT, bcrypt |
| **File Uploads** | Multer |
| **Web Scraping** | Puppeteer |

---

## 📁 Project Structure

```
project-root/
│
├── client/                  # React Frontend
│   └── src/
│       ├── components/      # Reusable UI components
│       ├── pages/           # Page-level components
│       └── services/        # API service calls
│
├── server/                  # Node.js Backend
│   ├── controllers/         # Route logic
│   ├── routes/              # API route definitions
│   ├── models/              # Mongoose schemas
│   ├── middleware/          # Auth & error middleware
│   └── utils/               # Helper functions
│
├── uploads/                 # Resume storage (local)
├── .env                     # Environment variables
├── package.json
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/genai-job-prep-app.git
cd genai-job-prep-app
```

### 2️⃣ Install Dependencies

**Frontend:**
```bash
cd client
npm install
```

**Backend:**
```bash
cd server
npm install
```

### 3️⃣ Configure Environment Variables

Create a `.env` file inside the `server/` folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
GEMINI_API_KEY=your_gemini_api_key
```

---

## ▶️ Running the Application

**Start Backend:**
```bash
cd server
npm run dev
```

**Start Frontend:**
```bash
cd client
npm start
```

The frontend runs at `http://localhost:3000` and the backend at `http://localhost:5000`.

---

## 🔄 Application Flow

```
1. User signs up / logs in
2. Uploads resume (PDF/DOCX)
3. Adds job description (manual paste or URL)
4. System:
   ├── Extracts resume data
   ├── Compares with job description
   └── Detects skill gaps
5. AI generates:
   ├── Interview questions
   ├── Suggested answers
   └── Resume improvement tips
6. User prepares using AI insights 🎯
```

---

## 🧪 API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login and get JWT token |

### Resume
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/resume/upload` | Upload a resume file |
| GET | `/api/resume/analyze` | Analyze uploaded resume |

### Job
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/job/analyze` | Analyze job description |
| POST | `/api/job/scrape` | Scrape job data from URL |

### AI
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/ai/questions` | Generate interview questions |
| POST | `/api/ai/resume-optimize` | Get ATS-optimized resume |

---

## 🧠 Key Concepts Used

- Full Stack Architecture (MVC Pattern)
- REST APIs
- JWT Authentication & Protected Routes
- File Upload Handling with Multer
- AI Prompt Engineering with Gemini
- Web Scraping with Puppeteer
- ATS Optimization Logic

---

## 🚀 Deployment

| Layer | Platform |
|-------|----------|
| **Frontend** | Vercel / Netlify |
| **Backend** | Render / Railway / AWS |
| **Database** | MongoDB Atlas |

---

## 📸 Screens

- 🔐 Login / Signup Page
- 🏠 Dashboard
- 📄 Resume Upload & Analysis
- 🤖 AI Insights Panel
- 📊 ATS Resume Builder
- 🧠 Interview Preparation

---

## 🧑‍💻 Future Improvements

- [ ] Mock interview (voice-based AI)
- [ ] Resume scoring system
- [ ] Real-time chat with AI
- [ ] Job recommendation engine
- [ ] Multi-language support

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

---

## 👨‍💻 Author

Made with ❤️ by saurav
