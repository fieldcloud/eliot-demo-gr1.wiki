# How to program an AirBoard using the EL-PR-1
## Overview
This tutorial explains how to use the EL-PR-1 Programmer/Debugger to deploy firmware to an AirBoard

## Physical Assembly
Plug the pin header on the EL-PR-1 into the Bee shield socket on the AirBoard
![Assembly1](https://doc.flcl.co/img/check-PR-1.png)  
**NOTE** 
- Ensure pins are aligned correctly
- Keep the 3-pole switch in center position for programming
- Plug your PC USB port into the EL-PR-1 not the AirBoard!

[Video](https://www.youtube.com/watch?v=BZBI3QQi_GA)

## Power on the AirBoard
![PowerOn](https://doc.flcl.co/img/airboard-power-on.png)

## Compile and Deploy Firmware
**NOTE:** Ensure your Arduino IDE is [correctly configured](https://github.com/InmarsatSmartCity/PixelCamp2017/wiki/ArduinoIDE)

Click upload (or Ctrl+U) to deploy firmware to the AirBoard.
![upload](https://doc.flcl.co/img/airboard-upload-sketch.png)  

You can [visually check that the TX/RX lights are flashing](https://youtu.be/GQwoFZSluSM) on the EL-PR-1 during the firmware upload.  

Once the firmware has been deployed check the status log on the bottom half of the Arduino IDE screen. 
![uploaded](https://doc.flcl.co/img/airboard-sketch-uploaded.png)
