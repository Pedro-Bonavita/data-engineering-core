# Data Engineering Core Lab 🚀

Welcome to my central technical laboratory for **Data Engineering**! This repository is structured to represent the core phases of the **Data Engineering Lifecycle**.

It showcases practical concepts in data ingestion, quality validation, ETL pipeline development, and local infrastructure setup.

---

## 🛠️ Technology Stack
* **Language:** Python 3.10+
* **Libraries & Frameworks:** Pandas, Requests, Python-dotenv
* **Infrastructure & Orchestration:** Docker, Docker Compose, PostgreSQL, pgAdmin 4
* **Environments:** Debian Linux & Windows 10

---

## 📂 Repository Structure

The code is organized into decoupled modules, reflecting clean code principles and industrial design patterns:

```
data-engineering-core/
├── 📂 ingestion/        # API calls, raw extraction, and external source integrations
│   ├── api_extract_weather.py
│   ├── limpeza_dados.ipynb
│   ├── music_etl_pipeline.py
│   └── script_etl_kaggle.ipynb
│
├── 📂 validation/       # Enforcing business rules & SOP validations on batch variables
│   └── extraction_batch_validation.py
│
└── 📂 pipelines/        # Structured ETL processes (Extract, Transform, Load)
    ├── README.md        # Documentation for the pipelines
    └── etl_statistics_healthcare.ipynb
```

---

## 🧪 Modules Overview

### 1. Ingestion (`/ingestion`)
* **`api_extract_weather.py`**: A robust integration with the **Open-Meteo REST API** to retrieve historical weather parameters (Precipitation, Temperature).
  * *Concepts:* Error handling, request timeout protection, coordinates configuration, Pandas normalization, and safe local persistence.
* **`music_etl_pipeline.py`**: A complete simulated in-memory Extract, Transform, Load (ETL) pipeline.
  * *Concepts:* Standardizing string casing/spacing, parsing composite records, load execution with duplicate prevention, and generating formatted structural reports.
* **`limpeza_dados.ipynb` & `script_etl_kaggle.ipynb`**: Notebooks for exploration, cleaning, and preprocessing of raw Kaggle datasets.

### 2. Validation (`/validation`)
* **`extraction_batch_validation.py`**: A parameter validation interface modeled after industrial resin extraction operating standards (SOPs).
  * *Concepts:* Temperature variance monitoring, nested dictionary search, fail-safe validations, and status flag triggers.

### 3. Pipelines (`/pipelines`)
* **`etl_statistics_healthcare.ipynb`**: Healthcare ETL and statistical analysis notebook that ingests patient records, performs formatting, stay duration calculations, data deduplication, and prints structured demographic stats with Seaborn distribution visualization.
  * *Concepts:* In-memory data cleansing, time duration computation, float rounding, descriptive statistics, and frequency distribution plotting.

---

## 🚀 Getting Started

### Prerequisites
* **Python 3.10+** (using `venv` or `poetry`)
* **Docker & Docker Compose**

### Running a Python Script
1. Clone this repository.
2. Initialize a local virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Linux/macOS
   # OR
   .venv\Scripts\activate     # On Windows
   ```
3. Install required packages:
   ```bash
   pip install requests pandas
   ```
4. Run any module directly, for example:
   ```bash
   python ingestion/api_extract_weather.py
   ```

### Spinning Up the Database Infrastructure
To launch PostgreSQL and pgAdmin local containers:
1. Navigate to the infrastructure folder:
   ```bash
   cd infrastructure
   ```
2. Start the services in detached mode:
   ```bash
   docker compose up -d
   ```
3. Open pgAdmin in your browser at `http://localhost:8080` (Credentials: `admin@de.com` / `admin_password`) and connect to the Postgres database on port `5432`.

---
*Developed by Pedro Bonavita — Focused on Data Engineering and Robust Systems.*
