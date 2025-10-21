# JOURNAL.md

## Project: Pico-Powered 6-Key Custom Macropad

### Overview & Goals
My goal is to build a 6-key hot-swappable mechanical macropad from scratch. This project will involve 3D modeling a custom enclosure, wiring all components to a Raspberry Pi Pico, and programming it with CircuitPython to act as a custom USB keyboard. This will be a great introduction to hardware prototyping, 3D printing, and microcontroller programming.

**Target Tier:** Tier 4 (up to $50)
**Grant Request:** I need funding to purchase the electronic components.

---

### Bill of Materials (BOM)
I have researched all the necessary parts and chosen cost-effective options to stay well within the Tier 4 budget. The 3D printed parts will be made using filament I already have access to.

| Part | Vendor | Quantity | Estimated Cost | Status |
| :--- | :--- | :--- | :--- | :--- |
| Raspberry Pi Pico | SparkFun | 1 | $4.00 | Need to Order |
| Kailh Hot-Swap Sockets | Amazon | 1x (10-pack) | $5.99 | Need to Order |
| Gateron Red Switches | Amazon | 1x (10-pack) | $6.50 | Need to Order |
| Blank Keycaps (DSA) | Amazon | 1x (10-pack) | $4.50 | Need to Order |
| M2 Screws & Nuts | Local Hardware | 4 | $1.00 | Need to Order |
| USB-C Cable | (Already Own) | 1 | $0.00 | Have |
| **Total Estimated Cost:** | | | **$21.99** | |

---

### Design Phase (Pre-Grant)
*This log documents the design and planning work I've completed so far to prepare for this project.*

**Date: 2025-10-15**
* **Idea:** Decided on the 6-key macropad project. It's a perfect starter project that's useful.
* **Research:** Researched different microcontrollers (Pico vs. Arduino Pro Micro). Decided on the Raspberry Pi Pico because of its native USB support and the ease of programming with CircuitPython.
* **Component Selection:** Compared different switches (Gateron, Cherry) and decided on Gateron Reds for a smooth, linear feel. Chose Kailh hot-swap sockets so I can easily change switches later without soldering.

**Date: 2025-10-21**
* **CAD:** Designed a 2-part "sandwich" style case in Tinkercad. The design is simple, minimalist, and easy to print.
    * The **top plate** has cutouts for the 6 switches.
    * The **bottom case** holds the Pico and has a cutout for the USB port.
    * The two halves will be held together with M2 screws.
* **Electronics Plan:** Created a wiring diagram. Since there are only 6 keys, I don't need a complex matrix. Each switch will be wired directly from a GPIO pin on the Pico to a Ground (GND) pin. This will make the programming very straightforward.
* **Programming Plan:** Researched CircuitPython libraries. I will use the `adafruit_hid` library to make the Pico appear as a keyboard to any computer. My `code.py` file will scan the GPIO pins, and when a pin is pulled to ground (key is pressed), it will send the corresponding keystroke.
* **Grant Application:** Finalized the Bill of Materials and this journal. I am ready to apply for funding to purchase the parts.

---

### Build Log (To be filled after grant approval)
*This section is for logging all hands-on build hours once I receive the grant and the parts arrive. I will track 3D printing, soldering, assembly, and programming time here.*

---

### Challenges & Solutions (Anticipated)
*This is where I'll log problems and how I fix them.*

* **Anticipated Challenge 1:** The 3D printed switch cutouts might be too tight or too loose for the switches.
* **Planned Solution:** I will print a small test piece with just one switch cutout first to check the tolerances. I will adjust the CAD model as needed before printing the full top plate.

* **Anticipated Challenge 2:** Debugging the CircuitPython code if the keys don't register correctly.
* **Planned Solution:** I will use a multimeter to check the connections from the switch to the GPIO pins. I will also add `print()` statements in my code to the REPL to see which keys are being detected.

---
