
# Power Layout and Wiring
The basic power flow is outlined in the following diagram:
<img width="768" alt="Power Wiring Diagram" src="https://github.com/user-attachments/assets/5c1d51fc-06d3-4193-a4a4-07de32d8b72e" />

The general overview:
1. Connect the battery to the On/Off switch and then the Vin+ of the INA237 voltage monitor. 
2. Connect the Vin- to the 5v converter and the PoE converter
3. Connect the battery negative terminal to the corresponding connections on the 5v and PoE converters
4. Connect the 5v positive to GPIO pin #2 on the Raspberry Pi, the anode of the Power LED (part of the on/off switch), and the positive lead of the 5v Fan. 
5) Connect the 5v negative to GPIO pin #6 on the Raspberry Pi, the cathode terminal of the Power LED, and the negative terminal of the 5v Fan. 

Note: If you are using the Adafruit Ultimate GPS hat, you can opt to power the Raspberry Pi by tying the 5v power source directly to the 5v and GND rails along the edge of the GPS hat board. 

# GPIO Layout and Wiring