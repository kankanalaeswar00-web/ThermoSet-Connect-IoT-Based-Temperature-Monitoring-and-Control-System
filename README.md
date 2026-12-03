# ThermoSet Connect
### An IoT-Based Local and Remote Temperature Monitoring, Set-Point Control, and Alert System

## 1. Project Overview

ThermoSet Connect is an IoT-based temperature monitoring and control system developed using the ARM7 LPC2129 microcontroller.

The system measures room temperature using an LM35 temperature sensor and displays the temperature and set-point on an LCD. Users can monitor temperature remotely and change the set-point through the ThingSpeak cloud platform using an ESP-01 Wi-Fi module.

When the measured temperature exceeds the configured set-point, the system activates a buzzer and alert LED to notify the user.

The system supports both local and remote set-point control and stores set-point values in EEPROM so that the data is retained even when the power is turned OFF.

## 2. Objectives

- Monitor room temperature in real time.
- Display temperature and set-point values on an LCD.
- Provide local and remote set-point control.
- Upload temperature data to the ThingSpeak cloud.
- Receive remote set-point updates through Wi-Fi.
- Generate alerts using a buzzer and LED.
- Store set-point values in EEPROM.

## 3. Hardware Components

| Component | Purpose |
|---|---|
| LPC2129 (ARM7) | Main microcontroller |
| LM35 | Measures temperature |
| ESP-01 (ESP8266) | Wi-Fi connectivity |
| 16×2 LCD | Displays temperature and set-point |
| AT24C256 EEPROM | Stores set-point values |
| ADC | Converts analog temperature signal into digital data |
| RTC | Maintains date and time |
| 4×4 Keypad | User input and local control |
| Buzzer | Audio alert |
| LED | Visual alert |

## 4. Software Requirements

- Embedded C
- ARM7 / LPC2129
- UART Communication
- I2C Communication
- ADC Programming
- ESP8266 AT Commands
- ThingSpeak IoT Cloud
- Embedded C compiler and suitable LPC2129 programming tools

## 5. Block Diagram

```text
              LM35 Sensor
                   |
                   v
                  ADC
                   |
                   v
             LPC2129 ARM7
              /    |     \
             /     |      \
          LCD    Keypad   EEPROM
                   |
                  RTC
                   |
                 UART
                   |
                ESP-01
                   |
                Wi-Fi
                   |
               ThingSpeak
             (IoT Cloud)
                   
       LPC2129 ---> Buzzer
       LPC2129 ---> Alert LED
```

## 6. Working Principle

### Step 1: Temperature Measurement
The LM35 temperature sensor measures the surrounding temperature and produces an analog voltage corresponding to the temperature.

### Step 2: Analog-to-Digital Conversion
The LPC2129 ADC converts the analog voltage from the LM35 into digital data.

### Step 3: Temperature Display
The measured temperature and configured set-point are displayed on the 16×2 LCD.

### Step 4: Set-Point Control
The user can change the set-point locally using the keypad or remotely through the ThingSpeak cloud platform.

### Step 5: EEPROM Storage
The current and previous set-point values are stored in AT24C256 EEPROM to retain the values after power failure.

### Step 6: Wi-Fi Communication
The ESP-01 Wi-Fi module communicates with the LPC2129 through UART using AT commands. It connects to a Wi-Fi network and enables communication with ThingSpeak.

### Step 7: Cloud Monitoring
The measured temperature and set-point information are uploaded to ThingSpeak.

The system periodically checks ThingSpeak for remote set-point updates.

### Step 8: Alert Generation
When the measured temperature exceeds the configured set-point, the LPC2129 activates the buzzer and alert LED.

The buzzer can be silenced using the keypad while the alert indication is managed by the system.

## 7. UART Communication with ESP-01

UART (Universal Asynchronous Receiver Transmitter) is used for communication between the LPC2129 microcontroller and the ESP-01 Wi-Fi module.

- LPC2129 sends AT commands to ESP-01.
- ESP-01 receives commands through UART.
- ESP-01 sends responses back to LPC2129.
- ESP-01 connects to Wi-Fi and communicates with ThingSpeak.

### AT Commands Used

| AT Command | Description |
|---|---|
| `AT+CWQAP` | Disconnects from the Wi-Fi access point |
| `AT` | Checks communication with ESP-01 |
| `AT+CIPMUX=0` | Enables single connection mode |
| `AT+CWMODE=1` | Configures Station Mode |
| `AT+CWJAP="SSID","PASSWORD"` | Connects to a Wi-Fi network |

## 8. ThingSpeak Cloud Integration

ThingSpeak is used as the IoT cloud platform for remote monitoring and set-point control.

The project uses two channel fields:

- **Field 1 – Temperature:** Stores measured temperature data.
- **Field 2 – SetPoint:** Stores the set-point value.

### Cloud Operation

1. The LPC2129 reads the temperature from the LM35 sensor.
2. Temperature data is uploaded to ThingSpeak through ESP-01.
3. The user can update the set-point value in the ThingSpeak channel.
4. The LPC2129 periodically reads the updated set-point.
5. The system applies the received set-point to temperature monitoring.

## 9. Alert System

The system continuously compares the measured temperature with the configured set-point.

**Condition:**

```c
if (temperature > g_setPoint)
{
    // Activate temperature alert
}
```

When the measured temperature exceeds the set-point:
- Buzzer is activated.
- Alert LED is activated.
- Alert information can be uploaded to ThingSpeak.

The keypad can be used to silence the buzzer.

## 10. Important Project Features

- Real-time temperature monitoring.
- Local and remote set-point control.
- IoT-based cloud monitoring.
- Wireless communication using ESP-01.
- UART-based AT command communication.
- EEPROM-based set-point storage.
- RTC-based time display.
- Audio and visual temperature alerts.

## 11. Applications

- Room temperature monitoring.
- Industrial temperature monitoring.
- Laboratory temperature monitoring.
- IoT-based temperature control systems.
- Remote temperature monitoring applications.

## 12. Future Enhancements

- Mobile application integration.
- Automatic fan or cooling system control.
- Temperature history and graphical analysis.
- Multiple sensor support.
- Improved cloud-based alert notifications.

## 13. Conclusion

ThermoSet Connect provides an IoT-based solution for local and remote temperature monitoring and set-point control. By integrating the ARM7 LPC2129 microcontroller, LM35 sensor, ESP-01 Wi-Fi module, EEPROM, RTC, and ThingSpeak cloud platform, the system enables temperature monitoring, remote configuration, data storage, and alert generation.

The project demonstrates practical implementation of Embedded C, ARM7 microcontrollers, UART, I2C, ADC, Wi-Fi communication, and IoT cloud integration.

---

**Project Name:** ThermoSet Connect  
**Platform:** ARM7 LPC2129  
**Programming Language:** Embedded C  
**Communication Protocols:** UART and I2C  
**IoT Platform:** ThingSpeak  
**Controller:** LPC2129
