## 🚗 Voice & Vision Controlled RC Car

An AI-powered robotic system that controls an RC car using **voice commands** and **real-time hand gesture recognition**, integrated with an ESP32-based hardware control unit.

---

## 🔥 Features

- 🎤 Voice Control (Forward, Back, Left, Right, Stop, Speed control)  
- 👋 Hand Gesture Control using computer vision  
- 🔄 Dynamic Mode Switching (Voice ↔ Vision)  
- ⚡ Real-time communication with ESP32 via sockets  
- 🧠 Multi-modal AI system (Speech + Vision)  
- 🌐 HTTP-based control (Web/Mobile compatibility)  
- 📱 Works with mobile controller apps over WiFi  
- 📏 Ultrasonic-based obstacle detection  
- 🛑 Automatic stop for collision prevention  

---

## ⚙️ System Overview

This system combines **AI-based perception** with **embedded hardware control**.

It is designed with a modular architecture:
- AI layer → decision making (voice/vision)
- Communication layer → socket + HTTP
- Hardware layer → ESP32 motor control

### Command Flow:

Voice / Camera Input  
→ Processing (Vosk / OpenCV)  
→ Command Generation  
→ Socket Communication  
→ ESP32  
→ Motor Driver  
→ RC Car Movement  

---

## 🧠 How It Works

### 🎤 Voice Control
- Uses Vosk speech recognition  
- Converts speech → text  
- Maps text → control commands  

---

### 👁️ Vision Control
- Uses OpenCV for hand detection  
- Extracts largest contour  
- Calculates centroid (cx, cy)  
- Movement based on horizontal position:
  - Left → turn left  
  - Center → move forward  
  - Right → turn right  

- Speed control based on contour area  

---

### 📡 Communication Layer
- Python client sends commands via sockets  
- ESP32 acts as server  
- Commands executed in real-time  

---

## 🧠 Design Highlights

- Real-time multi-modal control system  
- Dynamic switching between AI modes  
- Lightweight communication protocol (low latency)  
- Integration of perception + control + hardware  
- Fault-tolerant behavior using safety overrides  

---

## 🎮 Controls

### Voice Commands

- "forward"  
- "back"  
- "left"  
- "right"  
- "stop"  
- "fast"  
- "slow"  
- "video" → switch to vision mode  

---

### Vision Controls

- Hand Left → Car moves left  
- Hand Center → Car moves forward  
- Hand Right → Car moves right  
- No hand detected → Car stops  

---

## 🌐 IoT Integration

The system supports HTTP-based communication, making it:

- Platform independent  
- Easily extendable  
- Compatible with mobile/web controller apps  

---

## 🤖 Autonomous Safety Layer

Includes an ultrasonic sensor for real-time safety:

- Continuously monitors distance  
- Overrides movement commands when obstacle is too close  
- Prevents collisions  

---

## ⚙️ Tech Stack

- Python  
- OpenCV  
- Vosk (Speech Recognition)  
- NumPy  
- Socket Programming  
- ESP32 (MicroPython)  

---

## 📦 Installation

```bash
pip install opencv-python numpy sounddevice vosk

## Contributors
- [@Uwais-ML](https://github.com/Uwais-ML)
- [@pixelmonk14786](https://github.com/pixelmonk14786)
