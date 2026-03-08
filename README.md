# ESP32 Conveyor Camera 📷

An ESP32-CAM based live camera streaming server mounted on a conveyor belt system. Streams live video over WiFi via a web server. Built with Arduino & ESP32 Camera library.

![Arduino](https://img.shields.io/badge/Arduino-ESP32--CAM-blue?style=for-the-badge)
![IoT](https://img.shields.io/badge/IoT-WiFi%20Streaming-green?style=for-the-badge)

---

## 📸 Project Photo

![Conveyor Belt](conveyor.jpeg)

---

## ✨ Features

- Live MJPEG video streaming over WiFi
- Web server accessible from any browser on the same network
- Auto-detects PSRAM for higher quality streaming
- Supports multiple ESP32-CAM board models
- Mounted on a conveyor belt for moving object inspection

## 🛠️ Hardware Required

- ESP32-CAM module
- FTDI programmer (for flashing)
- Conveyor belt system
- Power supply

## 🚀 Getting Started

1. Install **Arduino IDE** and add ESP32 board support
2. Install the **ESP32 Camera** library
3. Open `esp32_camera.ino`
4. Replace WiFi credentials:
```cpp
const char *ssid = "YOUR_WIFI_SSID";
const char *password = "YOUR_WIFI_PASSWORD";
```
5. Select your board model in `board_config.h`
6. Flash to ESP32-CAM
7. Open Serial Monitor at 115200 baud to get the IP address
8. Open `http://<IP_ADDRESS>` in your browser to view the stream

## 🛠️ Tech Stack

- Arduino (C++)
- ESP32-CAM
- ESP32 Camera Library
- WiFi HTTP Server

## 📄 License

MIT — free to use and modify.

---

> Made by [@ankitskulkarni-cell](https://github.com/ankitskulkarni-cell)
