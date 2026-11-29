# Weekly Progress Journal — Amit Bishnoi (Roll No: 1024240005)

**Project Name:** Real-Time Flood Risk AI Prediction System
**Group:** 3X11
**Role:** Project Lead, ML Engineer, API & Frontend Developer

---

## Week 1 (Aug 3 - Aug 9): Project Inception & Research
- Guided initial brainstorming sessions with Diksha to finalize the concept of an AI-driven, real-time flood prediction system.
- Conducted preliminary research on defining the problem statement, specifically focusing on the gap between static historical models and live meteorological data.
- Explored potential tech stacks and decided on a Flask/Python backend coupled with a Scikit-Learn Random Forest model.

## Week 2 (Aug 10 - Aug 16): Git Repository Setup & Initial Structure
- Initialized the team's GitHub repository (`Flood-Prediction-Using-WeatherAPI-and-historical-thread-mapping`).
- Set up local git environments, established branching workflows, and created the primary project folder structure (`Code`, `Docs`, `Merged_dataset`).
- Configured the initial MkDocs environment for our documentation site using the Material theme.

## Week 3 (Aug 17 - Aug 23): Historical Data Collection & API Prototyping
- Led the primary data collection phase, scouring open-source databases for global historical flood centroids, severity indices, and past occurrence counts.
- Investigated the OpenWeatherMap REST API to understand JSON response structures for temperature, humidity, wind speed, and precipitation.
- Built a minimal Python script to verify live API ingestion and test rate limits.

## Week 4 (Aug 24 - Aug 30): UML Use Case Design & Documentation
- Designed and engineered the standalone **UML Use Case Diagram** and **Activity Diagram** using draw.io, mapping out end-user interactions against the system backend and external APIs.
- Pushed updates to the MkDocs documentation site (`index.md`), detailing the proposed system architecture and pipeline stages.
- Supported Diksha in refining the Pitch Slide Deck materials.

## Week 5 (Aug 31 - Sep 6): Feature Engineering & ML Pipeline Setup
- Developed the `feature_engineering.py` logic to normalize live API metrics alongside the historical proximity counts.
- Created the core ML Jupyter Notebook (`train_model.ipynb`) to handle data ingestion for the training phase.
- Began drafting the logic for synthetic overlapping training data (introducing Gaussian noise) to prevent model overfitting.

## Week 6 (Sep 7 - Sep 13): Frontend Dashboard Implementation
- Architected the frontend UI layout for the prediction dashboard using HTML5 and CSS3.
- Engineered the responsive search bar and dynamic risk status indicator cards (Low, Medium, High).
- Started integrating vanilla JavaScript logic to handle asynchronous fetch requests from the UI to our Flask backend.

## Week 7 (Sep 14 - Sep 20): Random Forest Training & Boundary Calibration
- Completed model training in `train_model.ipynb` using a 100-tree Scikit-Learn Random Forest classifier (`n_estimators=100`, `random_state=42`) over the balanced 5-feature dataset.
- Calibrated Gaussian boundary noise injection across rainfall and flood-proximity thresholds, achieving **82% (`0.82`) multi-class accuracy** across *Low*, *Medium*, and *High Risk* tiers without rigid rule overfitting.
- Serialized the trained model weights into `flood_model.pkl` (`scikit-learn==1.9.0`) for backend inference.

## Week 8 (Sep 21 - Sep 27): Decoupled 3-Tier Backend Refactoring
- Refactored the Flask server logic inside `Code/backend.py` into clean object-oriented classes (`PredictionController`, `DataFusionEngine`, and `MLPredictor`).
- Implemented standardized JSON error responses (`HTTP 400` for missing city queries and `HTTP 404` for unresolvable locations).
- Connected live OpenWeatherMap Current Weather and Geocoding REST endpoints into the unified prediction pipeline.

## Week 9 (Sep 28 - Oct 4): Glassmorphism HUD & Relative API Routing
- Refined the dark-mode glassmorphism Heads-Up Display (HUD) across `templates/index.html` and `static/style.css` for desktop and mobile viewports.
- Replaced hardcoded `http://127.0.0.1:5000` fetch URLs in `static/script.js` with relative `/predict?city=...` routing so frontend and backend communicate seamlessly under a single HTTPS domain.
- Added loading spinners and user-friendly error alert banners for invalid city inputs.

## Week 10 (Oct 5 - Oct 11): In-Memory Singleton Caching & Latency Tuning
- Engineered module-level singleton RAM caching (`_DB_INSTANCE` and `_PREDICTOR_INSTANCE`) inside `Code/backend.py` to eliminate repeated CSV and `.pkl` disk reads per request.
- Benchmarked end-to-end API response times, reducing repeat prediction latency to **under 1 second**.
- Secured API key injection via environment variables (`WEATHER_API_KEY`) and verified `.env` exclusion from Git tracking.

## Week 11 (Oct 12 - Oct 18): UML Collaboration & Sequence Diagram Refinement
- Designed and refined the **UML Collaboration Diagram** in draw.io, modeling the `End User` actor, eight collaborating objects, and hierarchical decimal message passing (`1` through `8`, including self-loop `4.7: normalizeData`).
- Reviewed the **UML Sequence Diagram** with Diksha to ensure method signatures and `alt` fallback blocks matched `Code/backend.py`.
- Updated software architecture documentation pages inside `Docs/`.

## Week 12 (Oct 19 - Oct 25): Serverless WSGI Entrypoint & Vercel Setup
- Created `Code/app.py` to expose the Flask WSGI application entrypoint required by Vercel's serverless Python runtime.
- Configured Vercel project settings, encrypted environment variables, and GitHub `main` branch CI/CD auto-deployment webhooks.
- Prioritized OpenWeatherMap Geocoding as the primary coordinate resolver to prevent shared cloud datacenter IP throttling.

## Week 13 (Oct 26 - Nov 1): Bundle Optimization & Live Cloud Deployment
- Configured `.vercelignore` to exclude `19.5 MB` of raw training datasets and Jupyter notebooks, shrinking the production deployment bundle by **95% (`20.5 MB` to `< 1 MB`)**.
- Verified the live production web application at `https://flood-risk-ai-chi.vercel.app/` across multiple global and regional city queries.
- Engineered the **UML Deployment Diagram** illustrating Client Browser, Vercel Edge/Serverless Runtime, OpenWeatherMap/Nominatim services, and GitHub Pages.

## Week 14 (Nov 2 - Nov 8): GitHub Pages MkDocs Portal & Repository Sync
- Configured automated documentation builds on GitHub Pages (`https://Flood-Prediction-AI-Team.github.io/Flood-Prediction-Using-WeatherAPI-and-historical-thread-mapping/`).
- Resolved Git object staging and branch synchronization issues when committing high-resolution UML and DFD diagram assets to the repository.
- Updated repository `README.md` with live application links, architecture summaries, and setup instructions.

## Week 15 (Nov 9 - Nov 15): End-to-End Integration & Cloud Verification
- Executed live integration checks against the Vercel deployment alongside Diksha's 12-case test suite, confirming a **100% pass rate (12/12)** across functional, boundary, and failover scenarios.
- Verified graceful degradation under simulated API timeout and invalid key conditions.
- Captured live production dashboard outputs for documentation and evaluation records.

## Week 16 (Nov 16 - Nov 22): Final Project Presentation & Demo Preparation
- Co-developed the 6-slide final project presentation covering *Introduction, Background, Problem Statement, Your Solution, and Results*.
- Prepared live demonstration queries showcasing real-time telemetry fusion, $50\text{ km}$ Leaflet.js threat radius overlays, and sub-second cloud inference.
- Reviewed system architecture and ML validation metrics for viva evaluation.

## Week 17 (Nov 23 - Nov 29): Final LaTeX Report & Journal Completion
- Compiled and formatted the complete UCS503 Final Project Report in LaTeX for **Group 3X11**, integrating all eight UML/system diagrams, TikZ architecture pipelines, SRS specifications, and quantitative results.
- Verified all citations, section structures, and appendix records prior to final submission to Jeelani Sir.
- Finalized and committed the completed weekly engineering progress journal.