# Tripod (FOC)

A device that works as the brushless FOC motor driver of a tri-legged hopping robot!

![PCB](Assets/PCB.png)

## Overview

Tripod-FOC is a 4 layer printed circuit board which is to be used as the field-oriented control based motor driver of a major robot project I've been working on.
The board handles the robot's main motor control providing the necessary measurement for its brushless motors. The main goal of this project was to explore the hardware side of field-oriented control, especially the design of a dedicated motor driver and the electronics required to control a bldc motor. I wanted to design my own board and understand how all the different sections work together, rather than relying on any existing motor controllers.

## Design

### Routes

![Routing](<Assets/Route 1.png>)
![Routing](<Assets/Route 2.png>)

### Schematics
<img width="748" height="631" alt="image" src="https://github.com/user-attachments/assets/62b1f1ad-277f-4d9c-8b79-d7f4d331c955" />
<img width="580" height="640" alt="image" src="https://github.com/user-attachments/assets/00a492a1-f8f0-4f79-9e27-7236fda0cd11" />
<img width="821" height="640" alt="image" src="https://github.com/user-attachments/assets/f3b95cd4-3689-460f-9f29-f567c0e69c07" />
<img width="821" height="640" alt="image" src="https://github.com/user-attachments/assets/70f0c5d1-5885-4514-8572-5deb3ad608a7" />
<img width="1036" height="422" alt="image" src="https://github.com/user-attachments/assets/039a73ed-b3db-4ff2-b7ed-be156a2af788" />

SEE [SCHEMATICS](KiCAD/FOC.pdf)

## Features
- STM32F405RGT6, Cortex-M4 core with DSP and FPU, 1 Mbyte of Flash memory, 168 MHz CPU.
- Dual XT-30 connectors for multiple 3-4S LiPo batteries.
- LP2985-3.3 low dropout regulator for efficient 3.3V power.
- DRV8353 gate driver and AS5074D magnetic encoder chip for reading motor positions.
- USB-C connectivity

## Build Instructions

1. Order the PCB using the provided [files](KiCAD/production).
2. Solder all SMD components according to the schematic and PCB layout.
3. Inspect all solder joints and check for shorts.
4. Connect the peripherals according to the schematic.
5. Flash the firmware and verify all interfaces.
6. Test the power rails before connecting the motors.

## BOM

| Category           | Item             |    Quantity | Supplier     | Unit Cost (USD) | Total Cost (USD) | Link                                |
| ------------------ | ---------------- | ----------: | ------------ | --------------: | ---------------: | ----------------------------------- |
| PCB manufacturing  | JLCPCB order     |           1 | JLCPCB       |         $427.16 |          $427.16 | [JLCPCB](https://jlcpcb.com/)       |
| Shipping           | FedEx shipping   |           1 | FedEx        |          $36.62 |           $36.62 | Included in the quoted JLCPCB total |
| Passive components | SMD resistors    | As required | Daraz        |           $0.00 |            $8.77 | [DARAZ](https://tinyurl.com/mw74cxa4)|
| Passive components | SMD capacitors   | As required | Daraz        |           $0.00 |            $9.01 | [DARAZ](https://tinyurl.com/2kce6a92)|
| Passive components | Circular magnets |      1 pack | Amazon India |           $2.65 |            $2.79 | [DARAZ](https://tinyurl.com/ytk3dbv5)|
| **TOTAL**          |                  |             |              |                 |      **$484.35** |                                     |

### SEE [BOM](BOM.csv)

## IMPORTANT

1. Use a 3-4s LiPo battery if you decide to use this board in your project. Discard the battery if it smells "funny".

2. Check for any damage on the pcb as it can be the reason for a catastrophic failure.

## License

MIT-License - SEE [LICENSE](LICENSE)

## Author

Shaurya Tamang  
Contact: [Email](shauryatamand.dev@gmail.com)
