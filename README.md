# Sahitya AI

Built by Sahitya Mishra. Powered by Prathu, your AI assistant.

---

## 🚀 How to Deploy

### STEP 1 — Deploy Backend on Render

1. Go to https://render.com and sign up
2. Click **New → Web Service**
3. Upload or connect the `backend/` folder from GitHub
4. Set:
   - Build command: `npm install`
   - Start command: `npm start`
5. Add Environment Variable:
   - Key: `ANTHROPIC_API_KEY`
   - Value: your Anthropic API key
6. Click **Deploy**
7. Copy your Render URL (e.g. https://sahitya-ai.onrender.com)

---

### STEP 2 — Update Frontend API URL

In `frontend/src/App.jsx`, find:

  REPLACE_WITH_YOUR_RENDER_URL/api/chat

Replace it with your actual Render URL:

  https://sahitya-ai.onrender.com/api/chat

---

### STEP 3 — Deploy Frontend on Vercel

1. Go to https://vercel.com and sign up
2. Click **New Project → Import** the `frontend/` folder from GitHub
3. Framework: **Vite**
4. Click **Deploy**
5. Your site is live! 🎉

---

## Running Locally

### Backend
  cd backend
  cp .env.example .env
  # Add your API key to .env
  npm install
  npm start

### Frontend
  cd frontend
  npm install
  npm run dev
  # Open http://localhost:5173
