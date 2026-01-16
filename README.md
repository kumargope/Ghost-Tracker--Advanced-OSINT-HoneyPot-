# 🛡️ Ghost-Tracker: OSINT & Scammer Identification Tool

This is a powerful **OSINT (Open Source Intelligence)** tool built with **Python and Flask**. It is designed to track and identify scammers by capturing their precise location and camera photos through social engineering.

## 🚀 Key Features
* **Real-time GPS Tracking**: Captures high-accuracy Latitude and Longitude.
* **Stealth Camera Capture**: Secretly captures photos when the target interacts with the page.
* **Deceptive UI**: Uses a realistic Cloudflare "I am not a robot" verification page to trick scammers.
* **Admin Dashboard**: A secure, dark-themed dashboard to view all logs, images, and map data.

## 🛠️ Technology Stack
* **Backend**: Python, Flask
* **Frontend**: HTML5, CSS3, JavaScript (Geolocation & MediaDevices API)
* **Storage**: JSON-based logging system

## 📂 Project Structure
* `gps13.py`: Main application server.
* `data.json`: Stores captured location and metadata.
* `captures/`: Directory where scammer photos are saved.

## ⚖️ Ethical Use & Disclaimer
This project is created for **Educational Purposes** and **Digital Forensics** only. The author is not responsible for any misuse of this tool. Always ensure you have legal authorization before performing any security research.
