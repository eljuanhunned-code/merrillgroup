# MoltBot - Local Desktop Setup Guide

## Prerequisites

Before running MoltBot locally, ensure you have:

- **Node.js** v18+ (https://nodejs.org/)
- **Python** 3.10+ (https://python.org/)
- **MongoDB** 6.0+ (https://mongodb.com/try/download/community)
- **Yarn** (run `npm install -g yarn`)

---

## Step 1: Clone from GitHub

After saving to GitHub from Emergent:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

---

## Step 2: Setup MongoDB

### Option A: Install MongoDB Locally
1. Download from https://mongodb.com/try/download/community
2. Install and start MongoDB service
3. Default connection: `mongodb://localhost:27017`

### Option B: Use MongoDB Atlas (Cloud - Free Tier)
1. Create account at https://cloud.mongodb.com
2. Create a free cluster
3. Get connection string and update `backend/.env`

---

## Step 3: Configure Environment Variables

### Backend (`backend/.env`)

```env
MONGO_URL="mongodb://localhost:27017"
DB_NAME="moltbot"
CORS_ORIGINS="http://localhost:3000"
EMERGENT_API_KEY="YOUR_EMERGENT_LLM_KEY"
EMERGENT_BASE_URL="https://integrations.emergentagent.com/llm"
```

> **Get your Emergent LLM Key:** Visit https://emergent.sh and go to Profile → Universal Key

### Frontend (`frontend/.env`)

```env
REACT_APP_BACKEND_URL=http://localhost:8001
```

---

## Step 4: Install Dependencies

### Backend
```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate

pip install -r requirements.txt
```

### Frontend
```bash
cd frontend
yarn install
```

---

## Step 5: Run the Application

### Terminal 1 - Start MongoDB (if not running as service)
```bash
mongod
```

### Terminal 2 - Start Backend
```bash
cd backend
# Activate venv first (see Step 4)
uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```

### Terminal 3 - Start Frontend
```bash
cd frontend
yarn start
```

---

## Step 6: Access the App

Open your browser and go to: **http://localhost:3000**

Backend API available at: **http://localhost:8001**

---

## Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running: `mongod --version`
- Check connection string in `backend/.env`

### Module Not Found (Python)
- Ensure virtual environment is activated
- Run `pip install -r requirements.txt` again

### Port Already in Use
- Backend: Change port in uvicorn command
- Frontend: React will prompt to use another port

### CORS Errors
- Ensure `CORS_ORIGINS` in backend/.env includes your frontend URL

---

## Need Help?

- Tutorial: https://emergent.sh/tutorial/moltbot-on-emergent
- Emergent Support: https://emergent.sh

