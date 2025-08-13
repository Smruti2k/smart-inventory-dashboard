# smart-inventory-dashboard
Building a full-stack inventory intelligence dashboard combining real-time data streams, AI forecasting, and interactive visual analytics to be deployed on AWS\



# 📦 Inventory Intelligence

An **AI-powered inventory management dashboard** for small and medium businesses that combines **real-time sales tracking**, **predictive restocking forecasts**, and **interactive analytics** to help businesses reduce waste, avoid stockouts, and make data-driven inventory decisions.

---

## 🚀 Features

- **🔐 Role-based Authentication**
  - Secure login with JWT, Admin & Staff roles
- **📊 Real-Time Dashboard**
  - Live stock updates using Kafka event streaming
- **🤖 AI Demand Forecasting**
  - Predict next 7–30 days of product demand with Prophet
- **📈 Interactive Visualizations**
  - Sales trends, forecast comparisons, and low-stock alerts
- **⚡ Automated Alerts**
  - Email/SMS notifications via AWS SNS when stock runs low
- **☁️ Cloud-Ready Deployment**
  - Fully containerized with Docker & CI/CD pipeline

---

## 🛠 Tech Stack

**Frontend**
- React + TypeScript + TailwindCSS
- Chart.js / D3.js for data visualization
- WebSocket client for live updates

**Backend**
- Python + FastAPI
- Kafka for event streaming
- Celery + Redis for background jobs
- SQLAlchemy ORM

**Database & Storage**
- PostgreSQL (core data)
- Redis (cache & task queue)

**AI & Forecasting**
- Prophet for demand forecasting
- Pandas + NumPy for preprocessing

**DevOps & Cloud**
- Docker + Docker Compose
- AWS EC2, S3, Lambda, SNS
- GitHub Actions for CI/CD

---

## 📂 Project Structure

inventory-intelligence/
├── backend/
│ ├── app/
│ │ ├── api/ # API routes
│ │ ├── core/ # Config & settings
│ │ ├── models/ # SQLAlchemy models
│ │ ├── services/ # Business logic
│ │ ├── schemas/ # Pydantic schemas
│ │ └── main.py # FastAPI entrypoint
│ ├── tests/ # Unit & integration tests
│ └── Dockerfile
├── frontend/
│ ├── src/ # React source
│ ├── public/
│ └── package.json
├── docker-compose.yml
└── README.md

will add the start services -Working on it
