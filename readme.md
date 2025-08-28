# Real-Time Data Anomaly Detection

This project demonstrates a real-time data pipeline that generates synthetic energy data, detects anomalies using machine learning, and visualizes results in an interactive dashboard. It integrates **Apache Kafka** for streaming, **Apache Spark** for real-time analytics, and **Dash** for visualization. All services run inside **Docker containers**, managed with **Docker Compose**.

---

## 📌 Table of Contents
1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Requirements](#requirements)
4. [Setup](#setup)
5. [Running the Project](#running-the-project)
6. [Accessing the Dashboard](#accessing-the-dashboard)
7. [System Workflow](#system-workflow)
8. [Monitoring](#monitoring)
9. [Stopping the Services](#stopping-the-services)
10. [Anomaly Detection Approach](#anomaly-detection-approach)

---

## Overview
The system simulates real-time energy production data (gas, wind, solar, hydro plants), streams it via **Kafka**, processes it with **Spark Structured Streaming**, and applies the **Isolation Forest** algorithm to identify anomalies. A **Dash application** displays real-time metrics and detected anomalies.

---

## Architecture
The pipeline consists of:
- **Producer** → Python script publishing synthetic energy data to Kafka topics.  
- **Kafka + Zookeeper** → Message broker for handling real-time streams.  
- **Spark** → Processes the stream and applies anomaly detection.  
- **Dash App** → Web-based UI for live visualization.  
- **Docker Compose** → Orchestrates services into a single environment.  

---

## Requirements
- **Docker** & **Docker Compose**  
- At least **4 GB RAM** allocated to Docker  
- Internet access to pull required images and dependencies  

---

## Setup
Clone the repository:
```bash
git clone https://github.com/YOUR-USERNAME/Real-Time-Data-Anomaly-Detection.git
cd Real-Time-Data-Anomaly-Detection
Project structure:

Copy code
.
├── producer
│   ├── producer-3.py
│   └── Dockerfile
├── app
│   ├── app3_ML.py
│   └── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
Running the Project
Build Docker Images
bash
Copy code
docker-compose build
Start Services
bash
Copy code
docker-compose up
This starts:

Zookeeper

Kafka broker

Spark (master + worker)

Data producer

Dash app

Accessing the Dashboard
Once all containers are running, open:

👉 http://localhost:8050

You’ll see a live dashboard showing streaming energy data with highlighted anomalies.

System Workflow
Producer generates synthetic energy metrics and pushes them into a Kafka topic.

Kafka streams the data in real-time.

Spark processes the stream and applies Isolation Forest for anomaly detection.

Dash App visualizes the live data and flagged anomalies.

Monitoring
Spark web UI (jobs, executors, tasks):
👉 http://localhost:8080

Check logs of individual services:

bash
Copy code
docker-compose logs kafka
docker-compose logs producer
docker-compose logs app
Stopping the Services
Stop everything:

bash
Copy code
docker-compose down
Remove containers, volumes, and networks:

bash
Copy code
docker-compose down --rmi all --volumes --remove-orphans
Anomaly Detection Approach
The system uses Isolation Forest because:

Works in an unsupervised setting (no labeled data required).

Efficient for high-dimensional data.

Handles concept drift with sliding window updates.

Scalable for real-time systems with low overhead.