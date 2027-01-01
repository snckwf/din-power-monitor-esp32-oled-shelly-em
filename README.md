# DIN-rail energy monitor with ESP32 and Shelly EM, without Home Assistant

[![DIN-rail energy monitor with ESP32 and Shelly EM, without Home Assistant](images/cover.png)](https://www.emgi.it/en/2026/10/13/din-rail-energy-monitor-esp32-shelly-em/)

A small display for the electrical panel that reads a **Shelly EM** directly over the local network, once a second: no cloud, no Home Assistant, no Internet needed. Power, mains voltage and power factor of two branches, a **siren** above the threshold you set, 31 days and 12 months of kWh history, a **web page** with charts and OTA updates.

## 📖 [Read the full article on eMGi.it](https://www.emgi.it/en/2026/10/13/din-rail-energy-monitor-esp32-shelly-em/)

Parts list, costs, 3D printed parts, assembly guide and settings are all there, in one complete download.

## 📦 Download the electronics

**[shelly-power-monitor-electronics.zip](https://github.com/snckwf/din-power-monitor-esp32-oled-shelly-em/raw/main/shelly-power-monitor-electronics.zip)** (0.3 MB): the Arduino sketch, the wiring diagram and the wiring guide (PDF).

**Hardware:** 30-pin ESP32 DevKit, 1.3" SH1106 128×64 I²C OLED, LS3040 passive buzzer, 5 V power supply, Shelly EM (first generation, two clamps).

⚠️ It works with the first-generation Shelly EM (type SHEM). Pro EM and EM Gen3 use a different API.

## License

Code: [MIT](LICENSE) · guides, diagrams and images: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

**Massimiliano Sandrin** · [eMGi.it](https://www.emgi.it/en/)
