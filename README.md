# Smart Saline Monitoring System | EE2044 – Measurements & Instrumentation

This project introduces an **intelligent Smart Saline Monitoring System** designed to improve patient safety during IV therapy by detecting potential risks and providing automated real-time responses. By integrating sensors, LabVIEW, and DAQ hardware, this system ensures reliable monitoring of saline administration in clinical environments.

---

## 📌 Overview

The **Smart Saline Monitoring System** is a modular, real-time solution that monitors **saline volume, air bubbles, and connection integrity** in IV setups. It automatically triggers **alerts and corrective actions** to prevent hazards like reverse flow, air embolism, and accidental disconnections.

The system logs sensor data for analysis and uses a **LabVIEW interface** to provide both **visual and buzzer alerts**, ensuring immediate response to unsafe conditions.

---

## 🔍 Key Features

* Real-time saline volume monitoring using a **Load Cell**  
* **Air bubble detection** via a custom optical sensor  
* **IV line connection verification** using a Hall Effect sensor  
* Servo-operated clamp to **stop reverse blood flow** automatically  
* Visual and buzzer alerts through **LabVIEW interface**  
* Reliable signal conditioning for clinical environments  
* Modular, low-cost, and scalable design for hospitals and low-resource settings  

---

## 🔧 Components Used

### 🔹 Sensors

* **Load Cell** – Measures saline volume and triggers clamp when empty  
* **Optical Bubble Sensor** – Detects air bubbles in IV tubing  
* **Hall Effect Sensor** – Confirms saline bottle connection  

### 🔹 Actuators

* **Servo Motor** – Operates clamp to prevent reverse flow  
* **Buzzer & Visual Indicators** – Provides immediate alerts  

---

## 🧠 Software & Tools

* **LabVIEW** – Main control hub for data acquisition, signal conditioning, and real-time alert execution  
* **NI DAQ** – Interfaces analog sensors with LabVIEW  
* **Arduino IDE** – Controls bubble detection sensor and servo motor  
* **Signal Conditioning Circuits** – Ensures accurate sensor readings in clinical conditions  

---

## ⚙️ How It Works

1. Sensors monitor the IV setup continuously:  
   * **Load Cell** measures saline level  
   * **Optical sensor** detects air bubbles  
   * **Hall Effect sensor** checks bottle connection  
2. Data is processed in **LabVIEW**, which:  
   * Evaluates safety thresholds  
   * Activates **buzzer and visual alerts** if unsafe conditions are detected  
   * Triggers servo clamp automatically to prevent reverse blood flow  
3. Provides a **real-time interface** for nurses and medical staff to monitor the IV setup  
4. Supports **modular expansion** for multiple patient monitoring  

---

## 🧪 Safety Events Detected

* Empty IV bottle / reverse flow  
* Air bubbles in IV line  
* Accidental disconnection of tubing  

---

## 👷 Developed By

**Sajeevan Sivakumar**  
**Sasini Sachika**  
**Nuwandi Samarawickrama**
