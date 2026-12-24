# 🌍 GeoPrice AI - Intelligent Land Valuation & Potential Analysis Platform
> **Spatio-Temporal AI Platform for Automated Land Valuation & MLOps Ecosystem**  
> An end-to-end spatio-temporal AI platform for automated land valuation, future price trend forecasting, and full-lifecycle model management (MLOps) tailored for Hat Yai City Municipality, Songkhla Province, Thailand.

🌐 **Language:** **🇬🇧 English** | [🇹🇭 ภาษาไทย](docs/README.th.md)

---

## 📑 Table of Contents
1. [Project Overview](#-project-overview)
2. [System Architecture](#-system-architecture)
3. [Tech Stack](#-tech-stack)
4. [Key Features](#-key-features)
   - [Dual-Engine Valuation](#1-dual-engine-valuation)
   - [Satellite Imagery Analysis (2-Stage Hybrid Vision)](#2-satellite-imagery-analysis-2-stage-hybrid-vision)
   - [Automated Retraining (3-State Closed-Loop)](#3-automated-retraining-3-state-closed-loop)
   - [Admin MLOps Console](#4-admin-mlops-console)
5. [Prerequisites](#-prerequisites)
6. [Installation & Quickstart](#-installation--quickstart)
7. [Service Endpoints & Ports](#-service-endpoints--ports)
8. [User & Admin Guide](#-user--admin-guide)
9. [Project Structure](#-project-structure)
10. [Troubleshooting & FAQ](#-troubleshooting--faq)
11. [Credits & License](#-credits--license)

---

## 🚀 Project Overview

**GeoPrice AI** was developed to address delays and inconsistencies in traditional land valuation by combining real cadastral parcel maps from Thailand's Department of Lands and official land appraisal values from the latest cycle of **The Treasury Department** (over 21,718 land parcels in Hat Yai District) with advanced Artificial Intelligence and Machine Learning.

### Highlights:
* **High Speed:** Delivers results via an Asynchronous Job Queue in an average of **1.5 – 3 seconds**.
* **High Accuracy:** Achieves a Mean Absolute Percentage Error (MAPE) of only **~4.25%** compared to official Treasury Department appraised values.
* **Production-Grade Architecture:** Strictly isolates interactive processing workers (Inference) from heavy batch workers (Trainer).
* **Closed-Loop Learning:** Automatically retrains and improves models once parcel data completes all 3 verification states.

---

## 🏗️ System Architecture

The platform runs on a **Containerized Microservices** architecture orchestrated via Docker Compose, consisting of 9 core containers:

```mermaid
flowchart TD
    subgraph ClientLayer [Client & Web Interface]
        Frontend["GeoPrice Frontend\n(React 19 + Vite + Leaflet)\nPort: 5173"]
        AdminWeb["Admin MLOps Console\n(Dashboard & Inspector)"]
    end

    subgraph GatewayLayer [API Gateway & Application Server]
        Backend["FastAPI Backend Server\n(Endpoints, Webhooks & Auth)\nPort: 8000"]
    end

    subgraph StorageLayer [Data & Storage Ecosystem]
        Postgres[("PostgreSQL 15\n(Relational DB & PostGIS)\nPort: 5432")]
        Redis[("Redis 7 (In-Memory Broker)\nDedicated ARQ Job Queues\nPort: 6379")]
        MinIO[("MinIO S3 Object Storage\n(Datasets, Imagery & Models)\nPorts: 9000 / 9001")]
    end

    subgraph ARQQueues [Dedicated Message Queues]
        QInf["arq:queue_inference\n(User Radar Scan & Fast Predictions)"]
        QTrain["arq:queue_training\n(Autonomous Retraining & 3-State Auto)"]
    end

    subgraph AIWorkers [AI & Vision Workers]
        WorkerInf["AI Worker (Inference Engine)\n- XGBoost Spatial Model\n- ARIMAX Time-Series Model\n- YOLOv8 Building Detector (Conf 0.30)\n- FastSAM Foundation Model"]
        WorkerTrain["AI Worker (Trainer Engine)\n- Scikit-Learn / Statsmodels Retrainer\n- YOLOv8 Fine-Tuning Pipeline\n- Batch Auto-Labeling"]
    end

    subgraph MLOpsLayer [MLOps & Data Pipeline]
        MLflow["MLflow Tracking Server\n(Experiment Logs & Registry)\nPort: 5000"]
        LabelStudio["Label Studio\n(HITL Annotation & Review)\nPort: 8080"]
    end

    Frontend -->|HTTP / REST| Backend
    AdminWeb -->|REST API| Backend
    Backend --> Postgres
    Backend --> MinIO
    Backend -->|Enqueue Job| Redis
    Redis -->|Dispatch High-Priority| QInf
    Redis -->|Dispatch Retrain| QTrain
    QInf --> WorkerInf
    QTrain --> WorkerTrain
    WorkerInf --> MinIO
    WorkerTrain --> MinIO
    WorkerTrain --> MLflow
    Backend <--> LabelStudio
```

---

## 💻 Tech Stack

| Layer | Technologies / Tools | Responsibilities |
| :--- | :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS, Leaflet | Interactive geospatial map UI with Dual-Canvas rendering of 21,718 land parcels |
| **Backend API** | Python 3.12/3.13, FastAPI, SQLAlchemy, Pydantic | RESTful API, JWT authentication, async job orchestration, and database operations |
| **AI & ML Frameworks** | XGBoost, Statsmodels (SARIMAX), Scikit-Learn, PyTorch | Spatial land valuation models and econometric time-series forecasting models |
| **Computer Vision** | Ultralytics YOLOv8, FastSAM (Segment Anything), OpenCV | Surrounding building detection and zero-shot roof polygon extraction |
| **Task Queue** | Redis 7, ARQ (Async Redis Queue) | Dedicated asynchronous queues separating Fast Inference from Heavy Training jobs |
| **Database** | PostgreSQL 15, PostGIS | Stores land parcels, 3-state valuation records, and audit/execution history |
| **Object Storage** | MinIO S3 (MinIO S3 Storage) | Stores satellite imagery, training datasets, and model artifacts (`.joblib`, `.pt`) |
| **MLOps Tools** | MLflow, Label Studio | Experiment tracking, model registry, and Human-in-the-Loop (HITL) BBox review |
| **Infrastructure** | Docker, Docker Compose, NVIDIA Container Toolkit | Containerization, service orchestration, and GPU resource allocation |

---

## 🌟 Key Features

### 1. Dual-Engine Valuation
* **XGBoost Spatial Regressor (Slot 1):** Computes baseline land value from 17 spatial features (coordinates, parcel geometry, real OSRM road network distances, urban zoning, and proximity to key landmarks).
* **ARIMAX (1,1,0) Time-Series Model (Slot 2):** The primary production model for general users, forecasting future land price trends over a 1–10 year horizon by integrating macroeconomic factors and inflation rates.
* **Unified Base Price Guarantee:** Ensures a consistent starting base price across all models, anchored to the official Treasury Department appraised value for each parcel.

### 2. Satellite Imagery Analysis (2-Stage Hybrid Vision)
* **AI Radar Scan (200m Radius):** Scans and detects surrounding buildings within a 200-meter radius of a selected coordinate using YOLOv8 with a standard confidence threshold of **0.30**.
* **FastSAM Zero-Shot Roof Polygon Extractor:** Accurately extracts target building roof contours and computes net area in square meters (sq. m.). The foundation model is hosted on **MinIO S3** (`s3://models/foundation_models/FastSAM-s.pt`) with a local caching layer.

### 3. Automated Retraining (3-State Closed-Loop)
Valuation data progresses through a complete 3-state lifecycle:
1. **State 1 (Initial AI Prediction):** AI produces initial price estimates and extracted building bounding boxes.
2. **State 2 (HITL Verification):** Domain experts or admins review and refine the bounding boxes for accuracy.
3. **State 3 (Cadastral Ground Truth):** Actual market prices or official Treasury Department appraised values are recorded.
> ⚡ **Auto-Retrain:** As soon as any parcel completes all 3 states, the system automatically enqueues a `train_price_model` job to the Redis Training Queue to retrain the pricing model.

### 4. Admin MLOps Console
* **Round-by-Round Model Comparison Inspector:** Inspect side-by-side prediction tables comparing **XGBoost vs. ARIMAX vs. Ground Truth** for each evaluation round.
* **Multi-State History Log & Expandable Row:** Review parcel valuation histories with expandable table rows for per-parcel model comparisons.
* **3-Slot Dynamic Model Switcher:** Hot-swap active model files in production without restarting the server.
* **Label Studio & BBox Quick Editor:** Refine bounding boxes directly and sync imagery with Label Studio.

---

## ⚙️ Prerequisites

Before installing, ensure your system has the following software and hardware:
* **Operating System:** Windows 10/11 (WSL2 recommended), Ubuntu 20.04+, or macOS
* **Docker & Docker Compose:**
  * Docker Desktop (Windows / macOS) or Docker Engine v24+ (Linux)
  * Docker Compose v2.20+
* **Git:** For cloning the source repository
* **Memory (RAM):** Minimum 8 GB (16 GB or higher recommended)
* **GPU:** CUDA-compatible NVIDIA GPU (optional; the system automatically falls back to CPU processing if unavailable)

---

## 📥 Installation & Quickstart

### Step 1: Clone the Repository
Open your Terminal (or PowerShell on Windows) and run:
```bash
git clone https://github.com/Pattarapong30/Geo-price.git
cd Geo-price
```

### Step 2: Review Environment Configuration (`.env`)
A default `.env` file is already provided in the root directory. Review or customize it as needed:
```env
POSTGRES_USER=admin
POSTGRES_PASSWORD=password123
POSTGRES_DB=hydrogeo_db

MINIO_ROOT_USER=admin
MINIO_ROOT_PASSWORD=password123

# Label Studio Admin
LABEL_STUDIO_USERNAME=admin@geoprice.ai
LABEL_STUDIO_PASSWORD=password123
LABEL_STUDIO_API_KEY=d8770578dabc6f474c0430e1da66b9f1de12a416
LABEL_STUDIO_ENABLE_LEGACY_API_TOKEN=true

# Vision Model Key
VISION_MODEL_KEY=test yolo/YOLO-test.pt
VISION_MODEL_NAME=YOLO-test
```

### Step 3: Launch Services with Docker Compose
Build and start all 9 service containers in detached (background) mode:
```bash
docker compose up -d --build
```

### Step 4: Verify Container Status
Confirm that all containers are running (`Up`):
```bash
docker compose ps
```
You should see all 9 containers listed:
* `geoprice-postgres`
* `geoprice-redis`
* `geoprice-minio`
* `geoprice-backend`
* `geoprice-mlflow`
* `geoprice-ai-worker-inference`
* `geoprice-ai-worker-trainer`
* `geoprice-label-studio`
* `geoprice-frontend`

---

## 🌐 Service Endpoints & Ports

Once the containers are up and running, access the services via your web browser or client tools at the following endpoints:

| Service | Access URL | Default Credentials |
| :--- | :--- | :--- |
| **GeoPrice Web App (Main Map)** | [http://localhost:5173](http://localhost:5173) | Publicly accessible (no login required) |
| **Admin MLOps Console** | [http://localhost:5173](http://localhost:5173) (Click Admin button or open from menu) | Username: `admin`<br>Password: `geoprice2026` |
| **FastAPI Swagger API Docs** | [http://localhost:8000/docs](http://localhost:8000/docs) | Interactive API documentation & testing UI |
| **MinIO S3 Storage Console** | [http://localhost:9001](http://localhost:9001) | Username: `admin`<br>Password: `password123` |
| **MLflow Experiment Tracking** | [http://localhost:5000](http://localhost:5000) | Direct access to Run Metrics, Loss, and R² Scores |
| **Label Studio Annotation** | [http://localhost:8080](http://localhost:8080) | Username: `admin@geoprice.ai`<br>Password: `password123` |
| **PostgreSQL Database** | `localhost:5432` | User: `admin` \| Pass: `password123` \| DB: `hydrogeo_db` |
| **Redis Broker** | `localhost:6379` | Standard port for ARQ Job Queues |

---

## 📖 User & Admin Guide

### 1. General User View
1. Open your web browser and go to [http://localhost:5173](http://localhost:5173).
2. **Selecting a Land Parcel:**
   * **Click a Parcel:** Click any highlighted land parcel on the map to view official appraisal data from The Treasury Department.
   * **Draw Custom Parcel:** Use the Polygon Tool on the right toolbar to draw a custom area boundary.
3. **AI Radar Scan:**
   * Click directly on a building roof; the system invokes FastSAM and YOLOv8 (Confidence 0.30) to extract roof contours and count surrounding structures within a 200-meter radius.
4. **Future Price Prediction:**
   * In the side panel, select your desired forecast horizon (e.g., +1 to +10 years).
   * Click **"คำนวณและประเมินราคาล่วงหน้า (ARIMAX)"** *(Calculate & Forecast Future Price)*.
   * The ARIMAX engine rapidly computes forecasted price per square wah (THB/sq. wah), total land value, and percentage growth rate.

### 2. Admin MLOps Console
1. Open the Admin console from the web navigation menu and log in with Username: `admin` and Password: `geoprice2026`.
2. **Models & Retrain Tab:**
   * Use the **Round-by-Round Model Comparison Inspector** to compare XGBoost vs. ARIMAX vs. Ground Truth across prediction rounds.
   * Monitor R², MAE metrics, and active model statuses across Slot 1, Slot 2, and Slot 3.
3. **Multi-State & Ground Truth Tab:**
   * Track the 3-state valuation lifecycle.
   * Click **"เทียบโมเดล"** *(Compare Models)* on any row to expand a detailed per-parcel model comparison table.
   * Enter verified market prices or run Cadastral Match—once a parcel reaches all 3 states, Auto-Retrain is triggered automatically.
4. **BBox HITL & Labeling Tab:**
   * Review user-scanned satellite imagery, refine building bounding boxes, and save verified building footprints.

---

## 📁 Project Structure

```text
Geo-price/
├── ai_worker/                     # AI processing container & ARQ job workers
│   ├── contour_extractor.py       # Roof polygon extraction using FastSAM (MinIO S3) & OpenCV
│   ├── worker.py                  # Core entry script for Inference Worker & Trainer Worker
│   ├── Dockerfile                 # Dockerfile installing PyTorch, Ultralytics, and CUDA support
│   └── requirements.txt           # Python dependencies for AI workers
├── backend/                       # Main FastAPI application server container
│   ├── app/
│   │   ├── api/v1/endpoints/      # API endpoints (Admin, Vision, Prediction, Storage, etc.)
│   │   ├── models/                # SQLAlchemy ORM models (LandPlot, PricePrediction, User, etc.)
│   │   ├── schemas/               # Pydantic schemas for request/response validation
│   │   ├── services/              # Integrations for MinIO, Redis Queue, and Label Studio
│   │   └── database.py            # PostgreSQL session & database connection setup
│   ├── Dockerfile                 # Dockerfile for FastAPI Uvicorn server
│   └── requirements.txt           # Python dependencies for Backend
├── frontend/                      # Web Client container (React 19 + TypeScript)
│   ├── src/
│   │   ├── components/            # UI components (Map, AdminDashboard, PredictionPanel, etc.)
│   │   ├── services/              # API clients (api.ts, adminApi.ts, zonePricing.ts)
│   │   ├── App.tsx                # Main Application Component
│   │   └── main.tsx               # Application entry point
│   ├── vite.config.ts             # Vite configuration & reverse proxy setup
│   └── package.json               # Frontend dependencies & scripts
├── mlflow/                        # Dockerfile and MLflow tracking server configuration
├── docs/                          # Documentation, architecture notes, and diagrams
│   └── README.th.md               # Thai documentation (คู่มือภาษาไทย)
├── compose.yml                    # Docker Compose orchestration for all 9 core services
├── .env                           # System environment variables
└── README.md                      # Main English documentation (this file)
```

---

## ❓ Troubleshooting & FAQ

### 1. Port Already in Use
If you encounter an error stating that a port (e.g., `5432`, `6379`, `9000`, `8000`, `5173`) is already bound:
* **Solution:** Stop any conflicting local services running on your host machine (such as a local PostgreSQL or Redis instance), or remap the host-side (left) port mappings in `compose.yml`.

### 2. Slow FastSAM Download on First Run
* **Explanation:** On the first startup of the Inference Worker container, the system downloads `FastSAM-s.pt` from MinIO and caches it locally at `/tmp/geoprice_FastSAM-s.pt`. This takes roughly 1–2 seconds initially, after which subsequent runs load directly from the local cache.

### 3. CUDA Warning on Machines Without an NVIDIA GPU
* **Explanation:** If your machine does not have a dedicated NVIDIA GPU, a CUDA warning may appear in the logs. The system will automatically fall back to CPU execution with full functionality intact.

### 4. Restarting Individual Services
You can restart specific containers without taking down the entire stack:
```bash
docker restart geoprice-backend
docker restart geoprice-ai-worker-inference
docker restart geoprice-frontend
```

---

## 📄 Credits & License

* **Spatial Data Sources:**
  * Land parcels & cadastral boundaries: [Department of Lands, Thailand](https://www.dol.go.th/)
  * Official land appraisal values: [The Treasury Department, Thailand](https://www.treasury.go.th/)
  * Road networks & points of interest: [OpenStreetMap](https://www.openstreetmap.org/) and [OSRM Project](http://project-osrm.org/)
* **Developers:** Students of Prince of Songkla University (PSU), Student IDs: `6710110028`, `6710110138`, `6710110312`
