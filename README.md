# Modaliti
Rad Tech Marketplace
[readme_radtech_marketplace.txt](https://github.com/user-attachments/files/22672391/readme_radtech_marketplace.txt)
# RadTech Marketplace

A full-stack omni-channel job marketplace platform designed **exclusively for Radiologic Technologists (RTs)**. Built to support PRN, travel, and permanent roles while offering hospitals and imaging centers streamlined tools to find, verify, and manage RT talent.

---

## 🔧 Tech Stack

### Frontend
- React + TailwindCSS (Mobile-first)
- Tabs for RTs & Hospitals
- Pages: Shift Explorer, CEU Tracker, Blog, Referral Engine

### Backend
- Node.js + Express (API)
- MongoDB or Supabase (database)
- REST API routes: `/auth`, `/jobs`, `/ceus`, `/referrals`

---

## 📁 Project Structure

```
radtech-marketplace/
├── backend/              # Express routes, controllers, models
├── frontend/             # React UI (Tabs, Forms, Pages)
├── blog/                 # Static Markdown posts
├── README.md
└── .env                  # Environment variables
```

---

## ⚙️ Setup Instructions

### 1. Clone Repository
```bash
git clone https://github.com/your-org/radtech-marketplace.git
cd radtech-marketplace
```

### 2. Install Dependencies
```bash
cd backend && npm install
cd ../frontend && npm install
```

### 3. Environment Variables
Create a `.env` file in the `backend/` folder with:
```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```
Or, for Supabase:
```
SUPABASE_URL=your_project_url
SUPABASE_KEY=your_anon_key
```

---

### 4. Run Locally

#### Backend:
```bash
cd backend
npm run dev
```

#### Frontend:
```bash
cd frontend
npm start
```

> Visit: http://localhost:3000

---

## 🚀 Deployment

| Component | Service     | Notes                              |
|-----------|-------------|------------------------------------|
| Frontend  | Vercel      | Deploy `frontend/` folder          |
| Backend   | Railway     | Deploy `backend/` via Git          |
| Database  | MongoDB Atlas / Supabase | Remote database |

---

## 🧩 Key Features

### For RTs:
- Instant job board & credential locker
- Same-day pay eligible shifts
- CEU tracker with credits and history
- Referral engine to invite peers

### For Providers:
- Instant Fill dashboard
- Verified credential review
- Transparent pricing tools
- Workforce analytics (by modality)

---

## 📖 Blog
Markdown posts located in `/blog/` folder. Use static or integrate CMS (e.g., Sanity).

---

## 📌 Future Enhancements
- React Native mobile app
- Twilio SMS job alerts
- Stripe integrations for payouts
- Chatbot for support

---

## 🤝 Contributions
Pull requests welcome! Please fork, commit, and submit a PR.

---

## 📬 Contact
For investment, demo, or partnership inquiries, contact: **hello@radtechmarketplace.com**

---

**© 2025 RadTech Marketplace. All rights reserved.**
