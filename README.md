<p align="center">
  <img src="https://github.com/user-attachments/assets/f97730a7-9510-4c8c-9340-e3a9e7b81597" alt="Aerometric logo" width="330">
</p>

> [!Note]
> **PROJECT NOT FINISHED!**
>  Project is still in the works!
>  Files for Enclosure are missing!


DIY air quality monitor built around an ESP32 and a Sensirion SEN54 sensor. The project is designed to display air quality data locally on a small color display and provide a simple, affordable platform for indoor air monitoring.


## 🖼️Project images
<p align="left">
  <img src="https://github.com/user-attachments/assets/283653aa-8a29-48b6-9714-b28e95ace5cd" alt="Aerometric-Blender-Model" width="550">
</p>


## 📊Recommended HA cards 


### Nodalia Cards by [@danielmigueltejedor](https://github.com/danielmigueltejedor)
<a href="https://github.com/danielmigueltejedor/nodalia-cards">
  <img src="https://raw.githubusercontent.com/danielmigueltejedor/nodalia-cards/main/docs/images/nodalia-cards-logo-white.svg" alt="Nodalia Cards" width="350">
</a>

Nodalia Cards is a Card Bundle for Homeassistant which offers a functional but clean look and introduces haptic feedback for Card interactions.
Nodalia Cards is perfect for displaying live Values from the Aerometric Air Quality Monitor with Nodalias built in Air Quality card.

### AIR Quality Card by [@KadenThomp36](https://github.com/KadenThomp36)

<a href="https://github.com/KadenThomp36/air-quality-card">
  <img src="https://raw.githubusercontent.com/KadenThomp36/air-quality-card/main/images/preview.png" alt="Air Quality Card" width="200">
</a>

This Card is Perfect if you want to display your sensors Data in the Standard HomeAssistant style. it gives you Graphs and gives Visual feedback based on WHO guidelines.


## 🛠️Materials

    
ESP-Wroom-32 DevKit

    
Sensirion SEN54 + Cables (needs to be bought extra)


3.5" ILI9488 SPI IPS Display  


Dupont Jumper Wires (Female->Female)


PerfBoard 5x7cm


(Female/Male) Pin header Set

3D Printer filament (PLA/PETG)
I used Bavaria Filaments Seidenmatt PLA black for that black matte finish
(Bavaria Filaments only ships within Germany and to member states of the European Union)

4x M3 Screws and nuts

### Important Note
Only use PLA or PETG, Filaments since other filaments leak more Volatile Organic Compounds, which causes the sensor to display wrong VOC values



Estimated Cost: 120€

## Building your device
Click the link for building instruction
https://github.com/unimatrix6/AeroMetric-AirQualityMonitor/blob/main/Building-instructions.md



## Project Overview

This monitor combines environmental sensing with a lightweight embedded controller to show air quality information in a compact form factor. It is intended as a practical and budget-friendly DIY build for home use, experiments, or further customization. It features a sleek and modern UI.

## 🎨 UI Overview
<img width="540" height="812" alt="Bildschirmfoto vom 2026-09-26 19-52-08" src="https://github.com/user-attachments/assets/980e41b8-ac67-4114-b52e-bbe206ad9f84" />




- Sleek Modern User Interface
- Coded in YAML with LVGL for easy integration with ESPHome
- Easy identification of values
- Visual Feedback of Air Quality Index

### Note
You can always change the UI by making your own one and replacing the canvas_1 code block with your own. just remember to keep the IDs of the labels

## Features

- Measures air quality parameters using the SEN54 sensor
- Displays readings on a color TFT screen
- Runs on an ESP32 for Wi-Fi and embedded processing
- Bluetooth proxy for adding BLE capabilities for HomeAssistant (may get removed later)


## Build Notes

- The ESP32 acts as the main controller.
- The SEN54 provides the environmental sensor data.
- The ILI9488 display is used for local visualization.
- ESP Home is used for Simple Smarthome integration.
- DIY PCB using a Perfboard keeps the Build tidy and durable.

## Sponsors
Special thanks to [PCBWay](https://www.pcbway.com/) for sponsoring the PCB manufacturing for this project. Their support made it possible to prototype and test the hardware quickly.

## License
Copyright (C) 2026 [unimatrix6]. Licensed under the GNU GPL v3.
