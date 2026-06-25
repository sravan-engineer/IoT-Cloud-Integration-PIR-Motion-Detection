# IoT-Cloud-Integration-PIR-Motion-Detection
# 📡 IoT Motion Detection System — ESP32 + ThingSpeak Cloud

A cloud-connected PIR motion detection system built with an ESP32 microcontroller. Every motion event is captured, transmitted to **ThingSpeak** via WiFi over HTTP, and displayed on a real-time web dashboard — accessible from any phone or browser, anywhere in the world.

> **Task-4 — IoT Cloud Integration & Real-Time Remote Monitoring**  
> Maincrafts Technology | Embedded Systems Internship

---

## 🧰 Tech Stack

| Component | Details |
|---|---|
| **Microcontroller** | ESP32 (or Wokwi Simulator) |
| **Sensor** | HC-SR501 PIR Motion Sensor |
| **Cloud Platform** | [ThingSpeak](https://thingspeak.com) by MathWorks |
| **Protocol** | HTTP GET |
| **Language** | C++ / Arduino |

---

## 🏗️ System Architecture

```
PIR Sensor → ESP32 → WiFi (HTTP GET) → ThingSpeak API → Web Dashboard
```

The PIR sensor outputs a digital HIGH (motion detected) or LOW (no motion) signal. The ESP32 reads this signal every 100ms and uploads the value to ThingSpeak every **15 seconds** as `field1=1` or `field1=0`.

---

## ⚡ Circuit Wiring

| PIR Sensor Pin | Wire Color | ESP32 Pin |
|---|---|---|
| VCC | Red | VIN (5V) |
| GND | Black | GND |
| OUT | Yellow | GPIO 13 |

The onboard LED (GPIO 2) mirrors the PIR state as a local visual indicator.

> **No hardware?** Use the [Wokwi Simulator](https://wokwi.com) — add an ESP32 project, attach a PIR sensor from the parts library, and use WiFi credentials: SSID = `Wokwi-GUEST`, Password = `""`.

---

## ☁️ ThingSpeak Setup

1. Create a free account at [thingspeak.com](https://thingspeak.com)
2. Go to **Channels → My Channels → New Channel**
3. Name it `Motion Detector`, enable **Field 1**, label it `Motion (1=detected, 0=clear)` → Save
4. Open the **API Keys** tab and copy your **Write API Key**
5. Paste the key into the source code (see below)
6. Go to **Private View** → Add widgets: Numeric Display + Chart (Field 1)

---

## 🚀 Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/sravan-engineer/iot-motion-detection.git
cd iot-motion-detection
```

### 2. Open in Arduino IDE

Open `motion_detection.ino` in the Arduino IDE. Make sure you have the **ESP32 board package** installed.

### 3. Configure credentials

Edit the three placeholders at the top of the file:

```cpp
const char* WIFI_SSID     = "Wokwi-GUEST";
const char* WIFI_PASSWORD = """";
const char* TS_API_KEY    = "5HH5ZSBH5R90HE7S";   // from ThingSpeak
```

### 4. Upload & Monitor

Upload to your ESP32 and open **Serial Monitor at 115200 baud**. You should see:

```
Connecting to WiFi......... Connected! IP: 192.168.1.42
System ready. Monitoring motion...
[MOTION] Motion detected! Total: 1
[HTTP]   Sent field1=1 | Response: 200  (Entry: 1)
[CLEAR]  No motion.
[HTTP]   Sent field1=0 | Response: 200  (Entry: 2)
```

---

## 📊 Dashboard Widgets

| Widget | Purpose |
|---|---|
| Numeric Display | Shows live field1 value (1 or 0) in real time |
| Line Chart | Plots motion events over time — activity patterns |
| Gauge Widget | Visual 0–1 indicator (optional) |
| ThingHTTP Alert | Email notification when motion is detected (optional) |

---

## 📁 Project Structure

```
iot-motion-detection/
├── motion_detection.ino   # Main Arduino sketch
└── README.md
```

---

## 📋 How It Works — Data Flow

| Step | Stage | What Happens |
|---|---|---|
| 1 | **Sense** | PIR sensor detects infrared radiation from a moving body; output goes HIGH |
| 2 | **Process** | ESP32 reads GPIO 13; maps HIGH → `field1=1`, LOW → `field1=0` |
| 3 | **Connect** | ESP32 connects to router via built-in WiFi (WPA2) |
| 4 | **Transmit** | Every 15s, sends `HTTP GET /update?api_key=KEY&field1=VALUE` to ThingSpeak |
| 5 | **Store** | ThingSpeak validates the API key and stores a timestamped entry |
| 6 | **Visualize** | Dashboard graph updates instantly; accessible from any browser worldwide |

---

## 🔗 Resources

- [ESP32 WiFi Setup Tutorial](https://www.youtube.com/watch?v=1pwqS_NUG7Q)
- [ThingSpeak with ESP32 Guide](https://www.youtube.com/watch?v=Zt9NbtH0U_s)
- [ThingSpeak Official Docs](https://www.mathworks.com/help/thingspeak/)
- [Wokwi ESP32 Cloud Example](https://wokwi.com/projects/305459212104740866)
- [Blynk IoT (Alternative Platform)](https://www.youtube.com/watch?v=PsXF6RjV3LQ)

---

## 📝 License

This project was developed as part of the **Maincrafts Technology Embedded Systems Internship**.  
Feel free to use and adapt for personal or educational purposes.
