# 🌍 IoT-Based Air Pollution Monitoring & Forecasting System

An end-to-end solution combining **Internet of Things (IoT)**, **Web Technologies**, and **Machine Learning** to monitor real-time air quality and forecast future pollution trends.

![Project Status](https://img.shields.io/badge/Status-Active-brightgreen)
![Tech](https://img.shields.io/badge/Stack-IoT%20|%20ML%20|%20Web-blue)

## 📖 Overview
Air pollution is a growing global concern. This project aims to provide a comprehensive system that not only monitors current atmospheric conditions using a custom-built IoT node but also utilizes historical data to predict future Air Quality Index (AQI) levels.

The system consists of three core modules:
1.  **IoT Sensing Node:** A hardware device that captures real-time environmental data (PM2.5, PM10, Temperature, Humidity).
2.  **Web Dashboard:** A centralized platform for data visualization, alerts, and historical reporting.
3.  **ML Forecasting Engine:** A predictive model that forecasts AQI for the next 24 hours and 7 days.

---

## 🚀 Key Features

### 1. IoT Data Acquisition
* **Real-time Sensing:** Continuous monitoring of Particulate Matter (PM2.5, PM10).
* **Environmental Context:** Captures Temperature, Pressure, Humidity, and Altitude via BME280.
* **Geolocation:** GPS tagging to map pollution hotspots.
* **Local Alerting:** On-device buzzer for immediate hazardous level warnings.

### 2. Intelligent Web Dashboard
* **Live Dashboard:** Visualizes sensor readings instantly.
* **Historical Analysis:** Graphs for monthly, daily, and hourly data trends.
* **Health Advisories:** Automatic precautions and health warnings based on current AQI zones.
* **Alert System:** Visual warnings when AQI breaches safety thresholds.

### 3. Predictive Forecasting (ML)
* **Time-Series Analysis:** Utilizes historical data windows to understand pollution patterns.
* **Forecasting:**
    * Short-term: Next 24 Hours.
    * Long-term: Next 7 Days.
* **Comparative Modeling:** Evaluates multiple ML algorithms to ensure the highest accuracy.

---

## 🛠️ System Architecture & Workflow

1.  **Sensing:** The **Arduino Mega 2560** collects data from the PM sensor, BME280, and GPS.
2.  **Transmission:** The **ESP8266 (Wi-Fi Module)** processes this data and transmits it via REST API to the web server.
3.  **Storage:** Data is logged into a **MySQL** database.
4.  **Processing:**
    * The **Web Backend (PHP)** fetches data for real-time display.
    * The **Python ML Engine** retrieves historical datasets, retrains models, and pushes forecast data back to the dashboard.

---

## 🧰 Tech Stack

### Hardware (IoT)
| Component | Function |
| :--- | :--- |
| **Microcontroller** | Arduino Mega 2560 (Main Logic) |
| **Connectivity** | ESP8266 Wi-Fi Module |
| **Sensors** | PM Sensor (SDS011/PMS5003), BME280 (Env), NEO-6M (GPS) |
| **Output** | Piezo Buzzer (Alerts) |

### Web Interface
* **Frontend:** HTML5, CSS3, JavaScript, Bootstrap (Responsive Design)
* **Backend:** Core PHP
* **Database:** MySQL (managed via phpMyAdmin)
* **API:** RESTful architecture for device-to-server communication

### Machine Learning & Data Science
* **Language:** Python 3.x
* **Environment:** Anaconda / Jupyter Notebooks
* **Libraries:**
    * *Data Processing:* Pandas, NumPy
    * *Visualization:* Matplotlib, Seaborn
    * *Modeling:* Scikit-Learn, TensorFlow/Keras (for LSTM/Deep Learning)

---

## 📊 Methodology

### 1. Data Collection & Preprocessing
Data is gathered from the IoT device over a period of 6+ months. We perform:
* **Exploratory Data Analysis (EDA):** To identify outliers and trends.
* **Data Wrangling:** Handling missing values and sensor noise.
* **Time-Windowing:** Structuring data for supervised learning (e.g., using previous 24h to predict next 1h).

### 2. Model Training
We implemented and compared several algorithms:
* Linear Regression (Baseline)
* Random Forest Regressor
* LSTM (Long Short-Term Memory) for deep sequence modeling.

---

## 🔮 Future Scope
* **Mobile Application:** Developing a React Native app for on-the-go monitoring.
* **Distributed Network:** Connecting multiple IoT nodes to create a city-wide pollution map.
* **Advanced Gas Sensing:** Adding sensors for CO, NO2, and SO2 for more granular air quality indexes.

---

## 📝 License
This project is open-source and available under the [MIT License](LICENSE).
