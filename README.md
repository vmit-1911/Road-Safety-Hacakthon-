# ResQLink – Emergency Crash Detection & Response Platform

> **Demo / Prototype Notice**: ResQLink is a software prototype using simulated telemetry, demo hospital records, and demo authentication. It is not connected to physical IoT hardware or live emergency services.

---

## 1. Theme and Problem

**Theme**: Road Safety & Emergency Response Coordination

When a vehicle collision or two-wheeler fall occurs—especially on highways or during off-peak hours—emergency response is often delayed by three gaps:
1. **Delayed Awareness**: Control rooms do not immediately know a collision has occurred or where it happened.
2. **Fragmented Coordination**: Vehicle alerts, emergency operators, ambulances, and hospitals lack a single connected workflow.
3. **Unverified & Mismatched Triage**: Dispatching without checking hospital trauma/neurosurgery capabilities wastes critical time.

---

## 2. Solution Overview

**ResQLink** is a full-stack emergency crash-detection and response-coordination platform that connects:
- **Admin / Control Room**: Full fleet oversight, live incident monitoring, geospatial heatmaps, detection analytics, and system configuration.
- **Emergency Operators**: Sensor-evidence inspection, human verification (distinguishing real crashes from potholes/hard braking), medical triage entry, and hospital matching.
- **Ambulance Drivers**: Mobile-first, accessible interface (English & Tamil + optional Read Aloud) with large touch targets (`>=56px`) for assignment acceptance, navigation status, pickup, and hospital arrival.
- **Hospital Staff**: Incoming ambulance alerts and trauma-bay readiness confirmation.

---

## 3. How It Works

### Architecture
```
Vehicle / Demo Telemetry ──► FastAPI Ingestion (/api/v1/events/ingest)
                                  │
                                  ▼
                       Signal Processing & Feature Extraction
                       (3-axis Accel, Gyro, Jerk, Tilt, GNSS)
                                  │
                                  ▼
                       Rule-Based Crash Detector (v1.1.0)
                                  │
                                  ▼
                       Operator Verification & Audit Trail
                       (7-State Lifecycle + Immutable Audit)
                                  │
                                  ▼
                       Medical Triage & Hospital Matching
                       (Clinical Suitability First, Then ETA)
                                  │
                                  ▼
                       Ambulance Navigation & Hospital Desk
```

### Tech Stack
- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS v4, React Router, Recharts, Leaflet + OpenStreetMap, Lucide React.
- **Backend**: Python 3.10, FastAPI, SQLAlchemy 2.0, Pydantic, SQLite (local dev) / PostgreSQL-ready.

---

## 4. Setup and Run

### Prerequisites
- Node.js 18+ and npm
- Python 3.10+ and pip

### 1. Start the Backend
```powershell
cd backend
pip install -r requirements.txt
python -m app.seed
uvicorn app.main:app --reload --port 8000
```
API docs: `http://localhost:8000/docs`

### 2. Start the Frontend
```powershell
npm install
npm run dev
```
Open `http://localhost:5173/`

---

## 5. Data or Components

- **Current Data Source**: Simulated demonstration data (`backend/app/seed.py`, `src/data/mockData.ts`) and controlled synthetic sensor sequences.
- **Public Datasets Audited (Stage A)**:
  - *UAH-DriveSet* (10 Hz smartphone IMU, normal/aggressive driving — no collisions).
  - *NHTSA Crash-Test Database* (kHz lab crash tests).
  - *MobiFall / SisFall* (human-fall rotational proxy).
- **Data Readiness Tooling**: `backend/scripts/audit_dataset.py`, `backend/scripts/standardize_dataset.py`, and `backend/scripts/collect_and_validate.py`.

---

## 6. Results

- **Backend Automated Tests (`cd backend; python -m pytest -v`)**: **37 passed, 0 failed** covering ingestion, idempotency/duplicate prevention, signal processing, rule-based crash detection, bounded adaptive calibration, offline queue/backoff, escalation, hospital matching, and end-to-end motorcycle collision workflow.
- **Frontend Build (`npx tsc --noEmit; npm run build`)**: **0 TypeScript errors**, Vite production bundle built cleanly.
- **Where It Fails / Known Limitations**:
  - No physical IoT hardware or live cellular/GNSS stream is connected.
  - No real-world labelled Indian two-wheeler crash dataset is available yet, so detection thresholds are synthetic-data hypotheses rather than clinically/field-validated ML accuracy.
  - Travel-time estimates use Haversine distance without live traffic; hospital bed availability is simulated.

---

## 7. Demo and Pitch Links

- **Live Demo / Repo**: https://github.com/vmit-1911/Road-Safety-Hacakthon-.git
- **Demo Video**: *(Add your demo video link here)*
- **Pitch Deck**: *(Add your pitch deck link here)*

---

## 8. Team

- **Team Member 1**: *(Name — Role / Contribution)*
- **Team Member 2**: *(Name — Role / Contribution)*
- **Team Member 3**: *(Name — Role / Contribution)*
