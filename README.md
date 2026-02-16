# 🤖 A.D.A – Advanced Desktop Assistant

A.D.A (Advanced Digital Assistant) is a fully local AI-powered desktop voice assistant built using Python, PySide6, and local Large Language Models via Ollama.

This project demonstrates the integration of voice recognition, intent routing, smart device control, task management, web automation, and a modern desktop UI — all running locally without relying on cloud AI services.

---

## 🚀 Project Overview

A.D.A functions as a personal AI assistant for Windows that can:

- 🎤 Listen to voice commands using wake word detection
- 💬 Chat using a local LLM (Qwen via Ollama)
- 🏠 Control smart home devices (TP-Link Kasa)
- 📅 Manage tasks, alarms, and calendar events
- 🌦 Display weather information
- 📰 Provide AI-curated news briefings
- 🌐 Perform browser-based web searches
- 🖥 Monitor system performance (CPU, RAM, GPU)

All AI processing runs locally on the machine.

---

## 🧠 Core Technologies Used

- Python 3.10+
- PySide6 – Desktop GUI framework
- Ollama – Local LLM runtime
- Qwen 3 (1.7B) – Language Model
- RealTimeSTT – Speech-to-Text
- Piper TTS – Text-to-Speech
- PyTorch (CUDA enabled) – GPU acceleration
- SQLite – Local data storage
- AsyncIO & Threading – Background processing

---

## 🏗 System Architecture

### Voice Pipeline

Wake Word → Speech-to-Text → Intent Router → Function Executor → LLM → Text-to-Speech

### Text Pipeline

User Input → Router → Function Execution (if needed) → LLM Response

The assistant intelligently decides whether to:

- Execute a backend function (e.g., set timer, control light)
- Or respond directly using the language model

---

## 🎤 Voice Assistant Features

Wake word: **“jarvis”**

Example commands:

- "Jarvis, turn on the lights"
- "Jarvis, set a timer for 10 minutes"
- "Jarvis, what’s the weather today?"
- "Jarvis, search Python tutorials"
- "Jarvis, add a task to finish project"

Wake word detection runs continuously with GPU acceleration enabled.

---

## 🏠 Smart Home Control

Supports TP-Link Kasa smart devices:

- Turn on/off lights
- Adjust brightness
- Change colors
- Toggle multiple devices

Device discovery works automatically within the same network.

---

## 📅 Productivity Features

- Add and manage tasks
- Create calendar events
- Set alarms
- Create countdown timers
- View daily schedule

All data is stored locally using SQLite databases.

---

## 🌐 Web Search

Voice or chat commands can trigger browser-based searches.

Example:
"Jarvis, search artificial intelligence trends"

The assistant opens the default browser with search results.

---

## 🌦 Weather & News

- Displays current weather conditions
- Provides AI-summarized top news headlines
- Aggregates real-time information using backend managers

---

## 🖥 Performance Optimization

- Supports NVIDIA CUDA acceleration
- Automatically detects GPU availability
- Tested on NVIDIA RTX 2050 (4GB VRAM)
- Uses float16 for faster inference

Models automatically switch to GPU when available.

---

## 📂 Project Structure

---

## 📸 Screenshots

### 🖥 Main Dashboard
![Dashboard](assets/Dashboard.png)

### 🎤 Voice Interaction
![Voice Command](assets/real-time-chat.png)

### 🏠 Smart Device Control
![Smart Control](assets/Real-time-news.png)
