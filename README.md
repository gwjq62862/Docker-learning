# Docker Course: MERN Application

This project is a full-stack MERN (MongoDB, Express, React, Node.js) application developed as part of a Docker course. It demonstrates how to containerize a modern web application, manage multi-container setups using Docker Compose, and prepare for production deployment.

## 🚀 Project Overview

The application consists of:
- **Frontend**: A React application built with Vite and TypeScript.
- **Backend**: A Node.js server using Express and TypeScript.
- **Database**: MongoDB (connected via Mongoose).

## 📂 Project Structure

```text
.
├── docker-course-main/
│   ├── code/               # Project source code
│   │   ├── client/         # React frontend
│   │   ├── server/         # Express backend
│   │   └── docker-compose.yml
│   └── notes/              # Educational materials
```

## 🛠️ Prerequisites

Before you begin, ensure you have the following installed:
- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/install/)
- [Node.js](https://nodejs.org/) (for local development)

## 🚦 Getting Started

### 1. Environment Setup

Create a `.env` file in the `docker-course-main/code/` directory and add your MongoDB connection string:

```env
MONGODB_URI=your_mongodb_connection_string
PORT=5000
```

### 2. Running with Docker Compose

To start the entire stack (Frontend + Backend), navigate to the `docker-course-main/code` directory and run:

```bash
docker-compose up --build
```

- **Frontend**: Accessible at [http://localhost](http://localhost) (Port 80)
- **Backend**: Accessible at [http://localhost:5000](http://localhost:5000)

### 3. Local Development

If you want to run the services individually without Docker:

#### Backend
```bash
cd docker-course-main/code/server
npm install
npm run dev
```

#### Frontend
```bash
cd docker-course-main/code/client
npm install
npm run dev
```



