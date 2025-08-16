# RizeOS (Ready-to-Run)

## How to run
### Backend
```
cd backend
cp .env.sample .env   # fill MONGO_URI, JWT_SECRET, OPENAI_API_KEY
npm install
npm run dev
```
### Frontend
```
cd frontend
npm install
npm run dev
```
Open http://localhost:5173

### Notes
- Phantom wallet on **Devnet** + airdrop SOL.
- Put your Devnet address into `frontend/src/pages/PostJob.jsx` as `ADMIN_WALLET`.
- Backend runs on :5000, Frontend on :5173
