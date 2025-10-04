# Stepper Motor Control with Arduino Uno

This project demonstrates how to control a **28BYJ-48 stepper motor** using an **Arduino Uno** and a **ULN2003 driver board**.  
The program allows you to send commands from the **Serial Monitor** to rotate the motor by a given angle in either direction.

---

## 🔧 Hardware Required
- Arduino Uno (or compatible board)  
- 28BYJ-48 Stepper Motor  
- ULN2003 Motor Driver Module  
- Jumper Wires  
- Computer with Arduino IDE installed  

---

## ⚡ Wiring
| ULN2003 Driver Pin | Arduino Pin |
|---------------------|-------------|
| IN1                 | D8          |
| IN2                 | D9          |
| IN3                 | D10         |
| IN4                 | D11         |
| VCC                 | 5V          |
| GND                 | GND         |

---

## 📜 Features
- Reads angle commands from the Serial Monitor  
- Converts **degrees into steps** automatically  
- Rotates the motor **clockwise (right)** or **counter-clockwise (left)**  
- Prints the conversion (degrees → steps) to Serial for clarity  

---

## ⌨️ Usage
1. Upload the program to your Arduino Uno.  
2. Open the Serial Monitor (baud rate: **9600**).  
3. Enter commands in the format:  


### Examples:
rotate 90 left
rotate 180 right
rotate 360 left

Output:
Requested: 90°
Converted: 1024 steps

---

## 📐 Step Conversion
The 28BYJ-48 stepper motor requires **4096 steps** for one full rotation (360°).  

- 1 degree ≈ 11.38 steps  
- 90° = ~1024 steps  
- 180° = ~2048 steps  
- 360° = 4096 steps  

The program automatically handles this math for you.  

---

## 🚀 Future Improvements
- Add support for short commands like `90L` or `180R`  
- Implement continuous rotation until a stop command  
- Add acceleration/deceleration control  

---

## 👩‍💻 Author
Created by **Jessica**  

---
