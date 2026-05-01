# 🚀 YouTube Data Engineering Pipeline

## 📖 Overview

This project demonstrates the design and implementation of a **modern Data Engineering pipeline** using the **YouTube Data API v3** as a public data source.

The objective is to simulate an **industrial ETL workflow (Extract – Transform – Load)** for collecting, transforming, storing, and analyzing YouTube video metadata.

The pipeline automatically:

✅ Extracts data from YouTube API
✅ Stores raw JSON data
✅ Cleans and transforms data
✅ Produces an analytics-ready dataset
✅ Connects the dataset to **Power BI** for visualization

### Pipeline Architecture

```text
YouTube API
    ↓
Python Data Ingestion
    ↓
Raw Storage (JSON)
    ↓
Data Transformation
    ↓
Structured Dataset (CSV / JSON)
    ↓
Power BI Dashboard
```

---

# 🎯 Learning Objectives

By completing this project, you will learn how to:

* Work with **REST APIs**
* Handle **JSON responses**
* Manage **API pagination**
* Handle **rate limits / quotas**
* Secure credentials using **environment variables**
* Build an **ETL pipeline**
* Clean and normalize data
* Produce analytical datasets
* Create BI dashboards

---

# 🛠 Tech Stack

| Technology       | Purpose                       |
| ---------------- | ----------------------------- |
| Python           | Main programming language     |
| requests         | API calls                     |
| pandas           | Data transformation           |
| json             | Raw storage                   |
| python-dotenv    | Environment variables         |
| Jupyter Notebook | Development / experimentation |
| Power BI         | Analytics                     |
| Google Cloud     | API management                |

---

# 📂 Project Structure

```bash
youtube-data-pipeline/
│
├── data/
│   ├── raw/
│   │   └── videos_info.json
│   │
│   ├── processed/
│   │   ├── youtube_clean.csv
│   │   └── youtube_clean.json
│   │
│   └── reports/
│       └── dashboard.pbix
│
├── notebooks/
│   ├── data.ipynb
│   └── test.ipynb
│
├── src/
│   ├── extract.py
│   ├── transform.py
│   ├── load.py
│   └── main.py
│
├── config/
│   └── .env
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

# 🔐 Environment Configuration

Create a `.env` file:

```env
YOUTUBE_API_KEY=your_api_key
CHANNEL_ID=your_channel_id
```

Install dependencies:

```bash
pip install requests pandas python-dotenv
```

---

# ⚙️ ETL Process

## 1️⃣ Extract

The extraction layer connects to **YouTube Data API v3** and retrieves:

* Channel metadata
* Upload playlist ID
* Video IDs
* Video details
* Engagement metrics

Extracted fields:

* Video Title
* Published Date
* Duration
* Views
* Likes
* Comments
* Description
* Tags

---

## 2️⃣ Raw Storage

Raw API responses are stored as:

```bash
/videos_info.json
```

This corresponds to the **Bronze Layer** in modern data architectures.

Example:

```json
{
    "title": "Data Engineering Tutorial",
    "publishedAt": "2025-01-15",
    "viewCount": "120000",
    "likeCount": "5200"
}
```

---

## 3️⃣ Transform

Transformation includes:

* JSON flattening
* Null handling
* Date normalization
* Duration conversion
* Numeric casting
* Duplicate removal
* Column standardization

Final schema:

| Column       | Type     |
| ------------ | -------- |
| video_id     | string   |
| title        | string   |
| published_at | datetime |
| duration_min | float    |
| views        | integer  |
| likes        | integer  |
| comments     | integer  |

This corresponds to **Silver / Gold Layer**.

---

## 4️⃣ Load

Processed datasets are exported as:

```bash
youtube_clean.csv
youtube_clean.json
```

Ready for analytics.

---

# 📊 Power BI Dashboard

The final dataset can be connected to **Power BI** for:

### KPI Dashboard

* Total Videos
* Total Views
* Average Likes
* Engagement Rate

### Trend Dashboard

* Views over time
* Upload frequency
* Growth analysis

### Content Dashboard

* Best performing videos
* Category analysis
* Duration vs engagement
* Likes vs comments correlation

---

# 🔄 Pipeline Features

✔ API Pagination handling
✔ Batch processing
✔ Secure credentials management
✔ JSON storage
✔ Structured transformation
✔ CSV export
✔ BI integration
✔ Scalable architecture

---

# 🚀 Future Improvements

Possible upgrades:

* Store data in **PostgreSQL**
* Use **Apache Airflow** for orchestration
* Cloud storage integration
* Docker containerization
* Automated scheduling
* Logging & monitoring
* Data warehouse integration

---

# 👨‍💻 Author

**Data Engineering Project — YouTube Analytics Pipeline**

A hands-on ETL project focused on:

* API ingestion
* Data transformation
* Analytics engineering
* Business Intelligence

---

**Built with Python + YouTube API + Power BI**
<img width="1105" height="618" alt="WhatsApp Image 2026-05-01 at 4 57 57 PM" src="https://github.com/user-attachments/assets/d53abf18-ce60-4e9b-9283-d3e8d3ce664a" />


<img width="1108" height="618" alt="WhatsApp Image 2026-05-01 at 4 56 37 PM" src="https://github.com/user-attachments/assets/3ffd5bab-3eff-4069-9122-02eddb7f5389" />

