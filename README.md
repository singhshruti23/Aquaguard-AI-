# Aquaguard-AI-

# AquaGuard AI
### Intelligent Water Leakage Detection, Consumption Prediction & Wastage Prevention System

**"Detect Every Drop. Prevent Every Loss."**

AquaGuard AI is an intelligent water monitoring platform that combines **Internet of Things (IoT), Machine Learning (ML), and Generative AI** to monitor water consumption, identify unusual flow patterns, detect possible leakage, and predict future water usage.

The system uses an ESP32-based sensor network to collect water-flow data, a Python Flask backend to process readings, a MySQL database to store information, and a React dashboard to visualize consumption and alerts.

## 1. Key Features

- **Real-Time Water Monitoring:** Monitor water flow and consumption using IoT sensors.
- **Leakage Detection:** Identify unusual flow patterns and possible water leakage.
- **Anomaly Detection:** Apply Isolation Forest to identify abnormal water usage.
- **Consumption Prediction:** Estimate daily, weekly, and monthly water consumption.
- **AI-Powered Assistant:** Use Generative AI to explain readings, alerts, and consumption patterns.
- **Interactive Dashboard:** Visualize water usage, trends, predictions, and alerts.
- **Smart Alerts:** Notify users about continuous flow and unusual consumption.
- **Water Control (Optional):** Supervised water control with manual override.

## 2. Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Recharts |
| Backend | Python, Flask |
| Database | MySQL |
| IoT Hardware | ESP32 / ESP32-C6 |
| Sensors | Water Flow Sensor, Pressure Sensor, Ultrasonic Sensor |
| Machine Learning | Scikit-learn |
| ML Algorithms | Isolation Forest, Random Forest |
| Generative AI | Gemini API / OpenRouter-compatible API |
| Communication | Wi-Fi, MQTT / HTTP |

## 3. System Architecture

The project follows a layered architecture:

1. **Sensing Layer:** ESP32 collects water-flow, pressure, and tank-level readings.
2. **Communication Layer:** Sends sensor readings through Wi-Fi using MQTT or HTTP.
3. **Backend Layer:** Flask processes and validates incoming sensor data.
4. **Database Layer:** MySQL stores sensor readings, devices, alerts, and settings.
5. **Machine Learning Layer:** Detects anomalies, classifies flow patterns, and predicts consumption.
6. **Generative AI Layer:** Explains detected patterns and answers questions using stored data.
7. **Presentation Layer:** React dashboard displays real-time readings, analytics, and alerts.

## 4. Data Flow Diagram (DFD)

### 4.1 DFD Level 0 – Context Diagram

This diagram represents the overall interaction between the user, AquaGuard AI system, and IoT hardware.

```mermaid
flowchart TD
    U[User]
    H[ESP32 and Water Sensors]
    S((AquaGuard AI System))
    U -->|Monitoring requests| S
    S -->|Usage reports and alerts| U
    H -->|Sensor readings| S
    S -->|Monitoring and control status| H
```

### 4.2 DFD Level 1 – Detailed Data Flow

This diagram illustrates how data moves through different modules of AquaGuard AI.

```mermaid
flowchart TD
    H[ESP32 and Sensors]
    P1((1.0 Data Collection))
    P2((2.0 Data Processing))
    P3((3.0 ML Analysis))
    P4((4.0 GenAI Assistant))
    P5((5.0 Dashboard and Alerts))

    D1[(Readings Database)]
    D2[(Alerts Database)]
    D3[(User Settings Database)]

    U[User]

    H -->|Flow, pressure and tank data| P1
    P1 --> P2
    P2 -->|Validated readings| D1
    D1 --> P3
    P3 -->|Anomaly and prediction results| P5
    P3 -->|Alert evidence| D2
    D1 --> P4
    D2 --> P4
    P4 -->|AI explanations| P5
    D3 --> P5
    U -->|Requests and queries| P5
    P5 -->|Readings, reports and alerts| U
```

## 5. Entity Relationship (ER) Diagram

The database is designed using MySQL to store device information, sensor readings, alerts, and user preferences.

### 5.1 ER Diagram

```mermaid
erDiagram
    DEVICES ||--o{ READINGS : generates
    DEVICES ||--o{ ALERTS : triggers
    USER_SETTINGS ||--o{ DEVICES : configures

    DEVICES {
        int device_id PK
        varchar location
        float calibration_factor
    }

    READINGS {
        int reading_id PK
        int device_id FK
        datetime timestamp
        float flow_rate
        float total_volume
        float pressure
        float tank_level
        varchar valve_state
        varchar test_label
    }

    ALERTS {
        int alert_id PK
        int device_id FK
        datetime timestamp
        varchar category
        text evidence
        varchar status
        text resolution_note
    }

    USER_SETTINGS {
        int user_id PK
        text thresholds
        text preferences
    }
```

### 5.2 Database Tables

| Table | Description |
|---|---|
| Devices | Stores device identification, location, and calibration details. |
| Readings | Stores time-stamped sensor measurements. |
| Alerts | Stores possible leakage alerts and their supporting evidence. |
| User_Settings | Stores user thresholds and preferences. |

## 6. How It Works

1. Sensors collect water-flow measurements.
2. ESP32 transmits readings to the backend.
3. Flask validates and stores the data in MySQL.
4. Machine Learning models analyse water consumption patterns.
5. The system identifies unusual activity and generates possible-leak alerts.
6. Generative AI explains the results in understandable language.
7. Users monitor everything through the React dashboard.

## 7. Machine Learning Modules

| Module | Algorithm / Approach | Purpose |
|---|---|---|
| Baseline Detection | Threshold-based Rules | Identify unusual flow |
| Anomaly Detection | Isolation Forest | Detect abnormal usage |
| Pattern Classification | Random Forest | Classify normal, continuous, and sudden flow |
| Consumption Forecasting | Time-Series Baseline / Regression | Estimate future consumption |

## 8. Generative AI Assistant

The integrated AI assistant helps users understand their water consumption and detected anomalies.

**Example Questions:**

- How much water did this system use today?
- Why was a possible leakage anomaly detected?
- Compare this week's consumption with last week.
- Generate a monthly water consumption report.

The AI assistant uses stored measurements and backend-generated evidence rather than inventing readings.

## 9. Dashboard Modules

- Overview
- Live Water Monitoring
- Leakage and Anomaly History
- Consumption Analytics
- Water Consumption Prediction
- GenAI Assistant
- Reports and Settings

## 10. Hardware Requirements

- ESP32 / ESP32-C6
- Water Flow Sensor
- Pressure Sensor (Optional)
- Ultrasonic Sensor (Optional)
- OLED Display (Optional)
- Buzzer and LEDs
- Low-voltage Pump / Valve (Optional)
- Tubing and Water Container

## 11. Software Requirements

- Python
- Flask
- MySQL
- React.js
- Node.js and npm
- Scikit-learn
- Arduino IDE
- Gemini API / OpenRouter API

## 12. Project Structure

```text
AquaGuard-AI/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.jsx
│   └── package.json
│
├── backend/
│   ├── app.py
│   ├── routes/
│   ├── models/
│   ├── services/
│   ├── database/
│   └── requirements.txt
│
├── ml/
│   ├── anomaly_detection.py
│   ├── classification.py
│   └── prediction.py
│
├── hardware/
│   └── esp32_code.ino
│
├── docs/
│   └── project_report.pdf
│
├── .env.example
├── .gitignore
└── README.md
```

*Note: This is the proposed repository structure. Adjust it to match the actual files in your repository.*

## 13. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/AquaGuard-AI.git
cd AquaGuard-AI
```

### Step 2: Backend Setup

```bash
cd backend
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the Flask application:

```bash
python app.py
```

### Step 3: Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### Step 4: Environment Variables

Create a `.env` file and configure your database and AI API credentials.

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=aquaguard

GEMINI_API_KEY=your_api_key
```

Never upload your actual API keys, passwords, or other credentials to GitHub.

## 14. Applications

- Smart Homes
- Hostels and Residential Buildings
- Schools and Colleges
- Offices
- Restaurants
- Water Management Facilities

## 15. Future Scope

- Mobile application integration.
- Regional-language voice assistance.
- Multiple pipeline monitoring.
- Smart notification system.
- Advanced consumption forecasting.
- Building management system integration.
- Edge-based anomaly detection.

## 16. Safety and Limitations

- Designed initially for a low-voltage tabletop prototype.
- Possible-leak alerts require physical inspection.
- Sensor calibration is necessary for reliable measurements.
- Water control, if implemented, requires supervision and manual override.
- The prototype is not designed to control real household plumbing.

## 17. Project Team

| Name | Role |
|---|---|
| Bhumika Ray | Team Leader |
| Shruti Singh | Team Member |
| Anushka Kumari | Team Member |

**Project Type:** On-the-Job Training (OJT) Team Project

**Domain:** Internet of Things, Machine Learning and Generative AI

---

**AquaGuard AI – Detect Every Drop. Prevent Every Loss.**
