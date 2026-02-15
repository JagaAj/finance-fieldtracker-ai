# Finance FieldTracker AI
## System Design Document

---

## 1. Architecture Overview

Finance FieldTracker AI follows a modular architecture:

Agent Device (GPS + Visit Events)
        ↓
Backend API (Data Ingestion)
        ↓
Database (Raw Data Storage)
        ↓
Feature Engineering Layer
        ↓
AI Anomaly Detection Engine
        ↓
Risk Scoring Service
        ↓
Dashboard & Alert System

---

## 2. Technology Stack

Frontend:
- React
- Mapbox or Google Maps API
- Chart.js for risk trends

Backend:
- Spring Boot / Node.js (REST API)

Database:
- PostgreSQL (relational data)
- Indexed time-series table for GPS logs

AI Engine:
- Python
- Scikit-learn
- Isolation Forest

Deployment:
- Docker-based services
- Optional cloud deployment (AWS / Azure)

---

## 3. Data Flow

1. Agent sends GPS + visit data via API
2. Backend stores raw data in database
3. Daily job extracts behavioral features per agent
4. Feature vectors passed to AI model
5. Model outputs anomaly score
6. Risk scoring service normalizes to 0–100
7. Dashboard displays insights and alerts

---

## 4. Feature Engineering Layer

For each agent (daily aggregation):

Feature Vector:

- f1: avg_visit_duration
- f2: visit_duration_variance
- f3: visits_per_day
- f4: total_distance
- f5: idle_time_ratio
- f6: stationary_time_ratio

Features are standardized before model training.

---

## 5. AI Model Design

Model Type:
- Isolation Forest (unsupervised anomaly detection)

Reason:
- No labeled fraud data required
- Effective for high-dimensional outlier detection
- Computationally efficient

Training Strategy:
- Rolling 30-day behavioral dataset
- Retraining frequency: Daily or weekly

Output:
- Anomaly probability (0–1)

Normalization:
- Risk Score = anomaly_probability × 100

---

## 6. Risk Scoring Logic

Final Risk Score combines:

- AI anomaly probability
- Temporal weighting (recent anomalies weighted higher)

Temporal decay:
- Exponential decay
- Half-life: 7 days

Risk Levels:
- 0–30: Low
- 31–60: Medium
- 61–100: High

---

## 7. Explainability Strategy

Explainability is implemented by:

- Feature importance scoring from Isolation Forest
- Distance-from-baseline comparison
- Displaying top 3 abnormal features per agent

Example:
"Agent's visit duration variance is 2.8x peer median."

---

## 8. Security Design

- JWT-based authentication
- Role-based authorization
- AES-256 encryption at rest
- TLS encryption in transit
- Audit logging for all data access

---

## 9. Scalability Strategy

- AI engine separated as independent service
- Horizontal scaling for backend API
- Indexed database queries
- Caching risk scores for dashboard efficiency

---

## 10. Demo Strategy (Hackathon Implementation)

For hackathon demonstration:

- Simulated GPS dataset
- 10 normal agents
- 2 abnormal agents with manipulated patterns
- Real-time anomaly score updates
- Live dashboard showing risk escalation
