# PROJECT MASTER DOCUMENT

# Industrial Energy Intelligence Platform

### AI-Powered Industrial Load Forecasting, Electrical Analytics & Intelligent Monitoring

**Project Category:** Data Science + Business Analytics + Electrical Engineering + Industrial Automation + Generative AI

**Development Timeline:** 4–6 Weeks (Initial Prototype)

**Primary Objective:** Build an end-to-end industrial energy intelligence system combining Machine Learning, electrical engineering concepts, explainable AI, RAG-based assistance and PLC/SCADA integration.

---

# 1. PROJECT OVERVIEW

## 1.1 Project Vision

The Industrial Energy Intelligence Platform is an integrated, data-driven system designed to forecast industrial electricity consumption, analyse electrical operating parameters, identify abnormal consumption patterns and provide intelligent decision support to industrial energy managers and electrical engineers.

The project combines traditional Data Science techniques with electrical engineering, industrial automation and modern AI technologies.

Rather than developing an isolated machine learning model, the objective is to create a complete industrial analytics prototype that demonstrates how historical energy data, predictive models, electrical measurements, automation systems and AI-based assistance can work together.

The platform will have four major layers:

1. Data Engineering & Business Analytics Layer
2. Machine Learning & Predictive Intelligence Layer
3. AI Intelligence & Explainability Layer
4. Electrical Engineering & Industrial Automation Layer

All four layers will be integrated into a unified application using Streamlit, Power BI and suitable industrial communication interfaces.

## 1.2 Refined Problem Statement

Industrial facilities consume substantial amounts of electricity, and their energy requirements fluctuate according to production schedules, machine operating conditions, working shifts and electrical loading.

Inefficient energy utilisation, unexpected demand fluctuations, poor power factor and inadequate monitoring can increase operational costs and affect electrical system efficiency.

Traditional monitoring systems primarily focus on displaying historical or real-time measurements. They may not provide sufficient predictive intelligence or explainable insights for proactive decision-making.

The proposed system aims to address these challenges by developing an intelligent industrial energy management prototype that:

- Forecasts electricity consumption for upcoming intervals.
- Analyses historical energy consumption patterns.
- Monitors active power, reactive power and power factor.
- Identifies unusual electrical consumption patterns.
- Explains machine learning predictions using SHAP.
- Provides a RAG-based assistant for electrical knowledge and project analytics.
- Integrates simulated PLC and SCADA environments for industrial monitoring.
- Generates actionable recommendations for energy efficiency and operational planning.

## 1.3 Primary Dataset

**UCI Steel Industry Energy Consumption Dataset**

Source: [https://archive.ics.uci.edu/](https://archive.ics.uci.edu/)

Dataset characteristics:

- 35,040 observations.
- 15-minute sampling interval.
- Historical industrial electricity consumption data.
- Collected from a steel industry in South Korea during 2018.
- Contains 11 columns, including target and input variables.

Important variables:

| Variable | Description |
|---|---|
| Usage_kWh | Electricity consumption |
| Lagging_Current_Reactive.Power_kVarh | Lagging reactive energy |
| Leading_Current_Reactive_Power_kVarh | Leading reactive energy |
| CO2(tCO2) | Recorded CO2 emissions |
| Lagging_Current_Power_Factor | Lagging power factor |
| Leading_Current_Power_Factor | Leading power factor |
| NSM | Number of seconds from midnight |
| WeekStatus | Weekday or weekend |
| Day_of_week | Day of the week |
| Load_Type | Light, Medium or Maximum |

The exact column names should be verified against the downloaded CSV.

**Important dataset limitations:**

- The dataset represents historical industrial measurements, not a live industrial plant.
- It does not provide complete voltage and current sensor streams.
- It does not provide genuine PLC tags or SCADA records.
- It does not directly provide tariff structures or actual maintenance costs.
- It should not be treated as a complete real-time industrial automation dataset.

Simulated electrical measurements and PLC data will therefore be introduced as a separate extension of the project.

---

# 2. COMPLETE PROJECT ARCHITECTURE

The project will consist of four interconnected layers.

## LAYER 1: DATA ENGINEERING & BUSINESS ANALYTICS

**Purpose:** Understand historical industrial energy consumption, prepare the dataset and generate meaningful operational and business insights.

### A. Data preparation and preprocessing

Technologies:

- Python
- Pandas
- NumPy
- Jupyter Notebook

Activities:

1. Dataset loading and inspection.
2. Data cleaning and validation.
3. Missing-value analysis.
4. Duplicate detection.
5. Datetime conversion.
6. Outlier investigation.
7. Feature engineering.
8. Time-based feature extraction.
9. Lag feature generation.
10. Rolling statistics.

Potential engineered features:

- Hour of day.
- Day of week.
- Weekend indicator.
- Previous interval consumption.
- Previous one-hour consumption.
- Previous-day same-interval consumption.
- Rolling mean.
- Rolling standard deviation.

All features must be generated using information available at the forecast origin.

### B. SQL-based data analytics

Technology: PostgreSQL or MySQL.

Create a relational database to store historical consumption data, model predictions, electrical measurements and analytical outputs.

Perform analytical queries to answer questions such as:

- Which day records the highest electricity consumption?
- Which working hours have maximum energy demand?
- How does electricity consumption vary between weekdays and weekends?
- Which load category consumes the most energy?
- What is the relationship between reactive energy and power factor?
- Which periods show unusual consumption?

### C. Exploratory Data Analysis

Technologies: Matplotlib, Seaborn.

Visualisations:

- Electricity consumption distribution.
- Hourly consumption patterns.
- Daily and weekly consumption trends.
- Load category distribution.
- Active and reactive energy relationships.
- Power factor distribution.
- Correlation analysis.
- Seasonal and time-based patterns.

### D. Power BI Business Intelligence Dashboard

Purpose: Provide an executive-level overview of industrial energy consumption.

Proposed dashboard KPIs:

- Total electricity consumption.
- Average energy consumption.
- Maximum demand.
- Peak consumption period.
- Average power factor.
- Reactive energy consumption.
- Consumption by day and shift.
- Forecasted electricity demand.
- Forecasting error.

The dashboard should focus on operational efficiency, energy utilisation and business interpretation rather than displaying charts without context.

---

## LAYER 2: MACHINE LEARNING & PREDICTIVE INTELLIGENCE

**Purpose:** Develop forecasting and anomaly detection capabilities to identify future energy requirements and unusual consumption patterns.

### A. Industrial Load Forecasting

Primary target: `Usage_kWh`

Two forecasting experiments will be developed.

**Experiment 1: 15-minute-ahead forecasting**

Predict electricity consumption for the next 15-minute interval.

**Experiment 2: 60-minute-ahead forecasting**

Predict electricity consumption four 15-minute intervals ahead.

The forecasting models must use only information available at the time the prediction is generated.

### B. Machine Learning Algorithms

Baseline models:

- Persistence forecasting.
- Same-time previous-day forecasting.
- Linear Regression.

Advanced models:

- Random Forest Regressor.
- XGBoost Regressor.
- SARIMAX (optional comparison).

### C. Model Evaluation

Evaluation metrics:

- MAE
- RMSE
- R²
- WAPE or MAPE where appropriate.

Use chronological train-validation-test splitting rather than random splitting.

Prevent target leakage by excluding future-period measurements and target-derived variables.

In particular, contemporaneous CO2, reactive power and power-factor measurements must not be used if they would not be available at the forecast origin.

`Load_Type` must also be checked for target-derived information before inclusion.

### D. Anomaly Detection

Develop an additional module to identify unusual electricity consumption.

Potential methods:

- Residual-based anomaly detection.
- Statistical thresholding.
- Isolation Forest (optional).

Examples:

- Unexpected consumption increase.
- Unusual consumption reduction.
- Abnormal deviation from forecast.
- Unusual reactive energy patterns.

The system should distinguish between statistical anomalies and verified electrical faults.

### E. Prediction API

The trained forecasting model should be saved and exposed through a reusable prediction service.

The service should accept input features and return:

- Forecasted electricity consumption.
- Forecast horizon.
- Prediction timestamp.
- Model version.
- Forecast uncertainty, if a validated interval method is implemented.

This service will be consumed by the Streamlit application and other project modules.

---

## LAYER 3: AI INTELLIGENCE, EXPLAINABILITY & GENERATIVE AI

This layer introduces AI features that make the platform more interpretable and interactive.

It consists of two major modules.

### MODULE A: SHAP Explainable AI

Technology: SHAP.

Purpose: Explain why the machine learning model produces particular electricity consumption forecasts.

Features:

1. Global feature importance.
2. SHAP summary plots.
3. Individual prediction explanations.
4. SHAP waterfall plots.
5. Feature contribution analysis.

Example:

If the model forecasts unusually high electricity consumption, the system should identify which input features contributed most to the prediction.

Possible contributing features:

- Previous electricity consumption.
- Recent rolling average.
- Time of day.
- Historical consumption pattern.
- Previous reactive power measurements, if used as valid lagged features.

The explanation should distinguish learned statistical associations from actual electrical causes.

### MODULE B: RAG-BASED INDUSTRIAL ENERGY ASSISTANT

Project name: Industrial Energy Intelligence Assistant.

Purpose: Create an AI assistant capable of answering electrical engineering questions and analysing information generated by the project.

The chatbot will have three major capabilities.

**Capability 1: Electrical Knowledge Assistant**

Answer questions such as:

- What is active power?
- What is reactive power?
- What is power factor?
- Why does low power factor increase current for a given active power?
- What is the purpose of capacitor banks?
- What is the difference between PLC and SCADA?
- What is OPC UA?
- How does industrial load forecasting work?

Knowledge sources:

- Electrical engineering reference material.
- Power systems documentation.
- PLC documentation.
- SCADA documentation.
- Industrial energy management manuals.
- Manufacturer technical documentation.

**Capability 2: Project Analytics Assistant**

The chatbot should retrieve information from the project's SQL database and analytics services.

Example questions:

- What was the average electricity consumption yesterday?
- Which day had the highest demand?
- What is the predicted consumption for the next 15 minutes?
- Which load category consumes the most electricity?
- What is the model's recent forecasting error?

Numerical answers must come from actual database queries or prediction services, not fabricated LLM responses.

**Capability 3: Prediction Explanation Assistant**

The chatbot should use structured model predictions and SHAP outputs.

Example questions:

- Why is the next interval predicted to have high consumption?
- Which features influenced the prediction?
- What caused the forecasting error to increase?
- How does the current forecast compare with historical consumption?

The assistant should provide grounded explanations and cite relevant documentation when discussing electrical knowledge.

### RAG Technical Architecture

Recommended technologies:

- LangChain or LlamaIndex.
- Sentence Transformers or an embedding API.
- FAISS or Chroma vector database.
- LLM API.
- Streamlit chat interface.

Architecture:

Technical Documents → Document Extraction → Chunking → Embeddings → Vector Database → Retrieval → LLM → Grounded Answer.

Project data questions should use SQL/database tools and structured APIs rather than relying on vector retrieval alone.

---

## LAYER 4: ELECTRICAL ENGINEERING & INDUSTRIAL AUTOMATION

**Purpose:** Connect the Data Science application with electrical engineering principles and a simulated industrial monitoring environment.

This layer is intended to demonstrate EEE knowledge and practical PLC/SCADA concepts.

### A. Electrical Parameter Monitoring

The system should support monitoring of:

- Voltage.
- Current.
- Active power.
- Reactive power.
- Apparent power.
- Power factor.
- Frequency.
- Energy consumption.

Initially, these measurements will be generated through software simulation.

Later, actual electrical measurement hardware may be integrated.

### B. Electrical Calculations

For a balanced three-phase system:

Apparent power:

S = √3 × VL × IL

Active power:

P = √3 × VL × IL × cos(φ)

Reactive power:

Q = √3 × VL × IL × sin(φ)

Power factor:

PF = P/S

The application should include an electrical calculation module to demonstrate the relationship between voltage, current, active power, reactive power and power factor.

Calculations must account for the measurement configuration and units.

The UCI dataset does not contain all measurements needed to independently reconstruct three-phase electrical quantities. Additional simulated electrical measurements will be maintained separately.

### C. PLC Integration

Primary environment:

- Siemens TIA Portal.
- Siemens PLCSIM.

Purpose:

Create a simulated industrial electrical monitoring environment.

Proposed PLC tags:

| PLC tag | Data type | Description |
|---|---|---|
| Voltage | REAL | Line voltage |
| Current | REAL | Line current |
| Active_Power | REAL | Active power |
| Reactive_Power | REAL | Reactive power |
| Power_Factor | REAL | Power factor |
| Frequency | REAL | Electrical frequency |
| Energy | REAL | Energy consumption |
| Machine_Status | BOOL | Equipment operating state |

These are proposed simulated tags, not actual measurements from the historical dataset.

### D. SCADA Integration

Primary environment to explore:

Siemens WinCC.

Purpose:

Develop a supervisory monitoring interface for the simulated electrical system.

Proposed SCADA functions:

- Display electrical measurements.
- Monitor equipment status.
- Visualise consumption trends.
- Display electrical parameter alarms.
- Show operating conditions.
- Display demand threshold warnings.

SCADA will handle operational monitoring, while the Streamlit application will provide advanced analytics and AI-based decision support.

### E. Industrial Communication Protocols

Explore:

1. OPC UA.
2. Modbus TCP.
3. MQTT (optional).

OPC UA will be investigated as the preferred communication approach between the simulated industrial environment and the Python application.

The actual protocol implementation will depend on PLC simulation capabilities, software licensing and available interfaces.

### F. Electrical Anomaly Monitoring

Implement configurable demonstration rules for:

- Low power factor.
- Unexpected reactive power increase.
- Abnormal electricity consumption.
- High demand.
- Frequency deviations.
- Unusual load behaviour.

These are monitoring alerts, not certified electrical protection functions.

The experimental ML model and RAG chatbot must not directly operate electrical breakers, contactors, capacitor banks or other industrial control equipment.

PLC protection and deterministic control logic must remain independent.

---

# 3. COMPLETE SYSTEM INTEGRATION

The four layers must communicate through defined interfaces.

Overall architecture:

Electrical Sensors / Simulated Electrical Measurements  
↓  
PLC Simulation (TIA Portal + PLCSIM)  
↓  
OPC UA / Modbus Communication Layer  
↓  
Data Acquisition and Python Processing  
↓  
SQL Database  
↓  
Machine Learning Prediction Service  
↓  
SHAP Explainability + Anomaly Detection  
↓  
Streamlit Application + RAG Assistant

Power BI will consume the prepared historical and analytical datasets for business reporting.

SCADA will independently display simulated operational measurements and configured alarms.

Streamlit will act as the main unified interface for advanced analytics, model predictions, explainability and AI-assisted decision support.

### Important data separation

The project will contain two different data environments:

**Environment A: Historical Industrial Dataset**

The UCI Steel Industry dataset will be used for:

- Model training.
- Forecasting.
- Historical analytics.
- Statistical analysis.
- Model evaluation.

**Environment B: Simulated Electrical/PLC Dataset**

This will be used for:

- PLC tag simulation.
- Electrical calculations.
- Real-time-style monitoring.
- SCADA integration.
- Communication protocol experimentation.

The two environments may be integrated through common data schemas and interfaces, but simulated measurements must never be presented as genuine UCI observations.

The forecasting model should only receive data that is compatible with its training feature definitions. If live or simulated inputs use different measurement characteristics, an appropriate validation and adaptation layer is required.

---

# 4. STREAMLIT APPLICATION STRUCTURE

The Streamlit application will be the central user-facing analytics platform.

Proposed pages:

### Page 1: Executive Overview

- Total energy consumption.
- Average electricity demand.
- Maximum demand.
- Average power factor.
- Current monitoring status.
- Latest forecast.
- Important alerts.

### Page 2: Energy Analytics

- Historical consumption.
- Daily and weekly patterns.
- Load category analysis.
- Reactive energy.
- Power factor trends.
- Business KPIs.

### Page 3: Load Forecasting

- 15-minute forecast.
- 60-minute forecast.
- Actual versus predicted consumption.
- Forecasting error.
- Model comparison.

### Page 4: Explainable AI

- SHAP global importance.
- Individual prediction explanation.
- Waterfall plots.
- Feature contribution analysis.

### Page 5: Electrical Monitoring

- Voltage.
- Current.
- Active power.
- Reactive power.
- Power factor.
- Frequency.
- Simulated PLC status.
- Electrical monitoring alerts.

### Page 6: Industrial AI Assistant

- Electrical knowledge questions.
- SQL-based analytics questions.
- Forecast interpretation.
- SHAP-based explanation.
- Technical document retrieval.

### Page 7: System Monitoring (Optional)

- PLC communication status.
- Data acquisition status.
- Model service status.
- Database connection.
- Last data update.
- Application health.

---

# 5. TECHNOLOGY STACK

| Component | Technology |
|---|---|
| Programming | Python |
| Data manipulation | Pandas, NumPy |
| Database | PostgreSQL |
| EDA | Matplotlib, Seaborn |
| Business Intelligence | Power BI |
| ML | Scikit-learn, XGBoost |
| Forecasting | Statistical models and ML |
| Explainable AI | SHAP |
| Anomaly Detection | Isolation Forest / Residual Analysis |
| LLM Integration | Suitable LLM API |
| RAG Framework | LangChain / LlamaIndex |
| Embeddings | Sentence Transformers / Embedding API |
| Vector Database | FAISS / Chroma |
| Frontend | Streamlit |
| PLC | Siemens TIA Portal |
| PLC Simulation | Siemens PLCSIM |
| SCADA | Siemens WinCC |
| Communication | OPC UA / Modbus TCP |
| Version Control | Git and GitHub |

Not all technologies must be implemented simultaneously. Prioritise the core forecasting and analytics pipeline before advanced integrations.

---

# 6. SIX-WEEK DEVELOPMENT ROADMAP

## WEEK 1: Research and Data Understanding

- Understand industrial energy management.
- Study electrical load, active/reactive power and power factor.
- Download the UCI dataset.
- Understand dataset variables.
- Perform data cleaning and validation.
- Conduct exploratory data analysis.
- Identify potential data leakage.

Deliverables:

- Research document.
- Dataset documentation.
- EDA notebook.

## WEEK 2: SQL and Business Analytics

- Design SQL database.
- Load processed data.
- Write analytical SQL queries.
- Develop lag and rolling features.
- Analyse daily and weekly patterns.
- Define business KPIs.
- Create initial Power BI dashboard.

Deliverables:

- Database schema.
- SQL scripts.
- Analytics dashboard.

## WEEK 3: Machine Learning

- Develop persistence baselines.
- Build Linear Regression.
- Train Random Forest.
- Train XGBoost.
- Implement 15-minute forecasting.
- Implement 60-minute forecasting.
- Compare model performance.
- Perform chronological validation.

Deliverables:

- Trained models.
- Evaluation report.
- Reusable prediction pipeline.

## WEEK 4: Explainability and Application Development

- Integrate SHAP.
- Analyse individual predictions.
- Implement residual-based anomaly detection.
- Develop Streamlit pages.
- Connect database and prediction service.
- Integrate Power BI outputs where appropriate.

Deliverables:

- Explainability module.
- Streamlit analytics application.

## WEEK 5: Generative AI and Electrical Integration

- Build electrical documentation knowledge base.
- Implement RAG retrieval.
- Connect chatbot to SQL and prediction APIs.
- Develop electrical calculation module.
- Create PLC simulation tags.
- Investigate OPC UA connectivity.

Deliverables:

- Industrial Energy Assistant.
- Electrical monitoring module.
- Initial PLC integration.

## WEEK 6: SCADA and Final Integration

- Configure SCADA monitoring screens if software access permits.
- Integrate PLC simulation with the data acquisition layer.
- Test application communication.
- Validate all modules.
- Improve UI and error handling.
- Prepare GitHub documentation.
- Prepare project presentation and interview questions.

Deliverables:

- Integrated project prototype.
- Technical documentation.
- GitHub repository.
- Placement presentation.

**Scope rule:** The forecasting model, Power BI dashboard, Streamlit application and SHAP module are core requirements. Full PLC/SCADA and RAG integrations are advanced deliverables and may be staged if six-week time constraints arise.

---

# 7. BUSINESS VALUE AND INDUSTRIAL APPLICATIONS

The platform aims to support the following industrial decisions:

1. Forecast upcoming electricity demand.
2. Identify periods of high energy consumption.
3. Monitor power factor and reactive energy.
4. Detect unusual electrical consumption.
5. Understand factors influencing energy demand.
6. Support energy cost analysis.
7. Improve visibility into electrical operating conditions.
8. Provide technical knowledge assistance to operators and engineers.

Potential industrial applications include:

- Manufacturing facilities.
- Steel plants.
- Industrial energy management.
- Electrical distribution monitoring.
- Renewable energy and power systems.
- Industrial automation.
- Energy efficiency analysis.

The project is an educational prototype. Actual financial savings, energy efficiency improvements and fault-detection performance must be established through appropriate measurements and validation rather than assumed.

---

# 8. TARGET COMPANY AND PLACEMENT RELEVANCE

The project is intended to demonstrate transferable technical capabilities for two placement directions.

### Electrical and Industrial Companies

Examples:

- Siemens.
- ABB.
- Schneider Electric.
- Eaton.
- Cummins.
- Tata Power.
- Industrial automation and energy management companies.

Relevant modules:

- Electrical parameter analysis.
- PLC/SCADA.
- OPC UA.
- Industrial monitoring.
- Energy management.
- Forecasting and anomaly detection.

### Data Analytics and Consulting Companies

Examples:

- Fractal Analytics.
- Tredence.
- Tiger Analytics.
- Aspect Ratio.
- ZS Associates.
- Axtria.
- Banking analytics teams.

Relevant modules:

- SQL.
- Python.
- Data preparation.
- Statistical analysis.
- Time-series forecasting.
- Machine learning.
- SHAP.
- RAG.
- Power BI.
- Business interpretation.

The project should be presented differently depending on the job profile, while maintaining the same underlying implementation.

---

# 9. EXPECTED FINAL DELIVERABLES

At completion, the project should contain:

1. A documented industrial energy problem statement.
2. A complete data preparation and EDA pipeline.
3. SQL database and analytical queries.
4. Power BI energy analytics dashboard.
5. 15-minute and 60-minute forecasting models.
6. Model comparison and evaluation report.
7. SHAP explainability module.
8. Residual-based anomaly detection.
9. Streamlit application.
10. RAG-based electrical knowledge assistant.
11. SQL-connected project analytics chatbot.
12. Electrical parameter calculation module.
13. Simulated PLC tags through TIA Portal/PLCSIM.
14. SCADA monitoring prototype, subject to software availability.
15. Documented communication architecture.
16. GitHub repository and technical documentation.

---

# 10. IMPORTANT DEVELOPMENT PRINCIPLES

The following principles must be maintained throughout the project:

- Avoid data leakage in forecasting.
- Use chronological validation.
- Establish baseline performance before advanced models.
- Do not optimise solely for R².
- Validate all predictions and anomaly alerts.
- Maintain separation between historical and simulated data.
- Do not confuse statistical anomalies with verified electrical faults.
- Use SHAP for model interpretation, not causal claims.
- Ground RAG responses in technical documentation.
- Use SQL or APIs for actual numerical project data.
- Do not allow experimental AI models to directly control industrial equipment.
- Clearly document assumptions, limitations and simulated results.
- Maintain a modular and reusable software architecture.

# 11. FINAL PROJECT IDENTITY

**Project Name:** Industrial Energy Intelligence Platform

**Suggested Full Title:**

"Industrial Energy Intelligence: An Explainable AI-Powered Load Forecasting, Electrical Analytics and PLC-SCADA Monitoring System"

**Core Identity:**

A unified industrial intelligence platform that combines traditional Data Science, business analytics, explainable machine learning, generative AI and electrical engineering automation.

**The main differentiator:**

Instead of simply forecasting electricity consumption, the platform aims to explain the forecast, analyse its business implications, answer electrical engineering questions and demonstrate how predictive intelligence can integrate with an industrial monitoring environment.

**Development Philosophy:**

Build a reliable forecasting and analytics foundation first. Add explainability and RAG next. Finally, integrate the simulated electrical and PLC/SCADA environment.

The final objective is to demonstrate how Data Science and AI can complement traditional electrical engineering and industrial automation.
