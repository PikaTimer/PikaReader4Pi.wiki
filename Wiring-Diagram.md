
# Power Layout and Wiring
The basic power flow is outlined in the following diagram:
<img width="1509" height="632" alt="PikaReader Power Wiring Diagram" src="https://github.com/user-attachments/assets/5c0dd006-ced6-4501-8aaf-48382a657a98" />


General overview:
1. Connect the battery to the On/Off switch and then the Vin+ of the INA237 voltage monitor. 
2. Connect the Vin- to the 5v converter and the PoE converter
3. Connect the battery negative terminal to the corresponding connections on the 5v and PoE converters
4. Connect the 5v positive to GPIO pin #2 on the Raspberry Pi, the anode of the Power LED (part of the on/off switch), and the positive lead of the 5v Fan. 
5) Connect the 5v negative to GPIO pin #6 on the Raspberry Pi, the cathode terminal of the Power LED, and the negative terminal of the 5v Fan. 

Note: If you are using the Adafruit Ultimate GPS hat, you can opt to power the Raspberry Pi by tying the 5v power source directly to the 5v and GND rails along the edge of the GPS hat board. 

# GPIO Layout and Wiring

Use the following chart to wire up the various buttons, LCD, sensors, and status LEDs.

The INA237 power meter and LCD will connect to the 5v power, I2C SDA, I2C SCL, and Ground ports. 

The buttons and LED's connect to the indicated ports and ground. 

Unused GPIO ports are not shown. 

| Physical Pin | Logical (BCM) | Signal / Name |     Function / Description     | PikaReader4Pi Use |
|:------------:|:-------------:|:-------------:|:------------------------------:|-------------------|
|            1 | —             | 3.3V Power    | 3.3V DC Power Output           |                   |
|            2 | —             | 5V Power      | 5V DC Power (from USB-C input) |                   |
|            3 | GPIO 2        | GPIO 2        | I2C1 SDA (Data)                | I2C SDA           |
|            4 | —             | 5V Power      | 5V DC Power                    |                   |
|            5 | GPIO 3        | GPIO 3        | I2C1 SCL (Clock)               | I2C SCL           |
|            6 | —             | Ground        | Ground (GND)                   |                   |
|            7 | GPIO 4        | GPIO 4        | General Purpose I/O            | PPS for GPS       |
|            8 | GPIO 14       | GPIO 14       | UART0 TXD (Transmit)           | GPS (uart0 tx)    |
|            9 | —             | Ground        | Ground (GND)                   |                   |
|           10 | GPIO 15       | GPIO 15       | UART0 RXD (Receive)            | GPS (uart0 rx)    |
|           12 | GPIO 18       | GPIO 18       | PWM0 / General Purpose         | PWM FAN           |
|           14 | —             | Ground        | Ground (GND)                   |                   |
|           20 | —             | Ground        | Ground (GND)                   |                   |
|           21 | GPIO 9        | GPIO 9        | SPI0 MISO                      | /dev/ttyAMA4      |
|           24 | GPIO 8        | GPIO 8        | SPI0 CE0_N                     | /dev/ttyAMA4      |
|           25 | —             | Ground        | Ground (GND)                   |                   |
|           27 | —             | ID_SD         | EEPROM Data (Reserved)         |                   |
|           28 | —             | ID_SC         | EEPROM Clock (Reserved)        |                   |
|           30 | —             | Ground        | Ground (GND)                   |                   |
|           32 | GPIO 12       | GPIO 12       | PWM0 / General Purpose         | /dev/ttyAMA5      |
|           33 | GPIO 13       | GPIO 13       | PWM1 / General Purpose         | /dev/ttyAMA5      |
|           34 | —             | Ground        | Ground (GND)                   |                   |
|           35 | GPIO 19       | GPIO 19       | SPI1 MISO / PWM1               | Buzzer PWM        |
|           36 | GPIO 16       | GPIO 16       | General Purpose I/O            | Reading LED       |
|           38 | GPIO 20       | GPIO 20       | General Purpose I/O            | Trigger Button    |
|           39 | —             | Ground        | Ground (GND)                   |                   |
|           40 | GPIO 21       | GPIO 21       | General Purpose I/O            | Start Button      |

Note that GPIO 8, 9, 12, and 13 (ttyAMA4 and ttyAMA5) are reserved for future ttl based reader connectivity. 