# ESP32-Realtime-sensor-monitor
This project monitors a room’s temperature and humidity in real time using an ESP32 and BME280 sensor. The ESP32 reads the sensor data and streams live updates to a custom web page via WebSockets. The OLED display switches between sensor readings and system uptime, while millis() timing keeps the firmware responsive and a red LED turns on when the temperature rises above 28°C.

https://github.com/user-attachments/assets/b972da86-452d-459a-bd0a-25a1e7168258
