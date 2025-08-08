# 🌍 Tour Booking Website

A modern full-stack **Tour Booking Web App** built with the **MERN stack** (MongoDB, Express.js, React, Node.js). Users can explore tours, book packages, and manage bookings with real-time updates and admin controls.

---

## ⚙️ Features

- 🔐 User Authentication (JWT)  
- 🗺 Browse and search tours  
- 📆 Book tour packages  
- 🧳 User and Admin dashboards  
- ☁️ Image uploads via Cloudinary  
- 📧 Booking confirmation emails (Gmail SMTP)  
- 💬 Contact form and optional live chat

---

## 📸 Screenshots

![Home](./Screenshots/Home.png)  
![Tours](./Screenshots/Tours.png)  

---

## 📁 Folder Structure
/tour-booking
├── backend/ # Express API + MongoDB
├── frontend/ # React + Vite client
├── screenshots/ # App preview images
└── README.md

---

## 🔧 Installation & Setup

### 1. Clone the Repository  
git clone https://github.com/your-username/tour-booking.git  
cd tour-booking

### 2. Backend Setup  
cd backend  
npm install  

Create a `.env` file inside `backend/`:  
PORT=8080  
FRONTEND_URL=http://localhost:5173  
MONGO_URI=mongodb+srv://user:pass@cluster.mongodb.net/tourDB  
JWT_SECRET=dummy_secret_key  
JWT_EXPIRE=24h  
CLOUD_NAME=your_cloudinary_name  
API_KEY=your_cloudinary_key  
API_SECRET=your_cloudinary_secret  
GMAIL_ID=youremail@gmail.com  
APP_PASSWORD=gmail_app_password  

Start the backend server:  
npm start

### 3. Frontend Setup  
cd ../frontend  
npm install  

Create a `.env` file inside `frontend/`:  
VITE_BACKEND_URL=http://localhost:8080  

Start the frontend:  
npm run dev

---

## 📝 Notes

- `.env` and `node_modules` should be in `.gitignore`  
- Store screenshots in `screenshots/` folder  
- For deployment: use Vercel (frontend) and Render (backend)

---

## 🛠 Tech Stack

- Frontend: React, Vite, Axios, Tailwind CSS  
- Backend: Node.js, Express, Mongoose  
- Database: MongoDB Atlas  
- Media: Cloudinary  
- Email: Nodemailer (Gmail SMTP)  
- Auth: JSON Web Token (JWT)  
- Chat (optional): Socket.io

---

## ✅ To-Do

- Add Payment Gateway (e.g. Stripe)  
- Add Reviews & Ratings  
- Add Booking History  
- Add Admin Tour Approvals

---

## 🙋 Contact

Developer: Your Name  
Email: connectwithahmadshah@gmail.com 
GitHub: https://github.com/devbyahmad
