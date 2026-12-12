# EXP — INTERFACING A 16×2 LCD WITH ARDUINO USING AN I2C MODULE  DISPLAY


# AIM

To interface a **16×2 LCD display with Arduino using an I2C module** and display sensor data on the LCD.

# Objectives

- To understand the operation of a 16×2 LCD.
- To interface the LCD with Arduino using an I2C module.
- To reduce the number of GPIO pins required for LCD communication.
- To display the sensor readings on the LCD.

# Hardware / Software Tools Required


- Arduino UNO
- 16×2 LCD Display
- I2C LCD Module (PCF8574-based)
- Breadboard
- Jumper wires
- USB cable

# Software

- Arduino IDE
- Arduino C/C++ programming language
- LiquidCrystal_I2C library


# Components

### 16×2 LCD
### I2C Module
### Circuit Connections
### I2C Communication
### Working Principle



# Arduino Program
```

#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup()
{
  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("embedded system");

  lcd.setCursor(0, 1);
  lcd.print("RAMALEKSHMI");
}

void loop()
{
}

```

# Observation
<img width="463" height="708" alt="image" src="https://github.com/user-attachments/assets/ebf9b28d-6795-43cf-a7a5-8cb92513d181" />

<img width="1265" height="802" alt="image" src="https://github.com/user-attachments/assets/e37ef224-8237-4dbb-8c4e-0d00757eaa27" />


# Result

Thus, the **16×2 LCD was successfully interfaced with Arduino UNO using an I2C module**, The experiment demonstrates the use of **I2C communication ** in embedded and IoT applications.
