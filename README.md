# 🛰️ SkyGuard

**Real-time anomaly detection for environmental sensors, with explainable fault diagnosis.**

Field sensors fail silently: they drift, freeze, drop out or report physically impossible values, and that bad data flows into forecasts and monitoring systems for days before anyone notices. SkyGuard watches a live stream of temperature, pressure and humidity readings and flags faults **the moment they happen**, telling you *what* went wrong, *how sure* it is and *how serious* it is.

> Built for **Smart India Hackathon 2026** (PS ID: SIH26073) by Team **Beam Trackers**.

<!-- Add a demo GIF here: docs/demo.gif -->

---

## ✨ Features

- ⚡ **Real-time detection**: every reading is checked as it arrives
- 🧠 **Hybrid AI detector**: physics rules plus an Isolation Forest model trained on real weather data
- 🔍 **Explainable alerts**: each anomaly is labelled with its fault type, a confidence score and a severity level
- 📊 **Live dashboard**: graphs, alert banner, sensor health status, anomaly markers
- 🔌 **Sensor-ready API**: any device can send data with one HTTP POST (designed for ESP32 + BME280)
- 🧪 **Built-in simulator**: inject spikes, frozen values and dropouts to test without hardware
- 💻 **Two dashboards**: a light version for low-end laptops and an HD Plotly version for stronger PCs

## 🧠 Why hybrid?

A pure machine-learning model (Isolation Forest) looks at each reading on its own, so it **cannot see faults that only appear over time**, like a sensor stuck on the same value. SkyGuard combines both approaches:

| Fault type | Example | Caught by |
|---|---|---|
| Missing / dropout | No reading received | Rule |
| Out of physical range | Humidity = 140% | Rule |
| Sudden spike | 30°C → 55°C in one reading | Rule (rate of change) |
| Frozen sensor | Same value repeated for many readings | Rule |
| Outside learned climate | Unusual for this location | Rule (soft range) |
| Unrealistic combination | Each value looks normal, but together they don't make sense | Isolation Forest |

## 🏗️ Architecture

```
 Sensor / test_sender.py ──HTTP POST /data──▶ server.py (Flask)
                                                   │
                                                   ▼
                                       skyguard_detector.py
                                    (rules + Isolation Forest)
                                                   │
                                                   ▼
                                     SQLite ──▶ dashboard.py (Streamlit)

 Training:  Open-Meteo historical weather ──▶ train_model.py ──▶ skyguard_model.pkl
```

## 🚀 Quick start

**Requirements:** Python 3.10+

```bash
git clone https://github.com/adityamallia7/skyguard.git
cd skyguard
pip install -r requirements.txt
python train_model.py            # trains on real weather data (add --offline to skip downloading)
```

### Option 1: Simulator mode (one terminal)

```bash
python -m streamlit run dashboard.py
```

Pick **Simulator** in the sidebar and watch injected faults get caught live.

### Option 2: Live mode (three terminals)

```bash
python server.py                       # Terminal 1: receives readings
python test_sender.py                  # Terminal 2: sends test readings (stand-in for the ESP32)
python -m streamlit run dashboard.py   # Terminal 3: dashboard → Data source: Live
```

> On a strong PC, use `dashboard_hd.py` instead for Plotly charts and faster refresh.

## 🔌 Sensor API

Any device on the same Wi-Fi can send readings:

```http
POST http://<laptop-ip>:5000/data
Content-Type: application/json

{"temperature": 30.1, "pressure": 1008.2, "humidity": 78.5}
```

Find `<laptop-ip>` with `ipconfig` (Windows) → IPv4 Address.

## 📁 Project structure

| File | Purpose |
|---|---|
| `skyguard_detector.py` | Hybrid detection engine (rules + ML, confidence, severity) |
| `train_model.py` | Trains the Isolation Forest on historical weather data |
| `weather_source.py` | Fetches training data from the Open-Meteo API |
| `server.py` | Flask server that receives live sensor readings |
| `test_sender.py` | Sends realistic readings with periodic faults (hardware stand-in) |
| `simulate_stream.py` | Generates normal + faulty data for Simulator mode |
| `dashboard.py` / `dashboard_hd.py` | Streamlit dashboards (light / HD) |

## 📌 Project status

| Part | Status |
|---|---|
| Hybrid anomaly detection | ✅ Done |
| Real-time receiver + API | ✅ Done, tested end-to-end |
| Dashboard (light + HD) | ✅ Done |
| Fault simulation & demo | ✅ Done |
| Physical sensor (ESP32 + BME280) | ⏳ Not yet tested on real hardware; API ready |

## ⚠️ Known limitations

- The model is trained on **outdoor** weather data. Indoor sensors will trigger extra false alarms until the model is retrained on the sensor's own readings.
- Not yet validated on a physical sensor; all testing so far uses simulated and replayed data.

## 🗺️ Roadmap

- [ ] Connect a real ESP32 + BME280 and record a live demo
- [ ] Retrain on real sensor data to reduce false positives
- [ ] Support multiple sensors at once
- [ ] Push alerts (email / Telegram)

## 👥 Team

Built by **Team Beam Trackers** for Smart India Hackathon 2026.

- **Aditya** ([@adityamallia7](https://github.com/adityamallia7)): AI detection system, server, dashboard
- *Add teammates here*

## 📜 License

[MIT](LICENSE) © 2026 Aditya
