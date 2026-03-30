# 🔥 Roast My Code — Backend

> Express.js REST API powering the Roast My Code app. Handles all AI requests via Gemini API.

🌐 **Live API:** [roast-code-backend-3-uxwu.onrender.com](https://roast-code-backend-3-uxwu.onrender.com)  
🖥️ **Frontend Repo:** [roast-code-frontend](https://github.com/mdnazishpatel/roast-code-frontend)

---

## 🛠️ Tech Stack

| Layer | Tech |
|---|---|
| Runtime | Node.js 22 |
| Framework | Express.js |
| AI Model | Gemini 2.0 Flash |
| Deployment | Render |
| Env Config | dotenv |

---

## 📁 Project Structure

```
server/
├── index.js        ← main Express server
├── package.json
└── .env            ← your API key goes here (never commit this)
```

---

## ⚙️ Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/mdnazishpatel/Roast-code-backend.git
cd Roast-code-backend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Setup environment variables

Create a `.env` file in the root:

```env
GEMINI_API_KEY=your_gemini_api_key_here
PORT=3001
```

> Get your free Gemini API key at [aistudio.google.com](https://aistudio.google.com)

### 4. Run locally

```bash
npm run dev
```

Server runs at `http://localhost:3001`

---

## 📡 API Reference

### `POST /api/roast`

Sends a prompt to Gemini and returns the roast.

**Request Body:**
```json
{
  "prompt": "your full roast prompt string here"
}
```

**Success Response:**
```json
{
  "text": "🔥 THE ROAST:\n...\n🧠 WHAT'S ACTUALLY WRONG:\n...\n⚡ QUICK FIX:\n..."
}
```

**Error Response:**
```json
{
  "error": "Gemini API error message"
}
```

---

## 🚀 Deploy to Render

1. Push your code to GitHub
2. Go to [render.com](https://render.com) → New Web Service
3. Connect your repo
4. Set the following in Render settings:

| Setting | Value |
|---|---|
| Root Directory | `server` |
| Build Command | `npm install` |
| Start Command | `node index.js` |

5. Add environment variable in Render dashboard:
   - `GEMINI_API_KEY` → your key

---

## 🔒 Security Notes

- Never commit your `.env` file
- `.env` is already in `.gitignore`
- API key is only used server-side, never exposed to the browser
- CORS is enabled for frontend communication

---

## 👤 Author

**Nazish ali** — Built to roast. Just for fun. 🔥

---

## 📄 License

MIT — free to use. But if your code gets roasted, that's on you. 😂
