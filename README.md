# 🤖 AI Chatbot

A full-stack AI chatbot built from scratch using **React, Vite, Node.js, Fastify, and Google Gemini API**.

The project is designed as a beginner-friendly full-stack AI application and can be extended with PostgreSQL, authentication, chat history, and cloud deployment.

---

## 🚀 Features

### Version 1

* 💬 AI-powered chat
* ⚛️ React frontend
* ⚡ Vite development environment
* 🟢 Node.js backend
* 🚀 Fastify REST API
* 🤖 Google Gemini API
* 🔐 Secure API key using environment variables
* 📡 Frontend-to-backend communication
* ⏳ Loading state
* ❌ Error handling
* 📱 Responsive chat interface
* 🧹 Clear conversation

### Future Features

* 🗄️ PostgreSQL database
* 👤 User registration and login
* 🔑 JWT authentication
* 💾 Chat history
* 💬 Multiple conversations
* 📝 Rename conversations
* 🗑️ Delete conversations
* 🌙 Dark/light mode
* 📋 Copy AI responses
* 🧑‍💻 Markdown and code formatting
* ☁️ Cloud deployment

---

# 🛠️ Tech Stack

## Frontend

* React.js
* Vite
* JavaScript
* HTML
* CSS
* Fetch API

## Backend

* Node.js
* Fastify
* REST API
* CORS
* dotenv

## AI

* Google Gemini API

## Database

Planned for Version 2:

* PostgreSQL

## Development

* Git
* GitHub
* GitHub Codespaces
* VS Code

---

# 🏗️ Architecture

```text
                    USER
                     │
                     ▼
              ┌──────────────┐
              │ React + Vite │
              │   Frontend   │
              └──────┬───────┘
                     │
                     │ HTTP POST
                     ▼
              ┌──────────────┐
              │ Node.js +    │
              │   Fastify    │
              │   Backend    │
              └──────┬───────┘
                     │
                     │ API Request
                     ▼
              ┌──────────────┐
              │ Gemini API   │
              │     AI       │
              └──────┬───────┘
                     │
                     │ AI Response
                     ▼
              ┌──────────────┐
              │   Fastify    │
              └──────┬───────┘
                     │
                     ▼
              ┌──────────────┐
              │ React Chat UI│
              └──────────────┘
```

The Gemini API key is stored only on the backend and is never exposed in the React frontend.

---

# 📁 Project Structure

```text
ai-chatbot/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ChatWindow.jsx
│   │   │   ├── Message.jsx
│   │   │   └── ChatInput.jsx
│   │   │
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   │   └── chat.js
│   │   │
│   │   ├── services/
│   │   │   └── gemini.js
│   │   │
│   │   └── server.js
│   │
│   ├── .env
│   ├── .gitignore
│   └── package.json
│
├── .gitignore
└── README.md
```

---

# ⚙️ Prerequisites

Before running the project, install or have access to:

* Node.js
* npm
* Git
* GitHub account

You can develop the project using **GitHub Codespaces**, so local development tools are not strictly required if you work entirely inside Codespaces.

---

# 🚀 Getting Started

## 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Go into the project:

```bash
cd ai-chatbot
```

---

# 🖥️ Backend Setup

Go into the backend:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

---

# 🔐 Environment Variables

Create a file:

```text
backend/.env
```

Add:

```env
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
PORT=5000
```

Replace:

```text
YOUR_GEMINI_API_KEY
```

with your own Gemini API key.

### ⚠️ Important

Never commit `.env` to GitHub.

Your `.gitignore` should contain:

```gitignore
node_modules/
.env
```

Never place the Gemini API key inside React/frontend source code.

---

# ▶️ Start Backend

From:

```text
backend/
```

run:

```bash
npm run dev
```

The backend should run on:

```text
http://localhost:5000
```

Test the server by opening:

```text
http://localhost:5000
```

---

# 🎨 Frontend Setup

Open another terminal.

Go to the frontend:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Vite will provide a local URL.

Open the URL shown in the terminal.

---

# 🔌 API

## Chat

### Endpoint

```http
POST /api/chat
```

### Request

```json
{
  "message": "What is Java?"
}
```

### Response

```json
{
  "reply": "Java is a high-level, object-oriented programming language..."
}
```

---

# 🔄 How a Chat Message Works

When the user types:

```text
What is Java?
```

the process is:

```text
User
 ↓
React
 ↓
fetch()
 ↓
POST /api/chat
 ↓
Fastify
 ↓
Gemini API
 ↓
AI-generated response
 ↓
Fastify
 ↓
React
 ↓
Chat UI
```

---

# 🗄️ Version 2 — PostgreSQL

After Version 1 is working, PostgreSQL can be added.

Planned database structure:

```text
users
│
├── id
├── name
├── email
├── password_hash
└── created_at


conversations
│
├── id
├── user_id
├── title
└── created_at


messages
│
├── id
├── conversation_id
├── role
├── content
└── created_at
```

Relationship:

```text
User
  │
  └── Conversations
          │
          └── Messages
```

---

# 🔐 Authentication — Future

The application can later support:

* Register
* Login
* Logout
* Password hashing
* JWT authentication
* Protected API routes

Passwords will never be stored as plain text.

---

# 💬 Future Chat History

The completed application will support:

```text
+ New Chat

Today
 ├── Java Interview Questions
 └── Learn React

Yesterday
 ├── AI Project
 └── PostgreSQL Questions
```

Users will eventually be able to:

* Create conversations
* Open previous conversations
* Rename conversations
* Delete conversations

---

# 🔒 Security

Security considerations include:

* Keep API keys in `.env`
* Never expose API keys in frontend code
* Use `.gitignore`
* Validate user input
* Configure CORS
* Add rate limiting
* Limit request size
* Handle API errors safely
* Use authentication for protected resources
* Protect against SQL injection
* Protect against XSS
* Consider prompt injection risks

---

# 🧪 Testing

Before connecting the React frontend, test the backend API.

Example:

```http
POST http://localhost:5000/api/chat
```

Request:

```json
{
  "message": "Hello"
}
```

Expected:

```json
{
  "reply": "Hello! How can I help you?"
}
```

---

# 🐛 Troubleshooting

## `node is not recognized`

Node.js is not installed or is not available in your PATH.

Check:

```bash
node -v
```

---

## `npm is not recognized`

Check Node.js installation and restart the terminal.

```bash
npm -v
```

---

## `Failed to fetch`

Check:

1. Backend is running.
2. Correct backend URL is being used.
3. CORS is configured.
4. `/api/chat` exists.

---

## `401 Unauthorized`

Check your Gemini API key.

Make sure:

```env
GEMINI_API_KEY=YOUR_KEY
```

is correctly configured.

---

## `500 Internal Server Error`

Check the backend terminal for the actual error.

Common causes:

* Missing API key
* Gemini API error
* Incorrect request format
* Backend code error

---

## API key accidentally uploaded to GitHub

Immediately remove the exposed key and create a new key.

Do not continue using an exposed API key.

---

# ☁️ Deployment

## Frontend

Possible deployment platforms:

* Vercel
* Netlify

## Backend

Possible deployment platforms:

* Render
* Railway

Production deployment will require:

* Environment variables
* Production CORS configuration
* Production frontend URL
* Production backend URL
* No hardcoded localhost URLs

---

# 📈 Development Roadmap

### Phase 1 — Basic AI Chatbot

* [x] Project setup
* [ ] Fastify backend
* [ ] Gemini integration
* [ ] `/api/chat`
* [ ] React frontend
* [ ] Chat UI
* [ ] Frontend/backend connection

### Phase 2 — Better Chat Experience

* [ ] Loading animation
* [ ] Clear chat
* [ ] Auto-scroll
* [ ] Enter-to-send
* [ ] Markdown
* [ ] Code formatting
* [ ] Copy response
* [ ] Dark/light mode

### Phase 3 — Database

* [ ] PostgreSQL
* [ ] Users
* [ ] Conversations
* [ ] Messages
* [ ] Save chat history

### Phase 4 — Authentication

* [ ] Register
* [ ] Login
* [ ] JWT
* [ ] Protected routes
* [ ] Logout

### Phase 5 — Deployment

* [ ] Deploy backend
* [ ] Deploy frontend
* [ ] Configure environment variables
* [ ] Configure CORS
* [ ] Test production application

---

# 🎯 Learning Goals

By completing this project, I will learn:

* React
* Vite
* Node.js
* Fastify
* REST APIs
* JSON
* HTTP requests
* Async/await
* Environment variables
* API integration
* Gemini API
* Frontend/backend communication
* PostgreSQL
* Authentication
* JWT
* Git
* GitHub
* GitHub Codespaces
* Deployment
* Basic AI application architecture

---

# 👨‍💻 Portfolio Project

This project demonstrates the ability to build an AI-powered full-stack application using:

```text
React
+
Node.js
+
Fastify
+
Gemini API
+
PostgreSQL
```

It can be used as a portfolio project for **Full-Stack Developer, Backend Developer, Java/Full-Stack Developer, and AI application development** roles.

---

# 📄 License

This project is created for learning and portfolio purposes.
