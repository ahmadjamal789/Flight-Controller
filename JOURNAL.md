# Rocket Flight Controller – Project Journal


I decided to build a flight controller for my fifth week project. The main idea was to design a board that could read sensor data, process information using an STM32 microcontroller and control connected electronics.

I started by thinking about the main things the flight controller would need. I knew I would need a microcontroller, motion sensors, a pressure sensor, power management and a way to store data.

I also started looking at different components and checking their datasheets to understand how they work and how they could fit into the design.

## Working on the Schematic

After getting a basic idea of the components, I moved to KiCad to start working on the schematic. Following the guide,I divided the design into different sections so it would be easier to understand and work on. These included the USB-C connection, battery charger, voltage regulators, STM32, sensors, servo connections and microSD card.

It took some time to get everything connected properly, especially because I had to check the datasheets and make sure the components were connected correctly.
<img width="1366" height="728" alt="Screenshot from 2026-11-05 16-14-31" src="https://github.com/user-attachments/assets/5fc94c07-cfce-4d7e-bddf-9a976439acff" />


## Checking the Design

Once I had most of the schematic completed, I started checking for electrical errors using KiCad's Electrical Rules Checker (ERC).

There were some issues that needed fixing, so I went through them one after another. I also checked the component pinouts and made sure the footprints matched the parts I selected.

## PCB Design
<img width="1365" height="727" alt="Screenshot from 2026-11-08 21-51-59" src="https://github.com/user-attachments/assets/eefa73fb-56a4-4576-b1e1-2b5561ffc85e" />


After completing the schematic and assigning footprints, I moved on to the PCB layout.

This was another important part of the project because I had to think about component placement, routing and how everything would fit on the actual board. This is my first complex project so it was quite difficult for me.
<img width="693" height="421" alt="Screenshot from 2026-11-08 22-47-38" src="https://github.com/user-attachments/assets/ec5bfe7f-97fc-40ac-be4f-53ad65ab7a9f" />

## Current Progress

The schematic and PCB design have been completed. I have also checked the electrical connections and assigned the footprints.

The next major step is to get the board manufactured and assemble it so I can begin testing the hardware.
<img width="729" height="453" alt="Screenshot from 2026-11-08 22-48-14" src="https://github.com/user-attachments/assets/fd13d33f-ec5d-4d76-824f-349e431ebc97" />
<img width="1287" height="722" alt="Screenshot from 2026-11-08 22-42-53" src="https://github.com/user-attachments/assets/901dae63-2d75-4daf-8b44-22f4c7436d20" />



## AI Disclosure

I used AI during parts of this project to help me understand some errors, debug issues in KiCad and get assistance with firmware development. I still worked through the design and made decisions about the hardware myself.
