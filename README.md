# 🏨 Hotel Autopilot

An AI-powered hotel operations automation system built with Python. It manages a 20-room hotel's daily operations through its REST API, including room assignments, guest requests, housekeeping, maintenance, and unexpected operational disruptions.

## 🚀 Features

- **Smart Room Assignment:** Assigns rooms based on availability, room type, guest preferences, and special requirements.
- **Guest Message Management:** Classifies guest messages and generates appropriate responses.
- **Automated Housekeeping:** Prioritises room cleaning based on upcoming guest arrivals.
- **Maintenance Management:** Schedules repairs and prioritises urgent safety issues.
- **Notice Interpretation:** Processes operational notices and translates them into actions.
- **Live Operator Controls:** Supports manual commands to manage hotel operations.
- **Activity Logging:** Records API requests, responses, and operational events.

## 🛠️ Technology Stack

- Python 3.8+
- Google Gemini AI (optional)
- REST API
- JSON
- Regular Expressions
- Python Standard Library

## ⚙️ Installation and Setup

No external Python packages are required.

Set the required environment variables:

**Linux / macOS**
```bash
export HOTEL_KEY="your_hotel_api_key"
export GEMINI_API_KEY="your_gemini_api_key"
```

**Windows PowerShell**
```powershell
$env:HOTEL_KEY="your_hotel_api_key"
$env:GEMINI_API_KEY="your_gemini_api_key"
```

Run the application:

```bash
python hotel.py
```

Start the hotel simulation from the task page before running the application.

## 🧠 System Design

- Business-critical rules are enforced directly through Python logic.
- Gemini AI interprets unstructured guest comments, messages, and operational notices.
- Keyword-based fallback logic maintains basic functionality when AI is unavailable.
- Event-driven updates are combined with periodic booking refreshes.
- Operators can intervene through live commands.
- Operational activity is recorded in log files.

## 💻 Operator Commands

| Command | Purpose |
|---|---|
| `close` | Close rooms |
| `open` | Reopen rooms |
| `vacate` | Move guests from rooms |
| `repair` | Schedule repairs |
| `cleaners` | Update cleaner availability |
| `clean` | Trigger room cleaning |
| `assign` | Manually assign a room |

## 🎯 Business Problem Solved

Hotel staff spend considerable time coordinating room allocation, handling guest requests, managing housekeeping, and responding to maintenance issues.

Hotel Autopilot automates these repetitive workflows, reduces manual workload, improves operational efficiency, and helps deliver a better guest experience.

## 🔐 Security

API credentials should be stored in environment variables. Never commit API keys, passwords, or sensitive hotel information to GitHub.

## 👨‍💻 Project

Developed as an automated hotel operations management solution using Python and AI.
