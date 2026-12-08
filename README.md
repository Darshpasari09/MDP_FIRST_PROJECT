# AdaptIQ

> **An intelligent, stress-adaptive DSA learning platform that personalizes question difficulty in real time using biometric feedback and AI.**

![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![ESP32](https://img.shields.io/badge/Hardware-ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Groq](https://img.shields.io/badge/AI-Groq%20LLM-F55036?style=flat-square)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

---

## Overview

**AdaptIQ** combines an ESP32-based wearable wristband, a FastAPI backend, and a minimalist web interface to help learners master Data Structures & Algorithms (DSA) at the pace their brain needs. By continuously reading heart rate (BPM) and skin temperature, AdaptIQ detects whether a learner is **calm**, **moderate**, or **stressed** and dynamically adjusts the difficulty of AI-generated DSA questions so learners stay challenged without becoming overwhelmed.

---

## Key Features

- **Real-Time Stress Detection:** Reads live BPM (MAX30102) and body temperature (LM35) from an ESP32 wristband over Wi-Fi.
- **Adaptive Question Difficulty:** Automatically maps physiological stress levels to question difficulty (`calm` → Hard, `moderate` → Medium, `high` → Easy).
- **AI-Generated DSA Questions:** Uses Groq (`llama-3.1-8b-instant`) to generate unique multiple-choice DSA questions across topics like Arrays, Linked Lists, Stacks, Queues, Trees, Graphs, Dynamic Programming, Sorting, and Searching.
- **Duplicate Prevention:** Tracks recent questions in `question_history.json` to avoid repeating questions.
- **Interactive Journey Tree & Dashboard:** Visualizes solved questions, accuracy percentage, and upcoming milestones on an interactive progress tree.
- **Hardware-Optional Fallback:** Works even without the wristband connected by defaulting to moderate difficulty.

---

## Screenshots

### Landing Page
| Hero Section | Features & Steps | Call to Action |
| :---: | :---: | :---: |
| ![Landing Hero](assets/screenshots/landing-hero.png) | ![Landing Features](assets/screenshots/landing-features.png) | ![Landing CTA](assets/screenshots/landing-cta.png) |

### Authentication & Dashboard
| Login / Sign Up | Dashboard Overview | Interactive Journey Tree |
| :---: | :---: | :---: |
| ![Login](assets/screenshots/login.png) | ![Dashboard Overview](assets/screenshots/dashboard-overview.png) | ![Dashboard Journey](assets/screenshots/dashboard-journey.png) |

### How It Works & FAQ
| Workflow (Steps 1–2) | Workflow (Steps 3–4) | Common Questions |
| :---: | :---: | :---: |
| ![How It Works 1](assets/screenshots/how-it-works-1.png) | ![How It Works 2](assets/screenshots/how-it-works-2.png) | ![FAQ](assets/screenshots/faq.png) |

---

## Project Structure

```text
MDP_FIRST_PROJECT-main/
├── assets/
│   └── screenshots/          # UI screenshots used in documentation
├── frontend/                 # Static HTML, CSS, and vanilla JS frontend
│   ├── css/
│   ├── js/
│   │   ├── api.js            # Backend API client (http://127.0.0.1:8000)
│   │   ├── auth.js           # Login & registration logic
│   │   ├── dashboard.js      # Stats & interactive journey tree
│   │   ├── learning.js       # Adaptive quiz session handler
│   │   └── transitions.js    # Page transition animations
│   ├── index.html            # Landing page
│   ├── login.html            # Login & sign-up page
│   ├── dashboard.html        # Learner dashboard & journey tree
│   ├── learning.html         # Practice session page
│   └── info.html             # How AdaptIQ works & FAQ
├── hardware/                 # ESP32 firmware, circuit diagrams & docs
│   ├── esp32_code/
│   │   └── stress_monitor.ino
│   ├── circuit_diagram/
│   ├── images/
│   └── README.md
├── stress_backend/           # FastAPI + SQLAlchemy backend
│   ├── routes/
│   │   ├── auth.py           # /api/v1/auth/*
│   │   ├── progress.py       # /api/v1/progress/*
│   │   ├── questions.py      # /api/v1/next-question
│   │   └── readings.py       # /api/v1/readings/*
│   ├── database.py           # SQLite database setup
│   ├── main.py               # FastAPI app & CORS configuration
│   ├── models.py             # SQLAlchemy ORM models
│   ├── schemas.py            # Pydantic schemas
│   ├── stress_logic.py       # Stress score calculation
│   ├── question_history.json # Recent question history for deduplication
│   └── requirements.txt      # Python dependencies
└── README.md
```

---

## Stress Classification Logic

In [`stress_backend/stress_logic.py`](stress_backend/stress_logic.py), heart rate and temperature are scored independently and summed:

| Metric | Low (`0`) | Medium (`1`) | High (`2`) |
| :--- | :--- | :--- | :--- |
| **Heart Rate (BPM)** | `< 40` | `40 – 79` | `>= 80` |
| **Temperature (°C)** | `< 23` | `23 – 24.9` | `>= 25` |

The combined score (`heart_stress + temp_stress`) determines the stress state:
- `score <= 1` → **`calm`**
- `score <= 3` → **`moderate`**
- `score >= 4` → **`high`**

---

## Getting Started

### Prerequisites

- **Python 3.10+**
- **Groq API Key** (free tier available at [console.groq.com](https://console.groq.com))
- *(Optional)* **ESP32** with **MAX30102** (pulse sensor) and **LM35** (temperature sensor)

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Backend Setup (`stress_backend`)

```bash
cd stress_backend
python -m venv .venv
```

Activate the virtual environment:
- **Windows (PowerShell):** `.\.venv\Scripts\Activate.ps1`
- **macOS / Linux:** `source .venv/bin/activate`

Install dependencies (including `groq` for question generation):

```bash
pip install -r requirements.txt
pip install groq
```

Set your Groq API key as an environment variable:
- **Windows (PowerShell):**
  ```powershell
  $env:GROQ_API_KEY="your_groq_api_key_here"
  ```
- **macOS / Linux:**
  ```bash
  export GROQ_API_KEY="your_groq_api_key_here"
  ```

Start the FastAPI server:

```bash
uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

The API will be available at `http://127.0.0.1:8000`.

### 3. Frontend Setup (`frontend`)

Serve the `frontend` directory using any static HTTP server (for example, Python's built-in server or VS Code Live Server):

```bash
cd frontend
python -m http.server 5500
```

Then open `http://127.0.0.1:5500/index.html` in your browser.

### 4. Hardware Setup (`hardware`)

1. Wire the **MAX30102** and **LM35** sensors to your **ESP32** (see [`hardware/README.md`](hardware/README.md) and `hardware/circuit_diagram/`).
2. Open `hardware/esp32_code/stress_monitor.ino` in the Arduino IDE.
3. Update your Wi-Fi credentials and the backend server IP/port (`POST /api/v1/readings`).
4. Flash the firmware to the ESP32.

---

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Health check (`{"message": "Backend running"}`) |
| `POST` | `/api/v1/auth/register` | Register a new learner account |
| `POST` | `/api/v1/auth/login` | Authenticate an existing user |
| `POST` | `/api/v1/readings` | Submit BPM and temperature reading from ESP32 |
| `GET` | `/api/v1/readings/latest` | Retrieve the latest biometric reading & stress level |
| `GET` | `/api/v1/next-question` | Generate the next adaptive DSA question |
| `GET` | `/api/v1/progress/{user_id}` | Fetch solved count and accuracy for a user |
| `POST` | `/api/v1/progress/update` | Record a question attempt and update progress |

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Backend:** Python, FastAPI, Uvicorn, SQLAlchemy, Pydantic, SQLite
- **AI:** Groq API (`llama-3.1-8b-instant`)
- **Hardware:** ESP32, MAX30102 Pulse Oximeter/Heart-Rate Sensor, LM35 Temperature Sensor
