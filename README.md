# Monthly Maintenance Request Tracker (Advanced)

Advanced demo version with:
- User / Admin / Technician roles (JWT auth)
- Submit requests with images (Multer)
- Assign requests to technicians
- Update status (Pending, In Progress, Completed)
- Monthly report endpoint (JSON & CSV)
- React frontend (Login, Dashboard, Request form, Admin panel with charts)

## Setup

1. Start MongoDB (local or Atlas). Set MONGO_URI in backend/.env
2. Backend:
   - cd backend
   - npm install
   - npm run dev
3. Frontend:
   - cd frontend
   - npm install
   - npm start

Environment variables (backend/.env):
```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

## Notes
- Uploaded images are stored in `backend/uploads/` (for demo). In production use cloud storage (S3/Firebase).
- This is a demo-ready advanced project — tweak and secure before production use.
