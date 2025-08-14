# WardSonar Technical Guide

## 1. Project Technology Stack Overview
The WardSonar application is a multi-tiered system comprised of a **frontend client**, a **backend API**, and a **PostgreSQL database**.  
The complete stack includes:

- **Frontend:** React + Vite
- **Backend:** Flask (Python) RESTful API
- **Database:** PostgreSQL (hosted on Neon)

---

## 2. Frontend Technology Justification: React & Vite

The frontend includes the **patient feedback interface** and the **staff/manager dashboards**.

### 2.1 React
- **Component-Based Architecture:** Allows creation of encapsulated, reusable UI components (e.g., mood buttons, charts).
- **Declarative Views:** UI updates automatically when data changes.
- **State Management:** Handles dynamic data such as feedback submissions and filters with `useState`, `useReducer`, and hooks.

### 2.2 Vite
- **Fast Development Server:** Hot Module Replacement (HMR) with near-instant reload times.
- **Optimized Production Builds:** Includes code splitting, tree-shaking, and lazy loading for fast load times.

---

## 3. Backend Technology Justification: Flask

The backend processes all data and mediates between the frontend and database.

### 3.1 Flask
- **RESTful API:** Endpoints for resources like `/api/responses` and `/api/wards`.
- **Scalability:** Lightweight and easy to deploy.
- **Extensibility:** Uses Flask extensions like:
  - `Flask-SQLAlchemy` (ORM)
  - `Flask-CORS` (secure frontend-backend communication)

---

## 4. Database Technology Justification: PostgreSQL with Neon

### 4.1 PostgreSQL
- **Data Integrity:** ACID-compliant, ensuring no data loss or corruption.
- **Structured Data:** Supports relationships between wards, submissions, and causes.
- **Mature & Reliable:** Stable for production environments.

### 4.2 Neon
- **Managed & Serverless:** Automatic scaling, backups, and maintenance.
- **Database Branching:** Create isolated copies instantly for testing without affecting production.

---

## 5. Deployment Architecture

- **Frontend:**  
  Deployed on **Netlify** as a static Single Page Application (SPA).  
  Automatic builds & deployments from GitHub.

- **Backend:**  
  Flask API deployed on **Render**.  
  Continuous deployment from GitHub main branch.

- **Database:**  
  Hosted on **Neon** with secure connection to the backend.

**Advantages:**
- Independent updates to each layer.
- Flexible and efficient deployment pipeline.
