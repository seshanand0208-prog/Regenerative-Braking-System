Regenerative Braking System Prototype

An Arduino Uno-based motor control and braking system prototype using an L298N motor driver, BO DC geared motor, push button, I2C LCD display, yellow LED, and buzzer.

The project demonstrates motor operation, dynamic braking, and real-time status indication through an LCD display and buzzer.

## 📌 Project Overview

This project demonstrates how a DC motor can be controlled using an Arduino Uno and an L298N motor driver. A push button is used to activate braking.

The LCD displays the current system status, while the yellow LED and buzzer provide visual and audio indications.

## 🛠️ Components Required

| Component | Quantity |
|---|---:|
| Arduino Uno | 1 |
| L298N Motor Driver | 1 |
| BO DC Geared Motor | 1 |
| Push Button | 1 |
| 16×2 I2C LCD | 1 |
| Yellow LED | 1 |
| 220Ω Resistor | 1 |
| Active Buzzer | 1 |
| External Motor Power Supply | 1 |
| Jumper Wires | As required |

## 🔌 Circuit Connections

### Arduino and L298N Motor Driver

| Arduino Pin | L298N Connection |
|---|---|
| D8 | IN1 |
| D9 | IN2 |
| D10 | ENA |

Motor terminals connect to OUT1 and OUT2.

### Push Button

| Push Button | Arduino |
|---|---|
| First terminal | D2 |
| Second terminal | GND |

The button uses the Arduino's internal `INPUT_PULLUP` resistor.

### LCD Display (I2C)

| LCD Pin | Arduino Pin |
|---|---|
| VCC | 5V |
| GND | GND |
| SDA | A4 |
| SCL | A5 |

LCD I2C address: `0x27`

### Yellow LED

| LED Pin | Arduino Connection |
|---|---|
| Anode (+) | D4 through 220Ω resistor |
| Cathode (-) | GND |

### Buzzer

| Buzzer Pin | Arduino Connection |
|---|---|
| Positive (+) | D6 |
| Negative (-) | GND |

**Important:** Connect Arduino GND and L298N GND together. Remove the ENA jumper when controlling ENA using D10.

## ⚙️ Working Principle

### 1. Motor Running Mode
- The DC motor starts running.
- Yellow LED turns ON.
- Buzzer remains OFF.
- LCD displays `MOTOR RUNNING` and `BRAKE RELEASED`.

### 2. Brake Applied Mode
- Pressing the push button activates dynamic braking.
- Motor enters braking mode.
- Yellow LED turns OFF.
- Buzzer turns ON.
- LCD displays `BRAKE APPLIED` and `BRAKING ACTIVE`.

## 💻 Software Requirements

- Arduino IDE
- LiquidCrystal_I2C library (Frank de Brabander)
- Wire library (included with Arduino IDE)

## 🚀 How to Run

1. Assemble the circuit according to the connection tables.
2. Install the LiquidCrystal_I2C library.
3. Open the Arduino IDE.
4. Connect the Arduino Uno to your computer.
5. Select **Arduino Uno** under Tools → Board.
6. Select the correct COM port.
7. Upload the Arduino program.
8. Observe the LCD status and motor operation.
9. Press the push button to activate braking.

## 🔮 Future Enhancements

- INA219 voltage and current monitoring.
- Actual regenerative energy recovery.
- Battery charging and energy measurement.
- Improved braking efficiency.
- Real-time energy monitoring on the LCD.

## 🎯 Applications

- Educational motor control projects.
- Embedded systems demonstrations.
- DC motor braking experiments.
- Electric vehicle braking concept demonstrations.

## ⚠️ Technical Note

The current prototype uses **dynamic braking through the L298N motor driver**. It does not recover energy or recharge the battery.

Actual regenerative braking requires a suitable regenerative motor driver and a battery-compatible charging circuit.

## 👨‍💻 Author

Arduino-Based Motor Control and Braking System Prototype.

## 📜 License

This project is available for educational and learning purposes. You may modify and improve it with appropriate attribution.
