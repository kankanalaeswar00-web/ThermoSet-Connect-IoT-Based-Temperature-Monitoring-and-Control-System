# ThermoSet Connect
IoT-Based Temperature Monitoring and Control System

 📌 Project Overview
ThermoSet Connect is an ARM7-based IoT project designed for real-time temperature monitoring and local and remote set-point control. It uses an LM35 temperature sensor to measure temperature and an LPC2129 microcontroller to process the sensor data. The system supports remote monitoring and control through an ESP-01 Wi-Fi module.

 🎯 Objectives
- Monitor temperature in real time.
- Allow local temperature set-point adjustment.
- Enable remote set-point control through IoT connectivity.
- Generate alerts when temperature exceeds the set-point.
- Store set-point values in EEPROM.

 🔧 Hardware Components
- LPC2129 ARM7 Microcontroller
- LM35 Temperature Sensor
- ESP-01 Wi-Fi Module
- AT24C256 EEPROM
- 16×2 LCD Display
- 4×4 Keypad
- Buzzer and Alert LED

 💻 Software and Technologies
- Embedded C
- ARM7 / LPC2129
- UART, I2C and ADC Communication
- Embedded Systems Programming
- IoT and Wi-Fi Connectivity

 ⚙️ Working Principle
1. The LM35 sensor measures the surrounding temperature.
2. The ADC converts the analog sensor output into digital data.
3. The LPC2129 processes the temperature readings.
4. The LCD displays the current temperature and set-point.
5. Users can adjust the set-point using the keypad or remotely through Wi-Fi.
6. The system activates alerts when the temperature exceeds the configured set-point.
7. EEPROM stores the set-point values for future use.

 ✨ Key Features
- Real-time temperature monitoring.
- Local and remote set-point control.
- Wi-Fi-based IoT connectivity.
- Automatic temperature alerts.
- EEPROM-based set-point storage.
- LCD-based user interface.



 🚀 Applications
- Smart home temperature monitoring.
- Industrial temperature monitoring.
- Remote environmental monitoring.
- Temperature control applications.

 👨‍💻 Project Domain
Embedded Systems | ARM7 | Internet of Things (IoT)

📌 Conclusion
ThermoSet Connect provides an IoT-based solution for monitoring temperature and controlling temperature set-points locally and remotely using embedded hardware and wireless communication.
