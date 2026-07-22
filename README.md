# Portafolio

# Monitoreo Biomédico con IA e IoT

Proyecto de Sistemas Embebidos – Raspberry Pi, ECG, PPG, IMU y Machine Learning.

## Descripción

Sistema portátil que mide frecuencia cardíaca (BPM), tiempo de tránsito de pulso (PTT) y estima la presión arterial usando Random Forest. Los datos se guardan en una base de datos SQLite y se envían a ThingSpeak/Telegram.

## Archivos

- `TF_Final_SE.py` – Programa principal (sensores, DSP, IA, telemetría).  
- `gestor_db.py` – Gestor de la base de datos SQLite.  
- `simulacion.py` – Script para generar datos de prueba (sin necesidad del circuito o hardware).

## Requisitos

- Raspberry Pi (3 o superior) con sensores ADS1115, MAX30105, MPU6050 y OLED SSD1306.  
- Python 3 y librerías: `adafruit-circuitpython-ads1x15`, `heartpy`, `numpy`, `matplotlib`, `scipy`, `max30105`, `mpu6050`, `requests`, `scikit-learn`, `pillow`.
