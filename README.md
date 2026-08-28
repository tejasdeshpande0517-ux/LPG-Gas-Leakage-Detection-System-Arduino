# LPG Gas Leakage Detection System with Call and SMS Alert Using Arduino

An Arduino-based LPG gas leakage detection and safety system designed to detect gas leakage and automatically perform preventive actions such as activating an alarm, controlling ventilation, closing the gas regulator, and sending GSM-based alerts.

## 🚀 Features

- LPG gas leakage detection using MQ-2 gas sensor
- Automatic buzzer alert
- Automatic exhaust fan activation
- Automatic gas regulator control using servo motor
- GSM-based SMS alert
- Automatic phone call notification
- Real-time gas monitoring
- Low-cost Arduino-based safety system

## 🛠 Components Used

- Arduino Uno
- MQ-2 Gas Sensor
- SIM900A GSM Module
- Servo Motor
- Buzzer
- 5V CPU Fan / Exhaust Fan
- Jumper Wires
- 5V/6V 2A Power Adapter

## ⚙️ Working Principle

The MQ-2 gas sensor continuously monitors the surrounding air for LPG gas.

When the gas concentration exceeds the predefined threshold:

1. The Arduino detects the gas leakage.
2. The buzzer is activated to provide an immediate warning.
3. The exhaust fan is switched ON to help remove leaked gas.
4. The servo motor operates to close the gas regulator.
5. The GSM module sends an SMS alert to the registered mobile number.
6. The GSM module makes a phone call for remote notification.

These automatic actions help reduce the risk of fire and other gas-related accidents.

## 🔌 Pin Connections

| Component | Arduino Pin |
|-----------|-------------|
| MQ-2 Gas Sensor | A0 |
| Buzzer | D8 |
| Servo Motor | D9 |
| Exhaust Fan | D10 |
| GSM Module RX | D2 |
| GSM Module TX | D3 |

## 📁 Project Files

- `LPG_CALL_SMS-project_code (1).ino` - Arduino source code
- `LPG_leakage_circuit_diagram.jpeg` - Circuit diagram
- `MINI PROJECT 4TH SEM PROJECT.pdf` - Complete project report

## 💻 Software Requirements

- Arduino IDE
- Arduino Servo Library
- SoftwareSerial Library

## 🚀 Installation and Setup

1. Install the Arduino IDE.
2. Connect all components according to the circuit diagram.
3. Open the Arduino source code.
4. Update the mobile number for GSM alerts.
5. Connect the Arduino Uno to the computer.
6. Select the correct board and COM port.
7. Upload the code to the Arduino Uno.
8. Test the MQ-2 sensor and safety mechanisms.

## 📸 Circuit Diagram

The complete circuit connection diagram is available in this repository.

## 🎯 Applications

- Home kitchens
- Restaurants
- Hotels
- Small industries
- LPG storage areas

## 🔮 Future Improvements

- IoT-based remote monitoring
- Mobile application integration
- Multiple gas sensors
- Battery backup
- GPS-based emergency alerts
- Smart home integration

## 👨‍💻 Authors

- Sushant Rajendra Mohurle
- Tejas Anandrao Deshpande
- Prasad Gulabrao Agarkar
- Rushikesh Vishnu Gaikwad
- Prajwal Devendra Kuralkar
- Om Prashant Barde
- Om Ravindra Sawalakhe

## 📄 License

This project is licensed under the MIT License.

---

### ⚠️ Disclaimer

This project is developed for educational and academic purposes. Proper safety precautions should be followed when working with LPG gas and electrical equipment.
