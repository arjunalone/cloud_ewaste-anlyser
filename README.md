# ♻️ Cloud-Based E-Waste Classification & Analytics System

![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Vertex AI](https://img.shields.io/badge/Vertex_AI-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)

> AI-powered electronic waste classification system built entirely on Google Cloud Platform — live, serverless, and publicly accessible.

**Group No: 34 | Mentored by: Divya Udayan**

| Member | Roll Number |
|---|---|
| A. Arjun | AM.SC.U4CSE23011 |
| K. Reddy Eswar | AM.SC.U4CSE23126 |
| B. Bharath | AM.SC.U4CSE23112 |
| S. Leela Sankar Reddy | AM.SC.U4CSE23154 |

---

## 🌍 Problem Statement

Over **50 million tonnes** of electronic waste is generated globally every year. Most individuals cannot identify e-waste types or locate proper disposal channels — leading to toxic materials like lead and mercury leaching into soil and water. This project solves that with AI.

---

## 🚀 Live Demo

🌐 **Website:** https://storage.googleapis.com/ewaste-website-2025/index.html  
⚡ **API Endpoint:** https://us-central1-ewaste-classifier.cloudfunctions.net/classify-ewaste

---

## 🏗️ System Architecture

User uploads image (Browser)
↓
Cloud Storage (hosts static website)
↓
Cloud Functions — classify-ewaste (Python API)
↓
Vertex AI AutoML Endpoint (image classification)
↓
BigQuery (logs classification results)
↓
Analytics Dashboard (live SQL-powered insights)

---

## ☁️ Google Cloud Components

| Service | Role |
|---|---|
| **Vertex AI AutoML** | Trained image classification model on 27,600 images across 18 classes — 97.4% accuracy |
| **Cloud Functions** | Serverless Python API — handles image inference, BigQuery logging, analytics queries |
| **Cloud Storage** | Stores uploaded e-waste images and hosts static frontend website |
| **BigQuery** | Real-time data warehouse — logs every classification for analytics |
| **Cloud Run** | Serverless container runtime for Flask application deployment |
| **Cloud Build** | CI/CD pipeline — automates container builds and deployments |
| **Artifact Registry** | Stores versioned Docker container images |

---

## 🤖 AI Model Details

| Property | Value |
|---|---|
| **Platform** | Vertex AI AutoML Vision |
| **Dataset** | E-Waste Vision 18 (Kaggle) |
| **Total Images** | 27,600 |
| **Training Split** | 24,000 train / 1,800 val / remainder test |
| **Classes** | 18 |
| **Accuracy** | 97.4% |

### 18 E-Waste Categories

| Consumer Electronics | Large Appliances | Electronic Components |
|---|---|---|
| Mobile | Refrigerator | PCB |
| Laptop | Washing Machine | Microchip-IC |
| Television | Microwave | Resistor |
| Keyboard | Air-Conditioner | Transistor |
| Mouse | Printer | Passive-Component |
| Battery | | Heat-Sink |
| Light Bulbs | | |

---

## 📁 Project Structure
ewaste-app/
├── main.py              # Flask backend — /classify, /analytics routes
├── requirements.txt     # Python dependencies
├── Dockerfile           # Container configuration
├── .dockerignore        # Docker ignore rules
├── .env                 # Environment variables
└── templates/
└── index.html       # Dark-themed frontend UI
ewaste-function/
└── main.py              # Cloud Function — serverless API handler
ewaste-website/
└── index.html           # Static frontend hosted on Cloud Storage

---

## 🔌 API Reference

### Classify E-Waste Image
POST https://us-central1-ewaste-classifier.cloudfunctions.net/classify-ewaste
Content-Type: application/json
{
"image": "<base64_encoded_image>"
}

**Response:**
```json
{
  "success": true,
  "category": "Battery",
  "waste_type": "Hazardous Waste",
  "confidence": 0.9341,
  "predictions": [
    {"label": "Battery", "confidence": 0.9341},
    {"label": "Mobile", "confidence": 0.0421}
  ]
}
```

### Get Analytics
GET https://us-central1-ewaste-classifier.cloudfunctions.net/classify-ewaste
Response:
[
{"category": "Battery", "count": 5},
{"category": "Mobile", "count": 3}
]

---

## 🗄️ BigQuery Schema

**Table:** `ewaste-classifier.ewaste_analytics.classifications`

| Field | Type | Description |
|---|---|---|
| timestamp | TIMESTAMP | Classification time |
| category | STRING | Detected e-waste category |
| confidence | FLOAT | Model confidence score |
| waste_type | STRING | Broad waste category |

---

## ⚙️ Local Setup

### Prerequisites
- Google Cloud SDK
- Python 3.11+
- Docker

### Steps

```bash
# Clone repository
git clone https://github.com/arjunalone/cloud_ewaste-anlyser.git
cd cloud_ewaste-anlyser

# Install dependencies
pip install -r requirements.txt

# Set credentials
gcloud auth application-default login

# Run locally
python main.py
```

---

## 🚀 Deployment

```bash
# Deploy Cloud Function
gcloud functions deploy classify-ewaste \
  --runtime python311 \
  --trigger-http \
  --allow-unauthenticated \
  --region us-central1

# Deploy website
gsutil -h "Content-Type:text/html" cp index.html gs://ewaste-website-2025/index.html

# Deploy to Cloud Run
gcloud run deploy ewaste-app \
  --image gcr.io/ewaste-classifier/ewaste-app \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated
```

---

## 🎯 Sustainable Development Goals

**SDG 12 — Responsible Consumption and Production**
Promotes proper e-waste identification and disposal awareness at the individual level, reducing hazardous landfill contributions.

**SDG 11 — Sustainable Cities and Communities**
Supports cleaner urban environments through smart, scalable waste classification infrastructure accessible to all citizens.

---

## 📊 Live BigQuery Analytics

```sql
-- View all classifications
SELECT * FROM `ewaste-classifier.ewaste_analytics.classifications`
ORDER BY timestamp DESC LIMIT 10;

-- Category breakdown
SELECT category, COUNT(*) as total
FROM `ewaste-classifier.ewaste_analytics.classifications`
GROUP BY category ORDER BY total DESC;
```

---

## 📄 License
MIT License — feel free to use and build upon this project.

---

<p align="center">Built with ❤️ on Google Cloud Platform | Group 34 | Cloud Computing Elective</p>
