# 🎟️ Museum Ticket Bot

AI-powered chatbot for **museum ticket booking and visitor support**.
Handles natural conversations, automates bookings, and provides real-time assistance through a simple web interface.

---

# 🚀 Setup

## Requirements

* Python 3.10.x (Rasa requires ≤ 3.10)
* Project cloned or downloaded

---

## Installation

### 1. Create virtual environment

```bash id="x8d2q1"
python3.10 -m venv .venv
```

### 2. Activate

**Windows**

```bash id="v2k9lm"
.venv\Scripts\activate
```

**Mac/Linux**

```bash id="q7z4np"
source .venv/bin/activate
```

### 3. Verify Python

```bash id="n3c5yt"
python --version
```

Expected:

```id="b6w8as"
Python 3.10.x
```

---

## Install dependencies

```bash id="p0r4vk"
pip install -r requirements.txt
```

---

# ▶️ Run

## 1. Start action server

```bash id="k1m7sx"
cd mainBot
rasa run actions
```

## 2. Start Rasa server (new terminal)

```bash id="d5u2hb"
cd mainBot
rasa run -m models --enable-api --cors "*" --debug
```

## 3. Start frontend

```bash id="z9t6qe"
cd ../Chatbot-Widget
```

Open `index.html` in your browser.

---

## Result

Chatbot runs locally with:

* Rasa backend
* Action server
* Web UI
