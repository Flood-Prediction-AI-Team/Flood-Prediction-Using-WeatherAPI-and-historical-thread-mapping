![Flood-Risk AI — Real-time flood prediction using historical threat mapping and OpenWeather API](assets/readme-header.svg)

**[Live Web Dashboard (Vercel)](https://flood-risk-ai-chi.vercel.app/)** &nbsp;·&nbsp; **[Project Documentation (GitHub Pages)](https://Flood-Prediction-AI-Team.github.io/Flood-Prediction-Using-WeatherAPI-and-historical-thread-mapping/)** &nbsp;·&nbsp; **[Final Report (PDF)](Docs/project-report-final/final_report.pdf)**

---

## Project Overview

Traditional flood prediction models often rely solely on static geographical records, while modern weather APIs provide real-time atmospheric metrics without historical disaster context.

The **Real-Time Flood Risk AI Prediction System** is a deployed full-stack machine learning application for **UCS503 — Software Engineering** at **Thapar Institute of Engineering and Technology (TIET), Patiala**. It fuses live meteorological telemetry with spatial proximity analysis of historical flood centroids to classify localized flood risk in real time.

- **Real-Time Telemetry & Geocoding:** Resolves any global city or region and fetches live temperature (`°C`), humidity (`%`), wind speed (`m/s`), and 1-hour precipitation (`mm`) via OpenWeatherMap APIs with automatic fallback resilience.
- **100 km Haversine Spatial Threat Indexing:** Computes geodesic distances against historical disaster records to count past floods within a `100 km` radius and locate the nearest historical epicenter.
- **ML Risk Classification:** Runs a pruned **Random Forest Classifier** (`flood_model.pkl`) cached in memory for low-latency serverless inference across **Low Risk**, **Medium Risk**, and **High Risk** tiers.
- **Interactive GIS Dashboard:** Pairs a frosted glassmorphism HUD with a **Leaflet.js** map that flies to searched coordinates and draws a color-coded `50 km` threat radius overlay.

---

## Interactive Architecture Pipeline

Use the pan and zoom controls on the diagram below, or expand any pipeline stage to inspect its exact class, data contract, and failover logic.

```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "background": "#FFFFFF",
    "primaryColor": "#F8FAFC",
    "primaryTextColor": "#0F172A",
    "primaryBorderColor": "#CBD5E1",
    "lineColor": "#0F4C81",
    "secondaryColor": "#EFF6FF",
    "tertiaryColor": "#FFFFFF",
    "fontFamily": "Helvetica, Arial, sans-serif",
    "fontSize": "13px"
  }
}}%%
flowchart TB
    subgraph Client ["Presentation Layer (Browser)"]
        UI["Leaflet.js Dashboard<br/>static/script.js"]
    end

    subgraph API ["Flask Serverless API (Code/app.py & backend.py)"]
        PC["PredictionController<br/>GET /predict?city=..."]
        LQ["LocationQuery<br/>geocode_city()"]
        WS["WeatherAPIService<br/>fetch_live_weather()"]
        HD["HistoricalDatabase<br/>Haversine 100 km"]
        DF["DataFusionEngine<br/>5-Feature Vector"]
        ML["MLPredictor<br/>flood_model.pkl"]
    end

    subgraph External ["External APIs & Local Data"]
        OWM["OpenWeatherMap API<br/>(Fallback: Nominatim / Mock)"]
        CSV["fused_historical_database.csv<br/>1,548 Events (2000–2010)"]
    end

    UI -->|"HTTP GET"| PC
    PC --> LQ
    LQ -.->|"Geocoding"| OWM
    LQ -->|"lat, lon"| DF
    DF --> WS
    WS -.->|"Live Weather"| OWM
    DF --> HD
    HD -.->|"Centroid Lookup"| CSV
    DF -->|"5 Features"| ML
    ML -->|"Low / Medium / High"| PC
    PC -->|"JSON + 50 km Ring"| UI

    style Client fill:#F8FAFC,stroke:#CBD5E1,stroke-width:1px
    style API fill:#FFFFFF,stroke:#0F4C81,stroke-width:1.5px
    style External fill:#EFF6FF,stroke:#93C5FD,stroke-width:1px
```

<details>
<summary>Stage 1 — City Geocoding (<code>LocationQuery</code>)</summary>

* **Input:** `city` query string from `GET /predict?city=<query>`.
* **Primary Lookup:** OpenWeatherMap Geocoding API (`/geo/1.0/direct`).
* **Fallback:** OpenStreetMap Nominatim (`/search`) when primary lookup fails or times out.
* **Error Handling:** Missing `city` returns HTTP `400`; unresolvable queries return HTTP `404`.

</details>

<details>
<summary>Stage 2 — Live Weather Ingestion (<code>WeatherAPIService</code>)</summary>

* **Endpoint:** OpenWeatherMap Current Weather API (`/data/2.5/weather`, metric units).
* **Extracted Fields:** `temp_c` (UI display), `live_rain_mm` (`rain.1h`, defaults to `0.0`), `humidity_pct`, `wind_speed_ms`.
* **Fallback:** Triggers `execute_mock_fallback()` (`25.0 °C`, `0.0 mm`, `50.0%`, `3.0 m/s`) if the API key is missing, rate-limited, or unreachable.

</details>

<details>
<summary>Stage 3 — 100 km Haversine Indexing (<code>HistoricalDatabase</code>)</summary>

* **Dataset:** `fused_historical_database.csv` (`1,548` verified DFO × EM-DAT flood centroids, cached in module RAM).
* **Computation:** Great-circle distance (`R = 6371.0 km`) from queried `(lat, lon)` to every `(Centroid_Y, Centroid_X)`.
* **Outputs:** `past_floods_100km` (count of events within `<= 100 km`) and `nearest_flood_km` (minimum distance in km).

</details>

<details>
<summary>Stage 4 — Feature Fusion (<code>DataFusionEngine</code>)</summary>

* **Assembled 5-Feature Vector:** `['live_rain_mm', 'humidity_pct', 'wind_speed_ms', 'past_floods_100km', 'nearest_flood_km']`.
* **UI Passthrough:** Returns `temp_c`, coordinates, historical count, nearest epicenter distance, and predicted tier as a single JSON payload.

</details>

<details>
<summary>Stage 5 — ML Inference & GIS Rendering (<code>MLPredictor</code> + Leaflet.js)</summary>

* **Model:** Preloaded `flood_model.pkl` (`RandomForestClassifier`, `n_estimators=100`, `max_depth=2`, `min_samples_split=40`, `scikit-learn 1.9.0`).
* **Output Classes:** `0` → **Low Risk** (green), `1` → **Medium Risk** (amber), `2` → **High Risk** (red).
* **Map Update:** `static/script.js` flies to `(lat, lon)`, drops an interactive popup, populates the telemetry cards, and draws a color-coded `50 km` circle overlay.

</details>

---

## Datasets & Model Training

- **Historical Threat Database (`fused_historical_database.csv`):** `1,548` cross-verified flood events (`2000–2010`) created by inner-joining **Dartmouth Flood Observatory (DFO)** records (`1985–2010`) with **EM-DAT** disaster records (`2000–2026`) on year, month, and normalized country name, retaining satellite centroid coordinates (`Centroid_X`, `Centroid_Y`) and hydrological severity (`Severity__`).
- **Model Training (`Code/train_model.ipynb`):** Combines the `1,548` historical flood records with `1,500` baseline normal-weather days sampled from `daily_weather.parquet` (`3,048` total samples) with overlapping class boundaries. Evaluated on a stratified 80/20 split (`610` test rows), achieving **97.05% test accuracy** with aggressive pruning (`max_depth=2`, `min_samples_split=40`) to prevent rigid-threshold overfitting.
- **Archived Balanced Output (`fused_historical_database_balanced.csv`):** Output snapshot from `dataset_fusion.ipynb` combining the `1,548` flood rows with `1,000` baseline weather samples (`2,548` rows).

---

## Repository Structure

```text
.
├── .github/                                           # GitHub Actions & MkDocs CI/CD workflows
├── .vscode/                                           # Local VS Code workspace configurations
├── assets/                                            # Project assets, logos & readme-header.svg
├── Code/                                              # Production application & ML code (Vercel Root)
│   ├── Merged_dataset/                                # Historical & balanced flood datasets
│   │   ├── normal_dataset/                            # Baseline city, country, and parquet weather data
│   │   ├── dataset_fusion.ipynb                       # Spatial-temporal dataset merging notebook
│   │   ├── dfo_masterlist.csv                         # Dartmouth Flood Observatory (DFO) records
│   │   ├── fused_historical_database.csv              # Production spatial lookup database (1,548 rows)
│   │   ├── fused_historical_database_balanced.csv     # Class-balanced dataset snapshot (2,548 rows)
│   │   └── historical_dataset.csv                     # EM-DAT historical flood archive (2000–2026)
│   ├── static/                                        # Production CSS & JS served by Flask
│   │   ├── script.js                                  # Relative /predict API client & Leaflet map logic
│   │   └── style.css                                  # Glassmorphism HUD & responsive dashboard styling
│   ├── templates/                                     # Flask HTML templates
│   │   └── index.html                                 # Main real-time prediction dashboard UI
│   ├── .env                                           # Local API credentials (Git ignored)
│   ├── .vercelignore                                  # Excludes raw datasets & notebooks from deploy
│   ├── app.py                                         # Vercel WSGI serverless entrypoint
│   ├── backend.py                                     # 3-Tier Flask API, OpenWeather service & ML inference
│   ├── flood_model.pkl                                # Trained Random Forest classifier (scikit-learn 1.9.0)
│   ├── requirements.txt                               # Pinned Python dependencies for Vercel
│   └── train_model.ipynb                              # Model training & evaluation notebook
├── Docs/                                              # Complete UCS503 documentation & submission artifacts
│   ├── Diagrams/                                      # 8 UML & system architecture diagrams
│   ├── Gantt Chart/                                   # Project schedule & milestone tracker (.xlsx / .pdf)
│   ├── journals/                                      # Individual weekly progress journals (Markdown)
│   │   ├── 1024240005-Amit/
│   │   │   └── journal.md                             # Weekly progress journal (Amit Bishnoi)
│   │   └── 1024240015_Diksha/
│   │       └── journal.md                             # Weekly progress journal (Diksha Garg)
│   ├── project-report-final/                          # Final project report & presentation artifacts
│   │   ├── final_presentation.pdf
│   │   ├── final_report.pdf
│   │   └── main.tex
│   ├── project-report-prototype-stage/                # Prototype stage report & slides
│   │   ├── main.tex
│   │   ├── prototype_presentation.pptx.pdf
│   │   └── prototype_report_final.pdf
│   ├── index.md                                       # MkDocs documentation homepage
│   └── Test_Cases_pdf.pdf                             # Software verification & test cases suite
├── Research Proposal/                                 # Academic proposal document & slides (LaTeX & PDF)
│   ├── main.tex
│   ├── proposal_presentation.pptx.pdf
│   └── proposal_report.pdf
├── site/                                              # Compiled MkDocs static site (Git ignored)
├── .gitattributes
├── .gitignore
├── LICENSE
├── mkdocs.yml                                         # MkDocs Material static site configuration
└── README.md
```

---

## Running Locally

1. **Clone the repository and navigate to `Code/`:**
   ```bash
   git clone [https://github.com/Flood-Prediction-AI-Team/Flood-Prediction-Using-WeatherAPI-and-historical-thread-mapping.git](https://github.com/Flood-Prediction-AI-Team/Flood-Prediction-Using-WeatherAPI-and-historical-thread-mapping.git)
   cd Flood-Prediction-Using-WeatherAPI-and-historical-thread-mapping/Code
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure your OpenWeatherMap API key:**
   Create a `.env` file inside `Code/`:
   ```env
   WEATHER_API_KEY=your_openweathermap_api_key_here
   ```

4. **Start the Flask server:**
   ```bash
   python backend.py
   ```
   Open **`http://127.0.0.1:5000`** in your browser.

---

## Project Team

| Name | Roll Number | Contributions |
| :--- | :--- | :--- |
| **Amit Bishnoi** | `1024240005` | Backend Architecture (`backend.py`, `app.py`), ML Training (`flood_model.pkl`), Frontend Dashboard, MkDocs Portal & Vercel Deployment |
| **Diksha Garg** | `1024240015` | Data Cleaning & Fusion (`Merged_dataset/`), Backend Architecture (`backend.py`, `app.py`), Haversine Spatial Indexing, UML & Architecture Diagrams, LaTeX Reports, Gantt Chart, Leaflet Integration & Vercel Deployment |