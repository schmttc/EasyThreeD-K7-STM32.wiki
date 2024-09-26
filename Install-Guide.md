# 1. Identification of the Printer
* **K7**
<br>![image](https://github.com/EasyThreed-Community-Firmware/Marlin/assets/89831403/e076cb08-6652-435e-a67d-a848b336a113)<br>
* **K9**
<br>![image](https://github.com/EasyThreed-Community-Firmware/Marlin/assets/89831403/10891ed6-8a85-48c6-8eb0-9d8a46a57d93)<br>
* **X1**
<br>![image](https://github.com/EasyThreed-Community-Firmware/Marlin/assets/89831403/fe5031d3-be61-459d-886f-c231a1d07679)

# 2. Identification of the Mainboard
To access the mainboard, unscrew the base of the machine.

* **CF-M12**
<br>![image](https://github.com/EasyThreed-Community-Firmware/Marlin/assets/89831403/8ae072de-68c0-4aaa-80d6-fd3a6edcccfb)<br>
* **ET-4000 V2**
<br>![image](https://github.com/EasyThreed-Community-Firmware/Marlin/assets/89831403/becba718-67d0-4e31-a724-115c17d9207b)<br>
* **ET-4000+**
<br>![image](https://github.com/EasyThreed-Community-Firmware/Marlin/assets/89831403/5df5b745-3102-4b16-bdc6-aa702814d6e9)<br>
* **ET MiQi v1.0**
<br>![image](https://github.com/EasyThreed-Community-Firmware/Marlin/assets/89831403/e246660f-9953-400e-99aa-46e56081de13)<br>


# 3. Support Matrix
EasyThreed releases various models of 3D printer, where the Model defines the physical features and interfaces/button layout, and one of a number of mainboards is used, seemingly at random.
This table shows the combinations **supported** by this firmware, supported by **other** firmware, and currently **unsupported**. Links are to the relevant repository

| Mainboard//Model| K7 | X1 | K9 | 
| ------------- | ------------- | ------------- | ------------- | 
| ET4000+ (STM32F1) |  [Supported](https://github.com/schmttc/EasyThreeD-K7-STM32) | Unsupported | [Supported](https://github.com/schmttc/EasyThreeD-K7-STM32) |
| ET-4000 V2 (ATmega 1284) | [Other - modified hardware](https://github.com/tux-friend/Easythreed-K7-ET-4000-V2) | [Other - modified hardware](https://github.com/sandor-ino/MARLIN-LABISTS-X1-SANDOR-MOD)| Unsupported |
| CF-M12 (Nation N326455 Rel 7) |  Unsupported | Unsupported | Unsupported |

# 4. Download the Firmware
Identify the correct firmware for your printer using the Model Name and Mainboard Name

Binaries can be downloaded from the [master branch](https://github.com/schmttc/EasyThreeD-K7-STM32) config folder

# 5. Install the Firmware
To install the firmware:
- Download the binary file for your printer and mainboard combination
- Rename the file to ```mksLite.bin```
- Copy the file to the micro SD card
- Rename the file ```mksLite.cur``` on the SD card to ```mksLite.original```.  This preserves a copy of the original firmware that we can revert to if anything goes wrong
- Insert the microSD card into the printer
- Power on the printer
- After around 30 seconds the LED will blink, and then turn solid green. The firmware has now been updated
- Restart the printer by powering it off and on again

# 6. Recover the old Firmware
If your printer does not function correctly, then something has gone wrong. Maybe you accidently used the wrong firmware, or the power was disconnected while updating.

To recover your printer:
- Copy the file ```mksLite.original``` on the SD card to ```mksLite.bin```
- Insert the microSD card into the printer
- Power on the printer
- After around 30 seconds the LED will blink, and then turn solid green. The firmware has now been updated
- Restart the printer by powering it off and on again
- Your printer now has its original firmware
