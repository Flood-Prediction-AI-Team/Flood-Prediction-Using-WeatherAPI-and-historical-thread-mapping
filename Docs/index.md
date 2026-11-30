<div style="display: flex; align-items: center; gap: 14px; margin-bottom: 16px;">
  <img src="https://raw.githubusercontent.com/Flood-Prediction-AI-Team/Flood-Prediction-Using-WeatherAPI-and-historical-thread-mapping/main/assets/tiet-logo-red.png" alt="TIET Logo" style="height: 46px; width: auto; margin: 0;">
  <div style="line-height: 1.4;">
    <strong>UCS503: Software Engineering (Project — Group 3X11)</strong><br>
    <strong>Thapar Institute of Engineering &amp; Technology, Patiala</strong>
  </div>
</div>

# 🌊 Flood-Risk AI: Real-Time Flood Prediction & Threat Mapping System
### *Dual-Source Meteorological Ingestion, Geospatial Haversine Indexing & Random Forest Inference Platform*

<div class="badges" markdown>
[![Live Web App](https://img.shields.io/badge/Live%20App-Vercel%20Deployed-brightgreen?style=flat-square&logo=vercel)](https://flood-risk-ai-chi.vercel.app/)
[![Frontend](https://img.shields.io/badge/Frontend-HTML5%20%2F%20CSS3%20%2F%20Leaflet.js-199900?style=flat-square&logo=leaflet&logoColor=white)](https://leafletjs.com/)
[![Backend](https://img.shields.io/badge/Backend-Python%20%2F%20Flask-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![ML Engine](https://img.shields.io/badge/ML%20Engine-Scikit--Learn%201.9.0-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Data Fusion](https://img.shields.io/badge/Data%20Fusion-DFO%20%2B%20EM--DAT%20%2B%20OpenWeather-09A3D5?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](https://github.com/Flood-Prediction-AI-Team/Flood-Prediction-Using-WeatherAPI-and-historical-thread-mapping)
</div>

---

## 👥 Academic & Team Profile

| Role | Team Member | Roll Number | Department |
| :--- | :--- | :--- | :--- |
| **Project Lead, ML Pipeline, 3-Tier Backend & Cloud Deployment** | **Amit Bishnoi** | `1024240005` | Computer Science & Engineering (AIML) |
| **Data Fusion, Haversine Spatial Logic, UML Modeling & GIS Lead** | **Diksha Garg** | `1024240015` | Computer Science & Engineering (AIML) |

- **Academic Supervisor & Lab Instructor:** **Dr. Jeelani Asif** (Department of Computer Science & Engineering, TIET Patiala)
- **Course Code & Group:** UCS503 — Software Engineering Project (**Group 3X11**, Academic Year 2026–27 ODD)
- **Live Production Dashboard:** [https://flood-risk-ai-chi.vercel.app/](https://flood-risk-ai-chi.vercel.app/)
- **GitHub Repository:** [Flood-Prediction-Using-WeatherAPI-and-historical-thread-mapping](https://github.com/Flood-Prediction-AI-Team/Flood-Prediction-Using-WeatherAPI-and-historical-thread-mapping)

---

## 📌 Executive Overview

Traditional flood risk assessment models rely almost exclusively on static topographical and historical datasets, failing to adapt when sudden extreme precipitation events occur. Conversely, modern meteorological APIs provide live atmospheric telemetry (temperature, humidity, wind speed, rainfall) but lack awareness of whether a region has historically saturated terrain, vulnerable river basins, or recurring flood epicenters.

!!! abstract "The Real-Time Threat Assessment Problem"
    There is a critical operational gap between **live meteorological telemetry** and **historical geospatial vulnerability**. Identical rainfall volumes (e.g., 80 mm/hr) may cause zero disruption in well-drained arid regions while triggering catastrophic flash flooding in historically flood-prone basins.

**Flood-Risk AI** bridges this gap through an automated, sub-second geospatial inference pipeline deployed live on Vercel:
1. **Live Meteorological Ingestion:** Resolves target city coordinates via OpenWeatherMap Geocoding (with OpenStreetMap Nominatim fallback) and fetches live temperature, humidity, wind velocity, and 1-hour precipitation volume.
2. **Geospatial Haversine Indexing:** Computes exact great-circle distances between the queried location and `1,550` fused historical disaster centroids (Dartmouth Flood Observatory & EM-DAT, spanning 1985–2026) to count past floods within a **100 km radius** and locate the nearest epicenter.
3. **Random Forest Risk Classification:** Evaluates the fused live-and-historical 5-feature vector via a pruned **Scikit-Learn Random Forest Classifier** (`97.05%` accuracy) cached in RAM to output an actionable **LOW RISK, MEDIUM RISK, or HIGH RISK** classification rendered on an interactive Leaflet.js map.

---

## ✨ Key Platform Capabilities

<div class="grid cards" markdown>

-   :material-weather-pouring: **Live OpenWeatherMap API Telemetry & Failover**

    ---

    Fetches real-time atmospheric parameters (`temp_c`, `humidity_pct`, `wind_speed_ms`, `live_rain_mm`) and geocoded coordinates worldwide, featuring OpenStreetMap Nominatim geocoding failover, dry-weather `0.0 mm` rainfall extraction, and `execute_mock_fallback()` resilience.

-   :material-map-marker-radius: **Geospatial Haversine Threat Indexing**

    ---

    Executes geodesic distance calculations (`R = 6371.0 km`) across `1,550` verified historical flood centroids to quantify localized flood frequency within a **100 km buffer zone** and pinpoint the exact distance (in km) to the nearest historical flood epicenter.

-   :material-database-sync: **Multi-Source Historical & Normal Weather Fusion**

    ---

    Combines **DFO (1985–2010)** and **EM-DAT (2000–2026)** disaster records (`fused_historical_database.csv`) with `1,500` baseline daily weather observations (`daily_weather.parquet`) and overlapping decision boundaries (`fused_historical_database_balanced.csv`, `3,050` rows) to prevent overfitting.

-   :material-forest: **Pruned Random Forest Risk Classifier**

    ---

    Trains a 100-tree ensemble classifier (`max_depth=2`, `min_samples_split=40`, `scikit-learn==1.9.0`) across 5 environmental and spatial features (`live_rain_mm`, `humidity_pct`, `wind_speed_ms`, `past_floods_100km`, `nearest_flood_km`) achieving **97.05% test accuracy**.

-   :material-map-search: **Interactive Glassmorphism GIS Dashboard**

    ---

    Features a full-viewport **Leaflet.js** map (`templates/index.html`, `static/`) with automated `flyTo` camera transitions, dynamic **50 km** color-coded threat radius overlays, and compact frosted-glass HUD cards displaying live weather, historical threat metrics, and ML verdicts.

-   :material-cloud-check: **Serverless Vercel REST Architecture**

    ---

    Decoupled 3-tier object-oriented Flask backend (`Code/backend.py` + `Code/app.py`) using relative `/predict?city=<name>` routing, module-level singleton RAM caching (`< 1 s` latency), and `.vercelignore` bundle optimization (`< 1 MB` deploy footprint).

</div>

---

## 🏗️ System Architecture & Layered Decomposition

Flood-Risk AI decouples geospatial map visualization, REST API orchestration, spatial indexing, and machine learning inference across 4 modular layers:

<div class="grid cards" markdown>

-   :material-monitor-dashboard: **Presentation & GIS Layer (`templates/` & `static/`)**

    ---

    - Full-screen Leaflet.js map viewport served directly by Flask with dynamic **50 km** color-coded risk radius rings.
    - Compact glassmorphism HUD cards displaying Live Weather, Historical Threat (`100 km` count & nearest epicenter), and ML Risk Prediction.
    - Asynchronous relative `fetch('/predict?city=...')` client with keyboard (`Enter`) trigger and HTTP `400`/`404` alert banners.

-   :material-server-network: **API Gateway & 3-Tier OOP Core (`backend.py` & `app.py`)**

    ---

    - Stateless `/predict` GET endpoint managed by `PredictionController` with structured HTTP `400` and `404` error responses.
    - `DataFusionEngine` orchestrates `LocationQuery`, `WeatherAPIService`, `HistoricalDatabase`, and `MLPredictor`.
    - Exposed via `Code/app.py` WSGI entrypoint for **Vercel's serverless Python runtime** with module-level RAM singleton caching.

-   :material-compass-rose: **Geospatial & Feature Fusion Engine (`HistoricalDatabase`)**

    ---

    - Computes Haversine great-circle distances against all `1,550` cached historical flood epicenters (`Centroid_X`, `Centroid_Y`).
    - Extracts exact `100 km` regional flood frequency (`past_floods_100km`) and minimum epicenter proximity (`nearest_flood_km`).
    - Assembles the 5-feature Pandas DataFrame (`live_rain_mm`, `humidity_pct`, `wind_speed_ms`, `past_floods_100km`, `nearest_flood_km`) matching training schema order.

-   :material-brain: **Offline Data Engineering & ML Training (`Merged_dataset/` & `train_model.ipynb`)**

    ---

    - Consolidates historical DFO (`1985–2010`) and EM-DAT (`2000–2026`) flood events into `1,550` verified spatial records.
    - Integrates `1,500` PyArrow Parquet normal-weather samples (`3,050` total balanced rows) with overlapping class boundaries.
    - Serializes the pruned 100-tree `RandomForestClassifier` (`97.05%` accuracy) into `flood_model.pkl` via `joblib`.

</div>

---

## 📊 Engineering Benchmarks & Verification Metrics

Flood-Risk AI has been evaluated across data fusion integrity, predictive accuracy, cloud optimization, and end-to-end test verification:

| Evaluation Metric | Target Engineering Specification | Achieved Production Benchmark | Verification Scope |
| :--- | :--- | :--- | :--- |
| **Classification Accuracy** | ≥ 88.0% | **97.05% (0.97)** | Stratified 80/20 train-test split (`610` test rows) across `3,050` balanced records |
| **End-to-End Inference Latency** | ≤ 2.5 s | **< 1.0 s (Warm RAM Cache)** | Live OpenWeatherMap fetch, Haversine scan, and cached Random Forest prediction |
| **Fused Dataset Scale** | ≥ 2,000 Records | **3,050 Records** | `1,550` DFO/EM-DAT flood events (`1985–2026`) + `1,500` normal weather samples |
| **Geospatial Indexing Radius** | 100 km Threat Buffer | **Exact Haversine (km)** | Boundary-verified (`99.5 km` included vs. `100.5 km` excluded) across `1,550` centroids |
| **Vercel Bundle Optimization** | < 5 MB Serverless Size | **< 1 MB (95% Reduction)** | `.vercelignore` excludes `19.5 MB` of raw training datasets and notebooks |
| **System Verification Suite** | ≥ 95% Pass Rate | **100% Verified (12/12)** | Covers geocoding, Nominatim/mock failovers, dry-weather `0 mm` rain, and HTTP `400`/`404` |

---

## 🚀 Live Deployment & Interactive Demonstration

The Flood-Risk AI dashboard is deployed live at **[https://flood-risk-ai-chi.vercel.app/](https://flood-risk-ai-chi.vercel.app/)** and can also be run locally with a single Flask server.

### 1. Running the Full-Stack Application Locally

```bash
# 1. Clone the repository and navigate to Code/
git clone [https://github.com/Flood-Prediction-AI-Team/Flood-Prediction-Using-WeatherAPI-and-historical-thread-mapping.git](https://github.com/Flood-Prediction-AI-Team/Flood-Prediction-Using-WeatherAPI-and-historical-thread-mapping.git)
cd Flood-Prediction-Using-WeatherAPI-and-historical-thread-mapping/Code

# 2. Install pinned Python dependencies
pip install -r requirements.txt

# 3. Create a .env file inside Code/ with your OpenWeatherMap API key
echo "WEATHER_API_KEY=your_openweathermap_api_key_here" > .env

# 4. Start the Flask server (serves both dashboard UI and /predict API)
python backend.py