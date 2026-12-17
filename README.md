##                             🚀 Full-Stack AI Client Onboarding Platform
<div align="center">

### ⚡ Next.js 16 • Golang • PostgreSQL • n8n • OpenAI

**An AI-powered full-stack application combining modern web development, scalable backend engineering, and intelligent workflow automation.**

<br/>

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

<br/>

![Status](https://img.shields.io/badge/Project-Development-orange?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Modular-blueviolet?style=flat-square)
![License](https://img.shields.io/badge/License-Educational-green?style=flat-square)

</div>

---

## 🌟 About The Project

**Full-Stack AI Client Onboarding Platform** is a modern application built using Next.js 16, Go (Golang), PostgreSQL, and n8n.

The project brings together a responsive frontend, a structured backend architecture, relational database management, and AI-powered workflow automation.

It demonstrates how independent technologies can work together to build a modular, maintainable, and extensible full-stack application.

### 🎯 Project Goals

- Build a modern frontend using Next.js.
- Develop scalable backend services using Golang.
- Design and manage relational data using PostgreSQL.
- Integrate AI services using OpenAI.
- Automate application workflows using n8n.
- Containerize and simplify local development using Docker.

---

## 🎨 Technology Stack

<div align="center">

| Technology | Purpose | Category |
|:---:|:---|:---:|
| ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=next.js&logoColor=white) | Frontend application | Frontend |
| ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white) | Backend services | Backend |
| ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) | Persistent data storage | Database |
| ![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white) | Workflow orchestration | Automation |
| ![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white) | AI integration | AI |
| ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) | Containerization | DevOps |

</div>

---

## 🏗️ System Architecture

The application follows a modular architecture where each component has a clearly defined responsibility.

```mermaid
flowchart TB
    U(["👤 User"])
    FE["🌐 Next.js 16 Frontend"]
    API["⚙️ Go Backend API"]
    DB[("🐘 PostgreSQL")]
    N8N["🔄 n8n Workflow Engine"]
    AI["🤖 OpenAI API"]

    U --> FE
    FE --> API
    API <--> DB
    API --> N8N
    N8N --> AI
    AI --> N8N
    N8N --> API
    API --> FE

    style U fill:#7C3AED,color:#fff,stroke:#6D28D9
    style FE fill:#111827,color:#fff,stroke:#64748B
    style API fill:#087EA4,color:#fff,stroke:#00ADD8
    style DB fill:#2563EB,color:#fff,stroke:#1D4ED8
    style N8N fill:#EA4B71,color:#fff,stroke:#BE185D
    style AI fill:#16A34A,color:#fff,stroke:#15803D
```

### 🔍 Architecture Components

| Component | Responsibility |
|---|---|
| 🌐 Frontend | User interface and application interactions |
| ⚙️ Go Backend | Business logic, API handling, and request processing |
| 🐘 PostgreSQL | Structured data storage and persistence |
| 🔄 n8n | Workflow automation and service orchestration |
| 🤖 OpenAI | AI-powered processing and responses |
| 🐳 Docker | Consistent development environment |

---

## ✨ Key Engineering Areas

### ⚙️ Backend Engineering — Golang

- Modular backend organization.
- RESTful API development.
- Request validation and middleware.
- Service and repository separation.
- Database connectivity and migrations.
- Authentication-related backend components.

### 🌐 Frontend Engineering — Next.js

- Modern React-based application architecture.
- Component-oriented development.
- Frontend and backend API integration.
- Responsive user interfaces.

### 🧠 AI & Workflow Automation

- OpenAI API integration.
- n8n workflow orchestration.
- Automated service communication.
- Extensible AI-powered processing pipelines.

### 🗄️ Database Engineering — PostgreSQL

- Relational database design.
- SQL migrations.
- Persistent application data.
- Structured data access through backend repositories.

---

## 📂 Project Structure

```text
Go_lang_fullstack/
│
├── 📁 frontend/
│   ├── 📁 app/
│   ├── 📁 components/
│   ├── 📁 public/
│   ├── 📄 package.json
│   └── ...
│
├── 📁 backend/
│   │
│   ├── 📁 cmd/
│   │   ├── 📁 api/
│   │   │   └── 📄 main.go
│   │   │
│   │   └── 📁 migrate/
│   │       └── 📄 main.go
│   │
│   ├── 📁 internal/
│   │   ├── 📁 config/
│   │   ├── 📁 database/
│   │   │   └── 📁 migrations/
│   │   │
│   │   ├── 📁 http/
│   │   │   ├── 📁 handlers/
│   │   │   ├── 📁 middleware/
│   │   │   └── 📁 routes/
│   │   │
│   │   ├── 📁 models/
│   │   ├── 📁 repositories/
│   │   ├── 📁 server/
│   │   └── 📁 services/
│   │
│   ├── 📄 .air.toml
│   ├── 📄 go.mod
│   └── 📄 go.sum
│
├── 🐳 docker-compose.yml
├── 📄 .gitignore
└── 📄 README.md
```

---

## 🛠️ Getting Started

Follow these steps to run the project locally.

### 1️⃣ Prerequisites

Make sure you have installed:

| Tool | Download |
|---|---|
| Go | [Install Go](https://go.dev/dl/) |
| Node.js | [Install Node.js](https://nodejs.org/) |
| PostgreSQL | [Install PostgreSQL](https://www.postgresql.org/download/) |
| Docker | [Install Docker](https://www.docker.com/products/docker-desktop/) |
| Git | [Install Git](https://git-scm.com/) |

You will also need an OpenAI API key for AI functionality.

### 2️⃣ Clone Repository

```bash
git clone https://github.com/Nageshkumar01/Go_lang_fullstack.git

cd Go_lang_fullstack
```

### 3️⃣ Configure Environment Variables

Create a backend environment file using the example configuration:

```bash
cp backend/.env.example backend/.env
```

Example configuration (adjust variable names to match your backend configuration):

```env
# Application
PORT=8080
APP_ENV=development

# PostgreSQL
DATABASE_URL=postgres://username:password@localhost:5432/ai_app?sslmode=disable

# OpenAI
OPENAI_API_KEY=your_openai_api_key

# n8n
N8N_BASE_URL=http://localhost:5678
N8N_WEBHOOK_URL=http://localhost:5678/webhook/your-workflow
```

Configure frontend environment variables separately in `frontend/.env.local`, according to the actual frontend implementation.

### 4️⃣ Start Docker Services

```bash
docker compose up -d
```

Check running containers:

```bash
docker compose ps
```

### 5️⃣ Install Backend Dependencies

```bash
cd backend

go mod download
```

Run database migrations:

```bash
go run ./cmd/migrate
```

Start the Go server:

```bash
go run ./cmd/api
```

### 6️⃣ Start Frontend

Open a new terminal:

```bash
cd frontend

npm install

npm run dev
```

Access the application:

🌐 **http://localhost:3000**

### 7️⃣ Start n8n

If n8n is not included in your Docker Compose setup, start it separately:

```bash
npx n8n
```

Access the n8n dashboard:

🔗 **http://localhost:5678**

Configure the required credentials and workflow webhooks before testing AI integrations.

---

## 🔌 Backend API

The backend is organized into handlers, services, repositories, middleware, and routes.

Example API request:

```http
POST /api/v1/submissions
Content-Type: application/json
Authorization: Bearer <token>
```

Example JSON payload:

```json
{
  "message": "Generate an AI-powered response",
  "context": "Client onboarding workflow"
}
```

The exact endpoint paths and payloads should be verified against the backend route definitions.

---

## 🔐 Security Best Practices

- Store API keys in environment variables.
- Never commit `.env` files to GitHub.
- Validate incoming API requests.
- Protect authenticated routes using middleware.
- Use secure database credentials.
- Avoid exposing internal service credentials to the frontend.
- Configure appropriate CORS policies.

---

## 🚀 Future Roadmap

| Feature | Status |
|---|---|
| Go backend architecture | 🟢 Implemented |
| Database migrations | 🟢 Implemented |
| Authentication components | 🟢 Implemented |
| Frontend integration | 🟡 Verify / improve |
| AI workflow integration | 🟡 Verify / improve |
| Automated testing | 🔵 Planned |
| CI/CD with GitHub Actions | 🔵 Planned |
| Production cloud deployment | 🔵 Planned |
| Monitoring and observability | 🔵 Planned |

*Status labels should be updated as features are verified.*

---

## 🧠 What I Learned

Through this project, I am developing practical engineering experience in:

- Full-stack application architecture.
- Golang backend development.
- REST API design and integration.
- PostgreSQL and relational database management.
- Authentication and middleware.
- AI service integration.
- n8n workflow automation.
- Docker-based development.
- Modular and maintainable code organization.

---

## 👨‍💻 About the Developer

<div align="center">

### Nagesh Kumar

**Computer Science & Engineering | Full-Stack Developer**

Interested in backend engineering, distributed systems, cloud technologies, and AI-powered applications.

[![GitHub](https://img.shields.io/badge/GitHub-Nageshkumar01-181717?style=for-the-badge&logo=github)](https://github.com/Nageshkumar01)
[![Email](https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nageshsmp11@gmail.com)

</div>

---

<div align="center">

### ⭐ If you find this project interesting, consider giving it a star!

**Built with ❤️ using Next.js, Go, PostgreSQL, and n8n.**

</div>
