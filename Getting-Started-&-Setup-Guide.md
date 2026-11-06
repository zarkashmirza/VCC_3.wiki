# Getting Started & Setup Guide

*(Navigation: [Home](Home) | [Getting Started](Getting-Started) | [User Guide & Features](User-Guide-and-Features) | [Architecture & Contributing](Architecture-and-Contributing))* | *[Credits & Acknowledgements](Credits-&-Acknowledgements)*

This guide provides instructions for setting up a local development environment and deploying the **Alien Archives Industry** platform locally.

---

## System Requirements

Before installing the project, verify that your environment meets the following requirements:

* **Node.js:** `v18.0.0` or higher
* **npm:** `v9.0.0` or higher
* **Git:** `v2.30.0` or higher
* **Database:** SQLite (Default for local development) or PostgreSQL `v14+`

---

## Installation Steps

### 1. Clone the Repository
Clone the repository using Git and navigate to the project root:

```bash
git clone https://github.com/your-username/VCC_3.git
cd VCC_3
```

### 2. Install Dependencies
Install all required project packages:

```bash
npm install
```

### 3. Environment Configuration
Create a `.env` file in the root directory by copying the example template:

```bash
cp .env.example .env
```

Configure your environment variables as needed:
```env
PORT=3000
NODE_ENV=development
DATABASE_URL=sqlite://data.db
```

### 4. Database Migration & Initialization
Initialize the local database schema and seed initial sample data:

```bash
npm run db:migrate
npm run db:seed
```

### 5. Launch Development Server
Start the local application server:

```bash
npm run dev
```

Open your browser and navigate to `http://localhost:3000` to access the portal.