# PROJECT: SmartCity AI — Intelligent City Management System

Act as a senior full-stack software engineer, machine learning engineer, UI/UX designer, database architect, QA engineer and DevOps engineer.

Build a complete, production-style, portfolio-ready web application called **SmartCity AI**, an intelligent urban management and predictive analytics platform.

The application must look and function like a premium enterprise smart city command center.

## 1. Project objective

Develop a centralized city management platform that uses artificial intelligence, machine learning, predictive analytics and simulated real-time data to monitor, analyze and optimize urban infrastructure.

The platform should help city administrators understand current conditions, anticipate potential problems and make data-driven decisions.

Build a fully functional application, not just a static dashboard or frontend prototype.

## 2. Mandatory technology stack

### Frontend
- React.js
- Vite
- JavaScript only — no TypeScript
- Tailwind CSS
- shadcn/ui
- Framer Motion
- Lucide React icons
- React Router
- Axios
- TanStack Query
- Zustand
- Recharts
- Leaflet and React Leaflet

### Backend
- Python
- FastAPI
- Uvicorn
- SQLAlchemy
- Pydantic
- Alembic
- REST APIs
- WebSockets for simulated live updates

### Artificial Intelligence and Machine Learning
- Scikit-learn
- Pandas
- NumPy
- Joblib
- Random Forest
- Linear Regression
- Isolation Forest
- K-Means clustering where appropriate
- Optional Gemini API for natural-language insights

### Database
- PostgreSQL

### Authentication
- JWT authentication
- Secure password hashing
- Role-based access control

### Constraints
- Do not use TypeScript.
- Do not use Supabase.
- Do not use SQLite.
- Do not require dedicated GPU hardware.
- Do not require physical IoT devices.
- Do not depend on paid APIs.
- All core features must work without an external AI API.
- Use realistic, reproducible simulated city data.
- Clearly distinguish simulated data from actual live city data.

## 3. Premium UI/UX design requirements

Design the application to look like a million-dollar enterprise SaaS product.

Use design inspiration from Linear, Apple, Stripe, Vercel and modern urban intelligence platforms, without copying their branding.

### Visual identity
- Primary background: White (#FFFFFF)
- Secondary background: Off-white (#F8F9FA)
- Primary text: Near black (#111111)
- Secondary text: Grey (#6B7280)
- Borders: Light grey (#E5E7EB)
- Primary buttons: Black
- Green: Healthy conditions
- Orange: Warnings
- Red: Critical alerts

White must remain the dominant color throughout the application.

Use status colors sparingly and meaningfully.

### Design requirements
- Premium typography using Inter or Geist.
- Collapsible sidebar navigation.
- Clean top navigation bar.
- Bento-grid dashboard layouts.
- Spacious layouts with consistent alignment.
- Minimal borders and subtle shadows.
- Interactive charts.
- Smooth page transitions.
- Animated statistics counters.
- Skeleton loading states.
- Beautiful empty states.
- Toast notifications.
- Command palette with keyboard shortcuts.
- Responsive layouts for desktop, tablet and mobile.
- Accessible components and keyboard navigation.
- Optional dark mode.

Avoid excessive gradients, glassmorphism, oversized rounded cards, unnecessary colors and generic AI-generated dashboard designs.

## 4. Application pages

Create the following fully functional pages:

1. Landing Page
2. Login
3. Registration
4. City Overview Dashboard
5. Traffic Intelligence
6. Air Quality Monitoring
7. Waste Management
8. Energy Management
9. Water Management
10. Public Safety
11. Infrastructure Monitoring
12. Interactive City Map
13. AI Predictions
14. City AI Assistant
15. Alerts and Notifications
16. Reports and Analytics
17. Simulation Lab
18. Digital Twin
19. User Profile
20. Settings
21. Admin Panel
22. System Health

## 5. City Overview Dashboard

Build a comprehensive city command center displaying:

- City health score.
- Population estimate.
- Active simulated sensors.
- Traffic congestion level.
- Air Quality Index.
- Energy consumption.
- Water consumption.
- Waste collection efficiency.
- Active incidents.
- Critical alerts.
- Infrastructure health.
- City sustainability score.

Include:

- Interactive city map.
- Real-time simulated activity feed.
- Historical trend charts.
- AI-generated or template-based recommendations.
- Department performance comparison.
- Recent incidents.
- Upcoming maintenance requirements.
- City performance heatmap.
- Date-range filters.
- City and zone selection.

Calculate the city health score using a documented weighted formula based on simulated city metrics.

## 6. Traffic Intelligence Module

Create an intelligent traffic monitoring and prediction system.

Features:

- Monitor traffic density across city zones.
- Display average vehicle speed.
- Identify congestion hotspots.
- Predict traffic congestion for upcoming hours.
- Display peak traffic periods.
- Monitor simulated road incidents.
- Analyze historical traffic trends.
- Suggest alternative route corridors.
- Simulate traffic signal optimization.

Machine learning:

Train a lightweight Random Forest model using synthetic historical traffic data.

Input features:
- Hour of the day.
- Day of the week.
- Weather conditions.
- Vehicle count.
- Road capacity.
- Holiday status.
- Road incidents.

Output:
- Predicted congestion percentage.
- Expected traffic density.
- Low, medium or high congestion category.

Clearly label route recommendations as simulated, not verified live navigation.

## 7. Air Quality Monitoring

Develop an environmental monitoring dashboard.

Monitor:

- AQI.
- PM2.5.
- PM10.
- Carbon monoxide.
- Nitrogen dioxide.
- Temperature.
- Humidity.

Features:

- Zone-wise air quality heatmap.
- Pollution trend analysis.
- Historical comparisons.
- Upcoming air quality predictions.
- Pollution alerts.
- Environmental recommendations.
- Highest and lowest pollution zones.

Train a lightweight regression model to predict air quality using synthetic environmental data.

Use a documented AQI calculation or clearly identified simulated AQI values.

## 8. Smart Waste Management

Develop a smart waste collection monitoring system.

Features:

- Simulated smart-bin locations.
- Bin fill percentage.
- Full-bin alerts.
- Collection vehicle tracking simulation.
- Waste generation prediction.
- Collection priority recommendations.
- Collection history.
- Recycling statistics.
- Zone-wise waste reports.

Use machine learning to estimate future bin fill levels.

Use a simple route optimization heuristic to recommend efficient collection sequences.

Do not falsely describe heuristic route optimization as machine learning.

## 9. Energy Management

Build an intelligent energy monitoring module.

Features:

- City-wide energy consumption.
- Zone-wise electricity usage.
- Renewable energy contribution.
- Peak usage monitoring.
- Electricity demand forecasting.
- Abnormal consumption detection.
- Historical energy comparisons.
- Energy-saving recommendations.

Use a regression model to forecast energy demand.

Use Isolation Forest to identify anomalous consumption patterns.

## 10. Water Management

Create a water resource monitoring system.

Features:

- Water consumption by zone.
- Reservoir capacity.
- Water supply availability.
- Pipeline pressure.
- Simulated leakage alerts.
- Water demand forecasting.
- Water quality indicators.
- Consumption efficiency reports.

Use anomaly detection to identify unusual water usage and possible simulated leak events.

## 11. Public Safety

Build a public incident monitoring dashboard.

Features:

- Simulated road accidents.
- Fire incidents.
- Flood warnings.
- Emergency incident locations.
- Incident severity levels.
- Response status.
- Incident timelines.
- Department assignments.
- Incident resolution statistics.

Use only synthetic, non-personal incident data.

Do not implement facial recognition, personal surveillance or predictive crime profiling.

Clearly indicate that this platform is a demonstration and not an actual emergency response system.

## 12. Infrastructure Monitoring

Monitor simulated city assets:

- Roads.
- Bridges.
- Streetlights.
- Public buildings.
- Drainage systems.
- Electricity infrastructure.
- Water pipelines.

Features:

- Asset health score.
- Maintenance history.
- Failure risk prediction.
- Damaged infrastructure reports.
- Maintenance priority ranking.
- Asset lifecycle tracking.
- Scheduled maintenance.

Use lightweight machine learning to estimate maintenance risk based on simulated asset age, usage and condition.

## 13. Interactive City Map

Build a fully interactive city map using Leaflet and OpenStreetMap.

Default demonstration city: Surat, Gujarat, India.

Allow switching between demonstration cities such as:

- Ahmedabad.
- Hyderabad.
- Visakhapatnam.
- Bengaluru.
- Mumbai.

Map features:

- Traffic markers.
- Pollution monitoring stations.
- Smart waste bins.
- Water infrastructure markers.
- Energy stations.
- Emergency incidents.
- Infrastructure assets.
- City zones.
- Interactive popups.
- Zoom controls.
- Heatmap overlays.
- Filterable map layers.
- Searchable locations.

Ensure all generated sensor positions fall within their configured city boundaries.

Include appropriate OpenStreetMap attribution and respect tile usage policies.

Clearly identify synthetic sensor locations and simulated city conditions.

## 14. AI Predictions Center

Create a dedicated machine learning dashboard.

Display predictions for:

- Traffic congestion.
- Air quality.
- Energy demand.
- Water consumption.
- Waste generation.
- Infrastructure maintenance risk.

Include:

- Historical data charts.
- Actual synthetic observations versus predicted values.
- Prediction timestamps.
- Forecast periods.
- Model names.
- Model evaluation metrics.
- Feature importance where supported.
- Prediction error information.
- Model training status.

Use chronological train/test splitting for time-dependent data.

Calculate real evaluation metrics such as MAE, RMSE, R², precision, recall or F1-score where appropriate.

Never hardcode fake model accuracy values.

Save trained models using Joblib.

Provide a model training command that runs on CPU.

## 15. SmartCity AI Assistant

Create an intelligent city data assistant.

Example questions:

- Which city zone has the highest pollution?
- Predict tomorrow's traffic congestion.
- Which smart bins require immediate collection?
- Why is energy consumption increasing?
- Which infrastructure assets require maintenance?
- Generate today's city performance summary.

The assistant must retrieve relevant information from backend APIs and the database.

Support two operating modes:

### AI API mode
Use Gemini API when an API key is configured.

### Offline mode
Use structured intent matching, database queries and template-based insights when no AI API key is available.

The offline mode must remain fully functional.

Display the source of each recommendation and indicate which mode generated the answer.

Never fabricate city statistics.

## 16. Intelligent Alert System

Automatically generate alerts when simulated conditions exceed configurable thresholds.

Examples:

- High air pollution.
- Severe traffic congestion.
- Possible water leakage.
- Excessive energy consumption.
- Full waste bins.
- Infrastructure failure risk.
- Unusual sensor readings.

Alert categories:

- Informational.
- Warning.
- Critical.
- Resolved.

Features:

- Notification center.
- Alert filters.
- Acknowledgement.
- Department assignment.
- Resolution notes.
- Alert history.
- Duplicate alert prevention.
- Configurable thresholds.

## 17. Simulation Lab

Build an interactive simulation engine where administrators can create hypothetical city scenarios.

Allow users to modify:

- Population growth.
- Traffic volume.
- Rainfall.
- Temperature.
- Energy demand.
- Water consumption.
- Waste generation.
- Infrastructure damage.
- Road closures.

Example scenario:

A user increases traffic volume by 40% and simulates heavy rainfall.

The platform should estimate the potential impact on:

- Traffic congestion.
- Road infrastructure.
- Water systems.
- Energy demand.
- City health score.

Display before-and-after comparisons and recommended actions.

Clearly distinguish ML-based forecasts from rule-based scenario calculations.

Store simulation history in PostgreSQL.

## 18. Digital Twin

Create a simplified interactive digital representation of the city.

Include:

- City zones.
- Infrastructure assets.
- Traffic networks.
- Simulated sensors.
- Environmental conditions.
- Energy and water systems.
- Live simulated status updates.

Allow users to select a zone and inspect its operational metrics.

Use an interactive 2D city representation initially.

Optional Three.js visualization may be added only after all core features are completed.

## 19. Reports and Analytics

Generate downloadable reports for:

- Daily city performance.
- Weekly traffic analysis.
- Monthly pollution reports.
- Energy consumption.
- Water consumption.
- Waste management.
- Infrastructure maintenance.
- Incident reports.

Support:

- PDF export.
- CSV export.
- Date-range filtering.
- Zone filtering.
- Department filtering.
- Report history.
- Printable layouts.

Reports must contain actual values retrieved from the application's simulated dataset.

## 20. Simulated Data Engine

Since physical sensors are unavailable, implement a realistic synthetic city data generator.

Generate:

- Traffic records.
- Weather conditions.
- Pollution measurements.
- Waste bin levels.
- Energy consumption.
- Water usage.
- Infrastructure conditions.
- Public incidents.

Requirements:

- Generate at least 90 days of historical data.
- Use a configurable random seed.
- Include daily and weekly patterns.
- Simulate morning and evening traffic peaks.
- Simulate weather-related changes.
- Generate correlated city metrics.
- Introduce realistic sensor anomalies.
- Update simulated sensor readings every 5–15 seconds.
- Allow administrators to pause, resume and reset simulation.
- Limit retained high-frequency readings to prevent excessive database growth.
- Make updates available through WebSockets.
- Prevent duplicate simulation workers from running concurrently.

Add a visible **Simulation Mode** indicator throughout the application.

## 21. Database architecture

Create a normalized PostgreSQL database with appropriate relationships, indexes, constraints and timestamps.

Required tables:

- users
- roles
- cities
- zones
- sensors
- sensor_readings
- traffic_records
- air_quality_records
- waste_bins
- waste_collection_records
- energy_records
- water_records
- infrastructure_assets
- maintenance_records
- incidents
- alerts
- predictions
- model_metrics
- simulation_runs
- reports
- assistant_conversations
- assistant_messages
- audit_logs
- user_settings

Implement:

- Primary and foreign keys.
- Database migrations.
- Seed scripts.
- Pagination.
- Efficient time-series queries.
- Transaction management.
- Connection pooling.

## 22. REST API architecture

Create versioned APIs using the `/api/v1` prefix.

### Authentication
- POST /auth/register
- POST /auth/login
- POST /auth/refresh
- POST /auth/logout
- GET /auth/me

### Dashboard
- GET /dashboard/overview
- GET /dashboard/health-score
- GET /dashboard/trends

### City management
- GET /cities
- GET /cities/{id}
- GET /cities/{id}/zones

### Traffic
- GET /traffic/current
- GET /traffic/history
- POST /traffic/predict

### Environment
- GET /environment/air-quality
- GET /environment/history
- POST /environment/predict

### Waste
- GET /waste/bins
- GET /waste/collection
- POST /waste/optimize

### Energy
- GET /energy/current
- GET /energy/history
- POST /energy/predict

### Water
- GET /water/current
- GET /water/history
- POST /water/predict

### Infrastructure
- GET /infrastructure/assets
- GET /infrastructure/maintenance
- POST /infrastructure/predict

### Incidents
- GET /incidents
- POST /incidents
- PATCH /incidents/{id}

### AI
- POST /ai/chat
- GET /ai/predictions
- GET /ai/model-metrics
- GET /ai/recommendations

### Alerts
- GET /alerts
- PATCH /alerts/{id}/acknowledge
- PATCH /alerts/{id}/resolve

### Simulation
- POST /simulation/run
- GET /simulation/history
- POST /simulation/start
- POST /simulation/pause
- POST /simulation/reset

### Reports
- GET /reports
- POST /reports/generate
- GET /reports/{id}/download

### System
- GET /health
- GET /system/status

### WebSocket
- /ws/city/live

Provide complete OpenAPI and Swagger documentation.

Implement validation, authorization, consistent response structures, pagination and proper HTTP status codes.

## 23. User roles

### Administrator
- Manage users.
- Configure cities and sensors.
- Manage simulation.
- Configure alert thresholds.
- View audit logs.
- Retrain ML models.
- Access system settings.

### City Operator
- Monitor city conditions.
- Manage incidents.
- Resolve alerts.
- Generate reports.
- Run simulations.

### Viewer
- View dashboard.
- View analytics.
- Explore city map.
- Access permitted reports.

Enforce all permissions on the backend, not only in the frontend.

## 24. Project folder structure

Use the following scalable monorepo structure:

    SmartCity-AI/
    ├── frontend/
    │   ├── public/
    │   ├── src/
    │   │   ├── assets/
    │   │   ├── components/
    │   │   ├── layouts/
    │   │   ├── pages/
    │   │   ├── features/
    │   │   ├── hooks/
    │   │   ├── services/
    │   │   ├── stores/
    │   │  