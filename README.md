# 🌱 AgriTech V2
### Intelligent Agricultural Analytics & Machine Learning-Based Yield Prediction

<p align="center">
  <img src="https://img.shields.io/badge/Version-2.0-2E8B57?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Deployment-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white"/>
</p>

<p align="center">
  <b>From Agricultural Data Analysis to Predictive Intelligence.</b>
  <br/>
  A full-stack agricultural intelligence platform integrating data analytics, interactive visualisation, database engineering, and machine learning-based crop yield prediction.
</p>

---

## 📖 Overview

Agriculture generates enormous volumes of data across crops, geographical regions, cultivation practices, and production cycles. However, converting this information into meaningful insights and reliable estimates requires more than simply storing agricultural records.

**AgriTech V2** is a full-stack agricultural analytics and decision-support platform designed to bridge the gap between historical agricultural data and predictive intelligence.

The application enables users to explore agricultural production patterns, compare state-wise and crop-wise performance, interact with a natural-language agricultural query interface, and estimate potential crop yields using a trained machine learning model.

V2 represents a significant engineering evolution of the original AgriTech platform, introducing a new database architecture, an integrated machine learning prediction system, and an updated backend implementation.

The central idea is simple:

**Transform agricultural data into actionable insights and predictive capabilities through software engineering and machine learning.**

## 🎯 Problem Statement

Agricultural datasets contain valuable information about production, cultivated areas, geographical distribution, and seasonal patterns. However, extracting meaningful insights from these datasets can be challenging when information is fragmented or requires manual analysis.

Additionally, historical production analysis alone does not provide a way to estimate potential crop yields under different cultivation and environmental conditions.

AgriTech addresses these challenges through two complementary capabilities:

1. **Descriptive Analytics:** Understanding historical agricultural production, identifying regional patterns, and comparing crop performance.
2. **Predictive Analytics:** Estimating crop yield using machine learning models trained on agricultural and environmental parameters.

## ✨ Core Features

### 1. 📊 Interactive Agricultural Dashboard

A centralised dashboard providing an overview of agricultural production patterns.

- Top-producing state identification.
- Year-wise agricultural production trends.
- Production comparisons and statistical summaries.
- Dynamic charts and visual reports.
- Aggregated agricultural insights.

### 2. 🗺️ State-wise Agricultural Analysis

Explore and compare agricultural performance across Indian states.

- Multi-state production comparison.
- Crop-specific regional analysis.
- Total production and cultivated area analysis.
- Average yield comparisons.
- Interactive geographical performance exploration.

### 3. 🌾 Crop-wise Production Analysis

Analyse historical production patterns across different crops.

- Crop-specific production statistics.
- Year-wise production comparisons.
- State-level production rankings.
- Regional production distribution.
- Historical agricultural trend analysis.

### 4. 🤖 Agro AI – Natural Language Query Interface

An interactive agricultural query interface that simplifies access to agricultural information.

Users can submit supported natural-language queries to:

- Identify top-producing states.
- Explore historical production trends.
- Compare agricultural performance between states.
- Retrieve crop-specific information.
- Generate relevant charts, tables, and analytical summaries.

The interface interprets supported queries, identifies relevant agricultural parameters, and retrieves information through the application's analytical APIs.

### 5. 🧠 Machine Learning-Based Crop Yield Prediction

<kbd>NEW IN V2</kbd>

The major functional addition in AgriTech V2 is an integrated machine learning-based Crop Yield Prediction module.

The dedicated **Yield Analyzer** estimates agricultural yield using environmental, geographical, and cultivation-related parameters.

**Model Inputs**

| Feature | Description |
|---|---|
| Region | Geographical growing region |
| Soil Type | Soil classification |
| Crop | Selected crop |
| Weather Condition | Weather category |
| Rainfall | Rainfall in millimetres |
| Temperature | Temperature in Celsius |
| Fertilizer Used | Fertilizer usage (Yes/No) |
| Irrigation Used | Irrigation usage (Yes/No) |
| Days to Harvest | Crop harvesting duration |

**Supported categorical inputs**

- Regions: North, East, South, West
- Soil types: Clay, Sandy, Loam, Silt, Peaty, Chalky
- Crops: Wheat, Rice, Maize, Barley, Soybean, Cotton
- Weather: Sunny, Rainy, Cloudy

**Prediction Output**

The model generates an estimated crop yield in:

**Tons per hectare (t/ha)**

The prediction workflow is integrated into the application through dedicated REST API endpoints and an interactive frontend interface.

---

## 🚀 AgriTech V1 → V2: Engineering Evolution

AgriTech V2 is not simply an additional feature release. It introduces changes to the application's data architecture and analytical capabilities.

| Component | AgriTech V1 | AgriTech V2 |
|---|---|---|
| Primary Focus | Agricultural analytics | Analytics + predictive intelligence |
| Database | PostgreSQL | MongoDB |
| Data Management | Relational database | Document-oriented database |
| Agricultural Dashboard | Interactive analytics | Enhanced analytics |
| State-wise Analysis | Available | Available |
| Crop-wise Analysis | Available | Available |
| Agro AI | Query-based exploration | Updated database integration |
| Yield Prediction | Not integrated | ML-based yield forecasting |
| Model Integration | Not available | Serialized Scikit-learn model |
| Database Migration | Not applicable | PostgreSQL → MongoDB |
| Backend | Node.js + Express.js | Updated Express.js architecture |
| Deployment | Original application setup | Vercel deployment configuration |

### Key Engineering Improvements

**1. Machine Learning Integration**

Introduced a trained Linear Regression model with One-Hot Encoding to estimate crop yield from agricultural input parameters.

**2. Database Architecture Migration**

Migrated the original PostgreSQL agricultural dataset to MongoDB, introducing document-oriented data structures and embedded metadata.

**3. Prediction API Development**

Implemented dedicated backend endpoints to retrieve supported prediction inputs, validate user submissions, process model features, and return yield estimates.

**4. Model Deployment Optimisation**

Integrated the fitted model parameters into the Node.js prediction backend, enabling inference without requiring a separate Python runtime in the deployed application.

**5. Data Migration Engineering**

Developed a migration utility to parse PostgreSQL dump data, reconstruct relationships, enrich production records, and populate MongoDB collections.

---

## 🏗️ System Architecture

AgriTech V2 follows a modular full-stack architecture built around a Node.js and Express.js backend.

```text
                    USER
                      |
                      v
             FRONTEND APPLICATION
                      |
          +-----------+------------+
          |           |            |
          v           v            v
      Dashboard    Agro AI    Yield Analyzer
          |           |            |
          +-----------+------------+
                      |
                      v
              EXPRESS.JS SERVER
                      |
          +-----------+------------+
          |                        |
          v                        v
    ANALYTICS APIs           PREDICTION API
          |                        |
          v                        v
       MONGODB              ML MODEL LOGIC
          |                        |
          v                        v
   AGRICULTURAL DATA        PREDICTED YIELD
          |                        |
          +-----------+------------+
                      |
                      v
             RESULTS & VISUALISATION
```

### Application Layers

| Layer | Responsibility |
|---|---|
| Frontend | User interaction, dashboard rendering, input collection and result visualisation |
| Backend | REST API handling, request validation, database access and prediction processing |
| Database | Storage and retrieval of agricultural records and user information |
| Analytics | MongoDB aggregation pipelines for production analysis |
| ML Integration | Feature encoding and regression-based yield estimation |
| Deployment | Vercel application and serverless backend configuration |

---

## 🧠 Machine Learning Implementation

The Crop Yield Prediction module uses a trained Scikit-learn pipeline consisting of categorical feature encoding followed by Linear Regression.

### Model Architecture

**1. Categorical Feature Encoding**

OneHotEncoder transforms categorical agricultural variables into numerical representations.

The categorical features include:

- Region
- Soil Type
- Crop
- Weather Condition

**2. Numerical Features**

The model also uses five numerical or binary inputs:

- Rainfall
- Temperature
- Fertilizer usage
- Irrigation usage
- Days to harvest

**3. Regression Model**

A fitted Linear Regression model estimates crop yield using the resulting feature vector.

**4. Model Serialization**

The trained pipeline is stored as a serialized `.pkl` artifact.

```text
model/
└── crop_yield_model.pkl
```

### Prediction Workflow

1. The user selects the agricultural parameters through the Yield Analyzer.
2. The frontend sends the input data to the prediction API.
3. The backend validates the required fields and supported categorical values.
4. Categorical variables are transformed using the model's fitted encoding categories.
5. Numerical and encoded features are evaluated using the fitted regression coefficients.
6. The predicted yield is calculated using the regression intercept and coefficients.
7. The result is returned as a JSON response and displayed in the frontend.

### Model Integration & Deployment

The original Scikit-learn pipeline is preserved as a serialized model artifact.

For deployment, the Node.js backend evaluates the fitted feature categories, regression coefficients, and intercept directly in JavaScript.

This approach reproduces the fitted One-Hot Encoding and Linear Regression calculation without requiring a separate Python runtime in the deployed prediction endpoint.

A Python bridge is also included to load the serialized Scikit-learn pipeline and reproduce the prediction calculation.

---

## 📈 Model Evaluation & Performance

The trained regression model was evaluated using training and testing datasets to assess its predictive performance and check for potential overfitting.

### Evaluation Metrics

| Metric | Training | Testing |
|---|---:|---:|
| R² Score | 0.9129 | **0.9132** |
| Mean Absolute Error (MAE) | 0.3993 | **0.3983** |

### Performance Analysis

**R² Score – 0.9132**

The model explains approximately 91.32% of the variance in the testing dataset.

**Mean Absolute Error – 0.3983**

The average absolute prediction error on the testing dataset is approximately 0.3983 units of the target variable.

**Generalisation Performance**

The training and testing metrics are closely aligned, indicating consistent performance across both datasets.

**Overfitting Assessment**

The testing performance does not show deterioration relative to training performance in the reported evaluation.

These results indicate that the model captures meaningful relationships between the selected agricultural parameters and crop yield in the evaluated dataset.

*Note: MAE is expressed in the same unit as the target variable. If the target is measured in tons per hectare, the testing MAE corresponds to approximately 0.3983 t/ha. Evaluation results are dataset-specific and do not guarantee equivalent performance on unseen real-world agricultural conditions.*

---

## 🗄️ Database Architecture

AgriTech V2 uses MongoDB as its primary database, replacing the PostgreSQL architecture of the original application.

### Database Collections

| Collection | Purpose |
|---|---|
| `production` | Agricultural production records |
| `states` | State-related information |
| `crops` | Crop-related information |
| `districts` | District-related information |
| `seasons` | Agricultural season information |
| `users` | Registered user records |

### Database Design & Optimisation

- Document-oriented storage for agricultural production records.
- Embedded geographical and crop metadata within production documents.
- Normalised state and crop names for consistent analytical queries.
- MongoDB aggregation pipelines for production analysis.
- Compound indexing for crop, year, and state-based analytical queries.
- Unique email indexing for user records.

### PostgreSQL to MongoDB Migration

V2 includes a dedicated migration utility:

```text
scripts/
└── migrate-postgres-dump-to-mongodb.js
```

The migration utility processes the existing PostgreSQL SQL dump without requiring a running PostgreSQL server.

**Migration Workflow**

1. Reads PostgreSQL `COPY` data blocks from `agritech.sql`.
2. Parses agricultural records and lookup tables.
3. Reconstructs relationships between crops, states, districts, seasons, and production records.
4. Enriches production documents with associated geographical and crop metadata.
5. Uses batched bulk writes to import production records.
6. Populates the corresponding MongoDB collections.
7. Transfers existing local user records where available.
8. Creates indexes for efficient analytical queries.

The importer preserves existing user records through upsert operations while rebuilding the agricultural collections.

---

## 🔌 REST API Documentation

The backend exposes REST endpoints for authentication, agricultural analytics, and machine learning-based prediction.

### Agricultural Analytics

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/top-states` | Retrieves the top 10 producing states |
| GET | `/api/year-trend` | Retrieves year-wise production trends |
| GET | `/api/states` | Retrieves available states |
| GET | `/api/crops` | Retrieves available crops |
| GET | `/api/years` | Retrieves available production years |
| GET | `/api/state-comparison` | Compares production across selected states |
| GET | `/api/crop-analysis` | Retrieves crop-specific regional analysis |

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup` | Registers a new user |
| POST | `/api/auth/login` | Authenticates an existing user |

Passwords are processed using Node.js `crypto.scryptSync` with individual salts and password hashes.

### Yield Prediction

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/yield-analyzer/options` | Retrieves supported model input categories |
| POST | `/api/yield-analyzer/predict` | Generates a crop yield prediction |

### Example: Yield Prediction Request

```http
POST /api/yield-analyzer/predict
Content-Type: application/json
```

**Request Body**

```json
{
  "Region": "North",
  "Soil_Type": "Loam",
  "Crop": "Wheat",
  "Rainfall_mm": 120,
  "Temperature_Celsius": 25,
  "Fertilizer_Used": true,
  "Irrigation_Used": true,
  "Weather_Condition": "Sunny",
  "Days_to_Harvest": 120
}
```

**Response Format**

```json
{
  "predicted_yield_tons_per_hectare": 4.25
}
```

*The numerical response above illustrates the response structure; actual predictions are calculated from the submitted inputs.*

### Input Validation

The prediction endpoint checks:

- Presence of all nine required input parameters.
- Validity of supported categorical values.
- Numeric validity of rainfall, temperature, and harvesting duration.

Invalid or incomplete requests return appropriate HTTP 400 responses with an error message.

---

## 🛠️ Technology Stack

### Frontend

<p>
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
<img src="https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white"/>
</p>

### Backend

<p>
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white"/>
<img src="https://img.shields.io/badge/REST%20API-009688?style=for-the-badge"/>
</p>

### Database

<p>
<img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white"/>
<img src="https://img.shields.io/badge/MongoDB%20Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white"/>
</p>

### Machine Learning

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
</p>

- Linear Regression
- One-Hot Encoding
- Model Serialization
- Predictive Analytics

### Cloud & Development Tools

<p>
<img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
<img src="https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white"/>
</p>

---

## 📂 Project Structure

```text
Agritech-V2/
│
├── backend/
│   ├── data/
│   │   └── users.json
│   │
│   ├── server.js
│   └── yield_predictor.py
│
├── model/
│   └── crop_yield_model.pkl
│
├── public/
│   ├── landing.html
│   ├── landing.css
│   ├── index.html
│   ├── script.js
│   ├── style.css
│   ├── state.html
│   ├── state.js
│   ├── crop.html
│   ├── crop.js
│   ├── yield.html
│   ├── yield.js
│   ├── login.html
│   ├── login.js
│   └── profile.html
│
├── scripts/
│   └── migrate-postgres-dump-to-mongodb.js
│
├── agritech.sql
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── vercel.json
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Node.js
- npm
- Git
- MongoDB Atlas account

### 1. Clone the Repository

```bash
git clone https://github.com/himani-malik/Agritech-V2.git
cd Agritech-V2
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory.

```env
MONGODB_URI=your_mongodb_connection_string
MONGODB_DB=agritech
PORT=5000
```

Alternatively, use the provided `.env.example` as a reference.

### 4. Configure MongoDB Atlas

1. Create a MongoDB Atlas account.
2. Create a cluster and database user.
3. Configure network access.
4. Obtain your MongoDB connection URI.
5. Add the connection URI to your `.env` file.

### 5. Import Agricultural Data

Run the migration utility:

```bash
npm run migrate:mongo
```

This processes the included `agritech.sql` dump and imports the agricultural records into MongoDB.

**Important:** The importer clears and rebuilds the agricultural collections (`production`, `states`, `crops`, `districts`, and `seasons`). Existing user records are preserved through the migration's upsert logic. Back up any data you need before running the importer again.

### 6. Start the Application

```bash
npm start
```

Open the application:

```text
http://localhost:5000
```

---

## ☁️ Deployment

AgriTech V2 includes Vercel deployment configuration.

### Deployment Steps

1. Push the repository to GitHub.
2. Import the repository into Vercel.
3. Configure the environment variables.
4. Ensure MongoDB Atlas permits connections from the deployment environment.
5. Deploy the application.

### Required Environment Variables

```env
MONGODB_URI=your_mongodb_connection_string
MONGODB_DB=agritech
```

The included `vercel.json` configures the Node.js backend and static frontend deployment, routing API requests to the Express application.

---

## 🔒 Configuration & Security

- Database credentials are stored in environment variables.
- Passwords are hashed using Node.js scrypt with individual salts.
- User email addresses are normalised before database operations.
- Duplicate email registration is handled through a unique database index.
- Prediction inputs are validated before model evaluation.
- Sensitive configuration files are excluded through `.gitignore`.

Never commit `.env` files, database credentials, or other sensitive configuration values to GitHub.

---

## 🌍 Potential Applications

AgriTech demonstrates how data analytics and predictive modelling can support:

- Crop production analysis.
- Regional agricultural benchmarking.
- Historical production research.
- Crop yield estimation.
- Agricultural performance monitoring.
- Data-driven agricultural planning.
- Academic and institutional research.
- Evidence-based agricultural decision support.

---

## 🔭 Future Scope

Potential directions for further development include:

- Real-time weather API integration.
- Advanced machine learning models for yield forecasting.
- Model performance monitoring and explainability.
- District-level agricultural prediction.
- GIS-enabled agricultural visualisation.
- Satellite and remote sensing data integration.
- Crop recommendation systems.
- Farmer-oriented advisory dashboards.
- Expanded automated testing and API documentation.

---

## 🎓 Engineering Highlights

AgriTech V2 demonstrates practical implementation of:

- Full-stack application development.
- REST API architecture and integration.
- PostgreSQL-to-MongoDB migration.
- NoSQL data modelling and database optimisation.
- MongoDB aggregation pipelines.
- Batch processing and bulk database operations.
- Machine learning model development and integration.
- Feature encoding and regression-based prediction.
- Model evaluation using R² and MAE.
- Backend validation and error handling.
- Cloud deployment configuration.

---

## 👩‍💻 Development & Ownership

### Himani Malik
**B.Tech Computer Science & Engineering | Artificial Intelligence & Machine Learning**

AgriTech V2 is an independently developed engineering expansion of the original AgriTech platform.

Building upon the original collaborative project foundation, the V2 enhancements were implemented , focusing on modernising the application's data architecture and introducing machine learning-based predictive capabilities.

**V2 Engineering Contributions**

- Developed and integrated the machine learning-based crop yield prediction module.
- Implemented categorical feature encoding and regression-based prediction.
- Evaluated model performance using R² Score and Mean Absolute Error.
- Developed backend prediction APIs and frontend integration.
- Migrated the agricultural database from PostgreSQL to MongoDB.
- Designed data transformation and migration workflows.
- Implemented MongoDB aggregation and indexing strategies.
- Updated application architecture and deployment configuration.

**Technical Focus:** Software Engineering · Full-Stack Development · Machine Learning · Database Architecture · REST APIs · Predictive Analytics

---

## 🌱 The Vision

Agriculture needs more than access to information. It needs systems that can interpret data, identify meaningful patterns, and help explore potential outcomes.

AgriTech brings together agricultural analytics and machine learning to bridge the gap between historical production information and predictive intelligence.

By combining full-stack engineering, structured data management, and predictive modelling, the project explores how technology can contribute to more informed and data-driven agricultural decision-making.

<p align="center">
  <b>🌱 AgriTech V2 — Growing Insights, Predicting Possibilities.</b>
  <br/>
  <i>Built with technology. Inspired by agriculture.</i>
</p>
