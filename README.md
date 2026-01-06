🏆 ArenaX --- Contest Management Platform
=======================================

[![Mongo Express](https://img.shields.io/badge/Mongo--Express-Admin%20UI-green?logo=mongodb&logoColor=white)](https://github.com/mongo-express/mongo-express)
[![Node.js](https://img.shields.io/badge/Node.js-18.x-green?logo=node.js)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-Backend-black?logo=express)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas%20or%20Local-green?logo=mongodb)](https://mongodb.com/)
[![Mongoose](https://img.shields.io/badge/Mongoose-ODM-red?logo=mongoose)](https://mongoosejs.com/)
[![JWT](https://img.shields.io/badge/JWT-Authentication-orange?logo=jsonwebtokens)](https://jwt.io/)
[![Postman](https://img.shields.io/badge/Postman-API%20Testing-orange?logo=postman)](https://www.postman.com/)
[![Git](https://img.shields.io/badge/Git-Version%20Control-black?logo=git)](https://git-scm.com/)
[![MacOS](https://img.shields.io/badge/MacOS-Development%20Environment-grey?logo=apple)](https://apple.com/macos)
[![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)


* * * * *

📌 Overview
-----------

**ArenaX** is a **Dockerized full-stack contest management platform** designed with a **backend-first architecture**, focusing on **authentication**, **role-based authorization**, **stateful workflows**, and **scalable data modeling**.

The system supports **contest creation**, **progress persistence**, **secure submissions**, and **leaderboard generation**, while maintaining clean separation of concerns across services.

* * * * *

🧱 Tech Stack (Highlighted)
---------------------------

### Backend

-   **Node.js (18.x)**

-   **Express.js**

-   **MongoDB**

-   **Mongoose (ODM)**

-   **JWT Authentication**

-   **Role-Based Access Control (RBAC)**

-   **Rate Limiting (express-rate-limit)**

### Frontend

-   **React**

-   **Vite**

-   **REST API Integration**

### Infrastructure & DevOps

-   **Docker**

-   **Docker Compose**

-   **MongoDB Persistent Volumes**

-   **Mongo Express (Admin UI)**

-   **Environment-based configuration (.env)**

### Tooling

-   **Git** (version control)

-   **MacOS** (development environment)

* * * * *

🧠 Key Engineering Highlights
-----------------------------

-   Implemented **JWT-based authentication** with **ADMIN / VIP / NORMAL** roles

-   Designed **RESTful APIs** using **Express Router** and **middleware-driven authorization**

-   Modeled relational data using **Mongoose schemas**, **ObjectId references**, and **population**

-   Built **stateful contest workflows** with **in-progress / submitted lifecycle**

-   Implemented **partial progress saving** with **server-side locking**

-   Developed a **scoring engine** supporting **SINGLE / MULTI / TRUE_FALSE** question types

-   Generated leaderboards using **sorting, deduplication, and best-score selection**

-   Applied **rate limiting** to protect authentication endpoints

-   Containerized all services using **Docker & Docker Compose**

-   Enabled **persistent MongoDB storage** using named volumes

-   Exposed **Mongo Express** for controlled database inspection

* * * * *

🚀 Local Setup (Docker)
-----------------------

`# Clone the repository
git clone https://github.com/your-username/arenax.git
cd arenax

# Start all services
docker compose up --build`

### Access

-   Frontend: `http://localhost:5173`

-   Backend API: `http://localhost:5050/api`

-   Mongo Express: `http://localhost:8081`

* * * * *

🧠 Environment Variables
------------------------

Create a `.env` file inside the **backend** directory:

`PORT=5050
MONGO_URI=mongodb://mongo:27017/arenax
JWT_SECRET=your_secret_key
NODE_ENV=development`

* * * * *

📬 API Documentation & References
---------------------------------

* * * * *

### 🔹 Backend Repository

🔗 <https://github.com/aryansinha1818/Contest-App-Backend>

* * * * *

### 🔹 Backend API Documentation

🔗 <https://docs.google.com/document/d/1iR5j4zK6vc9s-uxagxcalVliU_4Ux581jtRmht5j8X8/edit>

* * * * *

### 🔹 Full Stack Flow Documentation

🔗 <https://docs.google.com/document/d/13onydhElIwMPl1m7AfYOxMIXP9LOhaff9A9xSElQqqI/edit>

* * * * *

🙋‍♂️ Author
------------

**Aryan Sinha**

[![LinkedIn](https://img.shields.io/badge/linkedin-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aryan-sinha-877698212/)\
[![Gmail](https://img.shields.io/badge/gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aryan.sinha1818@gmail.com)
