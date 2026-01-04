# Keystroke-Logger-Demonstration-Project-VOIS
# 🗝️ KEYtoKEYLOGGER – GUI Based Python Keylogger

A **GUI-based Keylogger application** built using **Python and Tkinter**, designed for **cybersecurity learning, ethical monitoring, and system auditing**.  
The application captures keyboard events in real time, displays live statistics, and stores logs securely with timestamps.

> ⚠️ **Disclaimer:**  
> This project is strictly for **educational and ethical purposes only**.  
> Do NOT use this software for illegal surveillance or without user consent.

---

## 📌 Features

- 🎯 Real-time keystroke logging
- ⏱ Live timer with pause / resume
- 🔢 Key press counter
- ▶ Start / ⏸ Pause / ⏹ Stop controls
- 🌗 Dark / Light mode toggle
- 🎨 Gradient animated background
- 🖥 Responsive fullscreen GUI
- 🔐 Base64-encoded log storage
- 📄 Logs saved in **JSON** and **TXT** format
- 🧵 Non-blocking keyboard listener (multithreaded)

---

## 🧰 Technologies Used

- **Python 3.12**
- **Tkinter** – GUI framework
- **pynput** – Keyboard event listener
- **JSON** – Structured log storage
- **Base64** – Data obfuscation
- **Threading** – Background execution

---

## 🗂 Project Structure
KEYtoKEYLOGGER/
│
├── Keylogger.py # Main application
├── logs.json # Structured key logs
├── logs.txt # Encrypted text logs
├── rain.wav # (Optional) background sound
├── README.md # Project documentation

🖥 User Interface Overview

Start Keylogger – Begins logging keystrokes

Pause / Resume – Pauses timer & logging

Stop Keylogger – Stops logging and resets counters

Theme Toggle – Switch between Dark & Light modes

Live Timer – Displays session duration

Key Counter – Shows total keys pressed
