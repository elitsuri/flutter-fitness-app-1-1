# flutter-fitness-app-1

> Flutter Fitness App 1: Fitness tracker with Flutter, charts, goals, and backend API

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
Flutter, Dart, Spring Boot, PostgreSQL

## 🏗️ Architecture
Three-tier architecture: Flutter, Dart backend, native frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/flutter-fitness-app-1
cd flutter-fitness-app-1

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
