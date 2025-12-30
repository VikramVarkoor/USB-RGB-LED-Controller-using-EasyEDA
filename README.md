# USB RGB LED Controller & Power Module

A compact, reliable PCB design for driving high-power RGB LED strips or components using USB 5V power. This project was designed in **EasyEDA Pro** and exported to **Altium Designer** format for industry compatibility.

---

## Preview

<img width="1130" height="797" alt="Screenshot 2025-12-30 at 5 20 24 PM" src="https://github.com/user-attachments/assets/3a6fcbc9-2d80-4b2f-acf9-4dfec5382f53" />

PDF: [SCH_MySchematic_2025-12-30.pdf](https://github.com/user-attachments/files/24381715/SCH_MySchematic_2025-12-30.pdf).
---

## Technical Specifications
This board handles power distribution and logic-level switching for RGB channels.

* **Power Input:** 5V via USB-C/Micro (Power only).
* **Voltage Regulation:** Integrated LDO/Regulator for stable logic voltage.
* **Switching:** Triple MOSFET configuration (2N7002/N-Channel) for independent Red, Green, and Blue channel control.
* **Protection:** Decoupling capacitors (10uF) on input/output rails to reduce voltage ripple.

## Project Structure
* **Hardware**: Contains the Altium Designer (.pcbdoc / .schdoc) source files.
* **Docs**: PDF Schematic and Bill of Materials (BOM).
* **Manufacturing**: (Optional) Gerber files for PCB fabrication.


---
