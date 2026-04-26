# Smart Recycle System

**Turn Waste into Sustainable Solutions.**

The Smart Recycle System is an AI-powered platform that helps users identify recyclable materials and provides creative DIY reuse ideas. It uses a microservices architecture to process images and generate intelligent recommendations.

## 📸 Screenshots

![Dark Mode](screenshots/Img%201%20dark.png)
![Light Mode](screenshots/Img%202%20white.png)
![App Interface](screenshots/Img%203.png)
![Scanning Feature](screenshots/Img%204.png)
![Creative Ideas](screenshots/Img%205.png)

## 🏗️ System Architecture

The project consists of three main components:

1.  **Frontend (`/frontend`)**:
    - A React + Vite + Tailwind CSS application.
    - Provides a modern, responsive UI for users to upload waste images.
    - Communicates with the Node.js Backend.

2.  **Backend (`/backend`)**:
    - A Node.js + Express server acting as an **API Gateway**.
    - Handles file uploads and orchestrates calls to AI services.
    - Runs on Port `4000` by default.

3.  **AI Services** (Deployed on Render):
    - **Classification Service**: [Live URL](https://smart-waste-recycle-system-major-project-8nix.onrender.com/) - Identifies waste type from images.
    - **Recommendation Service**: [Live URL](https://smart-waste-recycle-system-major-project-1rlk.onrender.com/) - Generates reuse guides.
    - *Note: These services are now integrated via environment variables.*

## 🚀 Getting Started

To run the full application locally, you need to start the Frontend, the Backend, and the AI Services.

### 1. Start the Backend
```bash
cd backend
npm install
npm run server
```
Server will start on `http://localhost:4000`.

### 2. Start the Frontend
Open a new terminal:
```bash
cd frontend
npm install
npm run dev
```
Frontend will be accessible via the link provided in the terminal (usually `http://localhost:5173`).

### 3. Start AI Services
*Ensure the Python/AI microservices (not included in this repo structure) are running on ports 8000 and 5000.*


## 🗂️ Branching Information

This project uses a multi-branch structure to separate concerns and services:

- **mainserver**:  
  Contains the main Node.js/Express backend (API Gateway) code.

- **recommendation_service**:  
  Contains the Python-based AI microservice for generating creative reuse and recycling recommendations.

- **classification_service**:  
  Contains the Python-based AI microservice for classifying waste types from images.

> **Note:**  
> The AI service branches (`recommendation_service` and `classification_service`) may be in separate repositories or branches, depending on deployment.  
> If you need access to these, please contact the maintainers or check the repository branch list.

---

## 🧠 Services Code Overview

- The **mainserver** branch holds the backend API Gateway, which handles requests from the frontend and communicates with the AI services.
- The **recommendation_service** and **classification_service** branches contain the respective Python microservices.  
  These services are expected to run independently (typically on ports 5000 and 8000) and are integrated into the system via environment variables.

---

## 🤝 Contribution
1.  Fork the repository.
2.  Create your feature branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4.  Push to the branch (`git push origin feature/AmazingFeature`).
5.  Open a Pull Request.



