# MERN Item Manager — Lab Test

## Project Structure
```
mern-item-manager/
├── backend/
│   ├── models/Item.js       ← price field ADDED here
│   ├── routes/items.js
│   ├── server.js
│   ├── .env                 ← put your MongoDB URI here
│   └── package.json
└── frontend/
    ├── src/
    │   ├── App.jsx
    │   ├── components/ItemForm.jsx   ← price input ADDED
    │   ├── components/ItemList.jsx   ← price display ADDED
    │   └── api.js
    ├── index.html
    ├── vite.config.js
    ├── .env
    └── package.json
```

## ✅ What was completed (lab tasks)
1. `backend/models/Item.js` — Added `price` field (Number, required)
2. `frontend/src/components/ItemForm.jsx` — Added price state + input field
3. `frontend/src/components/ItemList.jsx` — Added price display

---

## 🚀 How to Run Locally

### Step 1 — Setup MongoDB
1. Go to [https://cloud.mongodb.com](https://cloud.mongodb.com)
2. Create a free cluster
3. Get your connection string
4. Paste it in `backend/.env`:
   ```
   MONGO_URI=mongodb+srv://youruser:yourpass@cluster.mongodb.net/itemdb
   PORT=5000
   ```

### Step 2 — Run Backend
```bash
cd backend
npm install
npm run dev
```
You should see: `Server running on port 5000` and `MongoDB connected`

### Step 3 — Run Frontend (new terminal)
```bash
cd frontend
npm install
npm run dev
```
Open: http://localhost:5173

---

## 🌐 Deployment

| Step | Tool | What to do |
|------|------|------------|
| Push code | GitHub | Create public repo, push everything |
| Deploy backend | Render.com | New Web Service → root dir: `backend` → start: `node server.js` → add `MONGO_URI` env var |
| Deploy frontend | Netlify | New site → base dir: `frontend` → build: `npm run build` → publish: `dist` → add `VITE_API_URL` with your Render URL |

### After deploying backend on Render:
Update `frontend/.env`:
```
VITE_API_URL=https://your-app-name.onrender.com/api
```
BZRDEhKC2S5F8q6t password
prasangadissanayaka001_db_user