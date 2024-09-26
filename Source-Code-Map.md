# Modified Files
These files impact our printers:
## Marlin
* src\feature\easythreed_ui.cpp - Button behavior main code
* src\feature\easythreed_ui.h - Button behavior C header file
* src\pins\stm32f1\pins_MKS_ROBIN_LITE.h - Added pin definitions for EXP1 port reassigned from LCD to Buttons, ET4000+ mainboard
* src\MarlinCore.cpp - Triggers for UI code
## Configurations
### config/examples/EasyThreeD/ET4000PLUS/K7
* Configured for EasyThreeD K7 with ET4000PLUS mainboard
### config/examples/EasyThreeD/ET4000PLUS/K9
* Configured for EasyThreeD K9 ET4000PLUS mainboard

# Feature Code Reference

| Feature |  Code Reference | 
| ------------- | ------------- |
| Single Button Interface (Print/Pause/Stop Print/Raise Carriage)  | printButton(); |
| Single Button Status LED  | blinkLED(); |
| 3 Position Filament Feed switch | loadButton(); |
| Home Button | Uses Marlin button macros |
| 4 Button Leveling  | Uses Marlin button macros |
| Heated Bed | Standard Marlin Functionality |
| **Mainboard**   |
| ET4000+ (STM32F1) | "MKS Robin Lite" compatible |
| ET-4000 V2 (ATmega 1284)   | |
| CF-M12 (Nation N326455 Rel 7)  | |





