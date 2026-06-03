# PDF AI Assistant 🚀

A modern, full-stack AI-powered Chatbot that lets you upload and converse with PDF documents. Built with React.js, Tailwind CSS, Node.js, Express, MongoDB, and powered by Google Gemini AI.

## Features ✨

- **Role-based Access Control (RBAC):**
  - **SuperAdmin:** Full access. Can upload, view, delete PDFs, manage users, and see analytics.
  - **User:** Requires login. Can select uploaded PDFs, ask detailed questions, view history, and export chats.
  - **Guest:** No login required. Can ask limited questions and receives strictly short, concise answers.
- **Context-Aware AI:** Answers are strictly based on the extracted content from the uploaded PDFs to prevent hallucination.
- **Modern UI/UX:** Responsive, dark/light mode, glassmorphism design, sidebar navigation, animations, and Markdown rendering for chat bubbles.
- **PDF Processing:** Drag and drop PDF uploads with automatic text extraction using `pdf-parse`.

## Tech Stack 🛠

**Frontend:**
- React.js (Vite)
- Tailwind CSS v4 (Custom UI design)
- React Router DOM
- Axios
- Lucide React (Icons)
- React Markdown

**Backend:**
- Node.js & Express.js
- MongoDB & Mongoose
- Google Gemini AI API (`@google/generative-ai`)
- JWT (JSON Web Tokens)
- Multer (File Uploads)
- pdf-parse (Text Extraction)

## Installation & Setup ⚙️

### Prerequisites
- Node.js installed (v16+)
- MongoDB running locally or a MongoDB Atlas connection string
- A Google Gemini API Key

### 1. Clone the repository
Navigate into the directory:
```bash
cd pdf_chatbot
```

### 2. Backend Setup
```bash
cd backend
npm install
```

Create a `.env` file in the `backend` directory based on the `.env.example`:
```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/pdf_chatbot
JWT_SECRET=your_super_secret_jwt_key
GEMINI_API_KEY=your_actual_gemini_api_key
```

Start the backend server:
```bash
node server.js
# Or use nodemon for dev
npm run dev
```

### 3. Frontend Setup
Open a new terminal window:
```bash
cd frontend
npm install
```

Start the Vite development server:
```bash
npm run dev
```

## How to use 💡

1. Access the app at `http://localhost:5173`.
2. Register an account and select your role (User or SuperAdmin).
3. If SuperAdmin, navigate to the **Upload** section and upload a PDF.
4. If User, navigate to **Chat AI**, select the PDF, and ask questions.
5. If Guest, simply click "Try as Guest" on the homepage and ask short questions without logging in.

## Project Structure 📁

```text
/pdf_chatbot
├── /backend
│   ├── /controllers   # Business logic (auth, chat, pdf)
│   ├── /middleware    # JWT validation, Multer config
│   ├── /models        # Mongoose schemas (User, Pdf, Chat)
│   ├── /routes        # Express API endpoints
│   ├── /uploads       # Stored PDF files
│   ├── /utils         # AI connection, PDF parsing
│   ├── server.js      # Entry point
│   └── .env           # Environment variables
├── /frontend
│   ├── /src
│   │   ├── /components
│   │   ├── /context   # React Auth Context
│   │   ├── /layouts   # Main and Dashboard Sidebar layouts
│   │   ├── /pages     # Admin, User, and Public views
│   │   ├── App.jsx    # React Router config
│   │   └── index.css  # Tailwind imports & custom Glassmorphism tokens
│   └── vite.config.js
└── README.md
```
