# 📝 Personal Diary App

A secure, full-featured diary web app built with Golang, Vue.js, MongoDB, and integrated with ChatGPT and Gemini AI. Write, reflect, and refine your thoughts with the help of AI in a clean, responsive UI.

🚀 Features
- ✍️ Add, edit, delete diary entries
- 🔐 JWT-based authentication
- 📱 Mobile API support for attendance modules
- 🤖 AI-powered text refinement using ChatGPT & Gemini
- 📊 MongoDB for persistent diary storage
- 💬 Real-time chat support (optional with WebSocket)
- 🐳 Docker-ready for easy deployment
- 🌐 Nginx reverse proxy setup on AWS EC2
- 🔑 Google OAuth login (requires HTTPS domain, currently not working on raw EC2 IP)

🧱 Tech Stack
| Layer | Technology | 
|-------|------------|
| Backend | Golang (Gorilla Mux, MVC) | 
| Frontend | Vue.js 3 (Vite) | 
| Database | MongoDB | 
| Auth | JWT, Google OAuth | 
| AI API | OpenAI ChatGPT + Gemini | 
| Container | Docker & Docker Compose | 
| Reverse Proxy | Nginx | 

📁 Project Structure
```
personal-diary/
├── server/ # Go backend
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routers/
│   ├── services/
│   └── utils/
├── personal-diary-frontend/ # Vue.js frontend
│   ├── src/
│   └── public/
├── nginx/ # Nginx reverse proxy config
├── docker-compose.yml
└── README.md
```

⚙️ Getting Started

### Prerequisites
- Go >= 1.18
- Node.js >= 16.x
- MongoDB instance running
- OpenAI API key (for ChatGPT)
- Gemini API key (for Gemini)
- AWS EC2 instance with Docker & Docker Compose installed
- (Optional but required for Google OAuth) A domain name with HTTPS (Google does not allow plain IP/HTTP for redirect URIs)

### Clone the Repository
```bash
git clone https://github.com/whitedevilprogrammer/personal-diary.git
cd personal-diary
```

### Environment Setup

#### Frontend `.env`
```env
VITE_BACKEND_URL=http://<EC2-PUBLIC-IP>:8080
```

#### Backend `.env`
```env
HOST=<EC2-PUBLIC-IP>
PORT=8080

# Google OAuth (⚠️ Works only with HTTPS + domain, not raw IP)
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URI=http://${HOST}:${PORT}/auth/google/callback

# Email SMTP
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=example@gmail.com
SMTP_PASSWORD=your_app_password
EMAIL_FROM=example@gmail.com
RESET_URL_BASE=http://${HOST}:80/forgot-password

# AI APIs
OPENAI_API_KEY=your_openai_key
GEMINI_API_KEY=your_gemini_key

# MongoDB
MONGODB_URI=mongodb://mongo:27017
```

#### Nginx Configuration (`nginx/default.conf`)
```nginx
server {
  listen 80;
  server_name _;

  root /usr/share/nginx/html;
  index index.html;

  # Serve frontend
  location / {
    try_files $uri $uri/ /index.html;
  }

  # Proxy API requests to backend
  location /api/ {
    proxy_pass http://backend:8080/;   # service name from docker-compose
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection keep-alive;
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }

  # Optional: static cache
  location ~* \.(js|css|png|jpg|jpeg|gif|svg|ico|woff2?)$ {
    expires 1y;
    access_log off;
    add_header Cache-Control "public";
  }
}
```

### Running on AWS EC2 with Docker Compose
```bash
# Build and start containers
docker-compose up --build -d

# Check logs
docker-compose logs -f

# Stop containers
docker-compose down
```

Your app will be available at:  
👉 Backend: `http://<EC2-PUBLIC-IP>:8080`  
👉 Frontend (via Nginx): `http://<EC2-PUBLIC-IP>`  
👉 Forgot Password (SMTP reset): `http://<EC2-PUBLIC-IP>/forgot-password`  

⚠️ **Note on Google OAuth**  
Google requires a valid HTTPS domain (not just IP) for redirect URIs.  
You must purchase a domain (e.g., `ellalan.in`), point it to your EC2 instance, and enable HTTPS (with Let's Encrypt/Nginx) for Google OAuth to work.  

## 📸 Screenshots
See GitHub repo for: Dashboard, Login, Create Entry, AI Refinement, Gemini Background, Edit Entry, AES Encryption Example.
A quick preview of the Personal Diary app powered by Golang, Vue.js, MongoDB, ChatGPT, and Gemini AI.

---

## AWS EC2 Instances
First you must create the AWS EC2 GoVueMongoDBServer Instance.
<img width="1897" height="465" alt="image" src="https://github.com/user-attachments/assets/22ac0323-37c0-4beb-b7ea-81a7e588c256" />

---

### 🏠 Dashboard — Diary Overview  
An elegant dashboard displaying your AI-enhanced diary entries.  
<img src="https://github.com/user-attachments/assets/7ec9a3a7-312a-49ec-80ce-4dbae91ac2c0" width="100%" alt="Diary Dashboard" />

---

### 🔐 Secure Login with Google OAuth (Golang)  
Authenticate securely with Google using Go’s OAuth integration.  
<img src="https://github.com/user-attachments/assets/04d41b95-d6d1-4894-a1b7-4147f84ceefe" width="100%" alt="Login Page" />

---

### 📝 Create a New Diary Entry  
Simple, responsive UI for adding personal thoughts or reflections.  
<img src="https://github.com/user-attachments/assets/c558c7ba-e019-43d6-a64a-2bdbc500eb8e" width="100%" alt="Create Diary Entry" />

---

### 🤖 Refine Thoughts with ChatGPT & Gemini AI  
Use AI to enhance or rewrite selected text inside entries.  
<img src="https://github.com/user-attachments/assets/4304e497-e93b-4e89-9875-7bdccf392075" width="100%" alt="AI Text Refinement" />

---

### 🌄 Auto-Generate Entry Backgrounds (Gemini AI)  
Dynamically generate image backgrounds based on mood or text.  
<img src="https://github.com/user-attachments/assets/58ae90fb-20ae-4d38-984c-64c5e4353db1" width="100%" alt="Gemini AI Background" />

---

### ✏️ Edit Diary Entries  
Easily update your thoughts with AI assistance and Markdown support.  
<img src="https://github.com/user-attachments/assets/dfae6f1e-9e77-4e79-aa77-e3998fdd1110" width="100%" alt="Edit Diary Entry" />

---

## 🔐 AES Encryption – Secure Payload Diary Entry

This diary entry documents my experience with implementing **secure payload encryption using AES (Advanced Encryption Standard)** between the Vue.js frontend and Golang backend.

It demonstrates:
- 🔒 How sensitive data can be encrypted on the frontend
- 🧩 How it is securely decrypted on the backend using the same AES key
- ✅ Real-world use of cryptography in full stack applications

<img src="https://github.com/user-attachments/assets/b69799b6-9cd7-4d7e-89f3-c460e0abaed9" width="100%" alt="AES Encryption Diary Entry" />

> This implementation helps ensure data privacy between client and server in production-ready apps like this personal diary.

---

## 🔒 Reset your password through email

<img width="1910" height="981" alt="image" src="https://github.com/user-attachments/assets/3306c1d9-282c-43a6-b2ef-aeb158a62149" />


✅ 👨‍💻 Author: **Ellalan Haridoss — Full Stack Developer (Golang | Vue.js)**  
- GitHub: [whitedevilprogrammer](https://github.com/whitedevilprogrammer)  
- LinkedIn: [ellalan-haridoss](https://www.linkedin.com/in/ellalan-haridoss)  
