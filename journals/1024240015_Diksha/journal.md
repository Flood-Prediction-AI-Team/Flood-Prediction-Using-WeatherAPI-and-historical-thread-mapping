# Weekly Progress Journal — Diksha Garg (Roll No: 1024240015)

**Project Name:** Real-Time Flood Risk AI Prediction System
**Group:** 3X11
**Role:** Data Engineer, System Architect, Spatial Logic Developer

---

## Week 1 (Aug 3 - Aug 9): Architecture & Tech Stack Definition
- Participated in project selection meetings and brainstorming sessions.
- Defined the decoupled 3-tier system architecture: Presentation Tier (HTML/JS), Application Tier (Flask API), and Machine Learning Tier (Scikit-Learn).
- Evaluated Leaflet.js for interactive geospatial mapping capabilities.

## Week 2 (Aug 10 - Aug 16): Presentation Materials & Proposal Drafts
- Designed and structured the project pitch presentation slide deck, focusing on clear visual communication of our proposed data fusion approach.
- Handled the drafting of the formal project proposal document, detailing the problem statement, proposed solution, and evaluation criteria.
- Organized the master Gantt Chart tracking template to manage our semester schedule.

## Week 3 (Aug 17 - Aug 23): Data Cleaning & Dataset Merging
- Took ownership of the raw historical datasets collected by Amit.
- Conducted extensive data cleaning in Pandas (handling missing values, standardizing coordinate formats, and removing duplicate entries).
- Successfully merged multiple raw CSV files into the unified `fused_historical_database.csv` used as the ground truth for our spatial indexing.

## Week 4 (Aug 24 - Aug 30): DFD & ER Diagram Engineering
- Drafted and finalized the **Data Flow Diagrams (DFD Level 0, 1, 2)**, visualizing the flow of coordinates to the API, through the fusion engine, and back to the client.
- Designed the **Entity-Relationship (ER) Diagram** outlining the structure of our fused historical database and the feature vector schemas.
- Ensured all diagrams were properly exported and integrated into the MkDocs project structure.

## Week 5 (Aug 31 - Sep 6): Spatial Indexing & Haversine Logic
- Researched and implemented the geospatial mathematics required for threat indexing.
- Coded the Haversine formula logic in Python to calculate the geodesic distance between the user's queried city and the centroids of all historical floods.
- Tested the spatial query algorithm to ensure it accurately returns threat counts within a 100km radius.

## Week 6 (Sep 7 - Sep 13): UI Mapping Integration & Fallback Logic
- Collaborated with Amit to integrate Leaflet.js into the frontend dashboard (`script.js`).
- Programmed the dynamic fly-to animations and the rendering of the 50km geospatial threat radius circles on the map.
- Designed the architectural logic for the "Mock Weather Fallback" system to ensure UI stability if the OpenWeatherMap API rate limits are exceeded.

## Week 7 (Sep 14 - Sep 20): Balanced Training Dataset Construction
- Combined the cleaned **1,548 historical DFO flood events** with baseline normal weather records (`daily_weather.parquet`) in `dataset_fusion.ipynb` to produce `fused_historical_database_balanced.csv`.
- Verified feature distributions across `live_rain_mm`, `humidity_pct`, `wind_speed_ms`, `past_floods_100km`, and `nearest_flood_km` to eliminate class imbalance before model training.
- Documented dataset preprocessing steps and feature schemas for the technical documentation site.

## Week 8 (Sep 21 - Sep 27): Spatial & External Service Class Implementation
- Implemented `LocationQuery`, `WeatherAPIService`, and `HistoricalDatabase` classes inside `Code/backend.py` following our 3-tier object-oriented design.
- Vectorized the $100\text{ km}$ Haversine spatial lookup across all 1,548 flood centroids to compute both `past_floods_100km` and `nearest_flood_km` in milliseconds.
- Built `executeMockFallback()` inside `WeatherAPIService` to return safe baseline telemetry on API timeout or `HTTP 429` rate limits.

## Week 9 (Sep 28 - Oct 4): Dual-Provider Geocoding Failover
- Integrated OpenStreetMap Nominatim (`/search`) with compliant `User-Agent` headers as an automatic failover behind OpenWeatherMap Geocoding (`/geo/1.0/direct`).
- Tested coordinate resolution across international cities, regional towns, and edge-case query strings with leading/trailing whitespace.
- Updated Leaflet.js popup markers and color-coded threat circle styling (`Low`, `Medium`, and `High Risk` visual states).

## Week 10 (Oct 5 - Oct 11): UML Class & Sequence Diagram Engineering
- Designed and finalized the **UML Class Diagram** detailing attributes, visibility modifiers, and composition relationships across all six backend classes and `DashboardUI`.
- Engineered the **UML Sequence Diagram** tracing the end-to-end `GET /predict?city=...` lifecycle, including conditional `alt` blocks for API failover.
- Cross-checked all eight system diagrams for naming and structural consistency across the repository.

## Week 11 (Oct 12 - Oct 18): Software Requirements Specification (SRS) & Design Docs
- Authored the formal Functional Requirements (`FR-1` through `FR-6`) and Non-Functional Requirements (`NFR-1` through `NFR-3`) for the engineering documentation.
- Expanded the MkDocs technical portal with dedicated sections covering Haversine spatial indexing mathematics and 3-tier system architecture.
- Reviewed API error-handling paths (`HTTP 400` and `HTTP 404`) with Amit.

## Week 12 (Oct 19 - Oct 25): Comprehensive 12-Case Verification Test Suite
- Designed and executed a structured 12-case test suite covering major/regional city lookups, missing query inputs, invalid city names, API key failover, and Nominatim fallback.
- Verified exact $100\text{ km}$ Haversine boundary precision using controlled test coordinates at **$99.5\text{ km}$ (included)** versus **$100.5\text{ km}$ (excluded)**.
- Recorded a **100% pass rate (12/12)** across all functional, boundary, and error-handling test cases.

## Week 13 (Oct 26 - Nov 1): Cloud Migration Validation & Deployment Testing
- Assisted in validating the Vercel serverless deployment (`https://flood-risk-ai-chi.vercel.app/`) after bundle optimization and relative `/predict` routing updates.
- Verified warm container RAM cache behavior across consecutive queries and confirmed sub-second end-to-end response times in production.
- Tested mobile and desktop responsive rendering of the Leaflet.js dashboard on the live HTTPS domain.

## Week 14 (Nov 2 - Nov 8): MkDocs Documentation Portal Finalization
- Finalized all Markdown pages and embedded diagram assets in `Docs/` for automated GitHub Pages deployment.
- Verified broken-link checks, navigation structure, and deployment workflow diagrams on the live documentation site.
- Organized project milestone summaries and testing tables for the final report.

## Week 15 (Nov 9 - Nov 15): System Limitations & Future Scope Analysis
- Conducted a critical evaluation of current system boundaries, documenting instantaneous 1-hour rainfall limits, static DFO CSV snapshots, and lack of terrain elevation slopes.
- Formulated concrete future engineering extensions, including 24/72-hour forecast integration, SRTM Digital Elevation Model (DEM) slope features, and municipal webhook alerts.
- Compiled structured comparison tables contrasting static GIS maps, consumer weather APIs, physical hydrological models, and Flood-Risk AI.

## Week 16 (Nov 16 - Nov 22): Final Project Presentation Slide Deck
- Structured and refined the 6-slide final project presentation following the required sequence: *Introduction, Background, Problem Statement, Your Solution, and Results*.
- Summarized key quantitative benchmarks (82% RF accuracy, 1,548 fused DFO events, $< 1\text{ s}$ inference latency, and 95% bundle reduction) for clear visual delivery.
- Rehearsed technical explanations of the spatial indexing pipeline and failover architecture.

## Week 17 (Nov 23 - Nov 29): Final Report Review & Appendix Documentation
- Collaborated with Amit to finalize the UCS503 Final Project Report for **Group 3X11**, authoring the Testing & Results, Limitations & Future Work, and Appendix sections.
- Verified formatting consistency across all tables, equations, references, and embedded UML/DFD figures.
- Completed and reviewed the final weekly progress journal for submission.