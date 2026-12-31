# 1.7MHz Ultrasonic Mist Maker Circuit

A simple, low-cost DIY driver circuit for a 1.7MHz piezoelectric ultrasonic mist maker (fogger/humidifier) disk, designed to run on a **12V–18V DC** power supply.

## Working Video : 

https://github.com/user-attachments/assets/e19354e8-5330-4df4-92b0-8ce468aa7da2




## Circuit Diagram
![Circuit Diagram](1.7MHz_Ultrasonic_Mist_Maker_Circuit_Diagram.jpeg)

## Components Required
* **Transistor:** 1x 2SC5200 (or TTC5200) NPN Power Transistor
* **Piezo Disk:** 1x 1.7MHz Piezoelectric Ultrasonic Disk
* **Capacitors:** 2x 473J (47nF) Film Capacitors
* **Resistors:**
  * 1x 2.2kΩ (2W)
  * 1x 4.7Ω (2W)
* **Inductor:** 1x 100µH Inductor
* **Cooling:** Heatsink (mounted on the transistor to handle heat during operation)
  
## Build Photos
*Note: This prototype uses a point-to-point (dead-bug) soldering layout and a repurposed LED MCPCB + aluminium heatsink for thermal dissipation.*

| Component | View |
| :--- | :--- |
| **Piezo Disk (Bottom/Wire Side)** | ![Piezo View 1](1.7MHz_Ultrasonic_Mist_Maker_Circuit_view1.jpeg) |
| **Piezo Disk (Top/Ring Side)** | ![Piezo View 2](1.7MHz_Ultrasonic_Mist_Maker_Circuit_view2.jpeg) |
| **Circuit Front View** | ![Circuit View 3](1.7MHz_Ultrasonic_Mist_Maker_Circuit_view3.jpeg) |
| **Circuit Rear / Heatsink View** | ![Circuit View 4](1.7MHz_Ultrasonic_Mist_Maker_Circuit_view4.jpeg) |


## How It Works (Generating the 1.7MHz Signal)
This circuit operates as a **self-oscillating LC oscillator** (similar to a modified Colpitts/Pierce oscillator) that converts DC power into a high-frequency 1.7MHz AC signal to vibrate the piezoelectric disk.

1. **Startup & Biasing (2.2kΩ Resistor):**
   When 12V–18V DC is applied, the **2.2kΩ resistor** supplies a small starting current to the base of the **2SC5200 (TTC5200)** NPN transistor, turning it on slightly.

2. **Sustained Oscillation (Feedback Loop):**
   Once the transistor conducts, current flows through the **100µH inductor** and charges the **47nF capacitors** and the piezoelectric disk. The two **47nF capacitors** create a feedback path (capacitive voltage divider) that feeds a portion of the oscillating signal back to the transistor's base. This causes the transistor to rapidly switch ON and OFF.

3. **Locking to 1.7MHz (Resonance):**
   A piezoelectric disk acts electrically like a very precise quartz crystal with a natural mechanical resonant frequency of **1.7MHz**. The **100µH inductor**, **47nF capacitors**, and the **piezo disk** form a resonant tank circuit. Because the piezo disk offers minimum impedance right at its resonant frequency, the circuit naturally locks onto and sustains oscillation at **1.7MHz**.

4. **Current Limiting & Protection (4.7Ω Resistor):**
   The **4.7Ω (2W)** resistor limits the base/emitter surge current, stabilizes the oscillation, and helps protect the transistor from thermal runaway during continuous operation.

5. **Creating the Mist:**
   The 1.7MHz AC signal makes the ceramic piezo disk expand and contract 1.7 million times per second. When submerged just below the surface of water, these high-frequency vibrations create microscopic pressure waves (cavitation) that break the water into a fine, cool mist without heating it.



## Safety & Usage Tips
* Do not run the piezoelectric disk dry, as it can overheat and crack.
* Ensure the transistor has an adequate heatsink, especially if running closer to 18V.
