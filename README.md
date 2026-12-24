# MARVEL Level 3 – EV & RE

## Task 01 - Build Chassis

**Objective**

To design a custom RC car chassis using CAD software with proper weight distribution, stability, sensor mounting provisions and compatibility with 3D printing.

**Outcomes and Learning**

Through this task, I learned about the fundamental principles of mechanical design, weight distribution and component placement in an RC car.

I designed a custom 3D model of an RC car chassis using CAD software. The chassis consists of a flat base, mounting holes, symmetrical cutouts and eight cylindrical supports for mounting electronic components.

While designing the chassis, I considered the placement of components such as motors, batteries, microcontrollers and sensors. I also understood the importance of maintaining proper weight distribution to improve the stability and balance of the vehicle.

This task helped me improve my CAD modelling skills and understand the importance of modular design, component integration and design considerations for 3D printing.

**3D Model of the Chassis**

![RC Car Chassis](https://github.com/bhargavabm/images/blob/main/WhatsApp%20Image%202026-12-24%20at%206.31.36%20PM.jpeg?raw=true)

---

## Task 02 - SPI Communication (Embedded)

**Objective**

To understand the working principle of Serial Peripheral Interface (SPI) and implement full-duplex communication between two Arduino UNO boards.

**Outcomes and Learning**

Through this task, I learned about SPI (Serial Peripheral Interface), a synchronous serial communication protocol used to exchange data between microcontrollers and peripheral devices.

I implemented SPI communication between two Arduino UNO boards, where one Arduino acted as the Master and the other as the Slave. Both Arduino boards were connected to separate laptops to monitor the transmitted and received data simultaneously.

I learned about the four important signals used in SPI communication.

- **MOSI (Master Out Slave In)** – Transfers data from the Master to the Slave.
- **MISO (Master In Slave Out)** – Transfers data from the Slave to the Master.
- **SCK (Serial Clock)** – Synchronises data transmission between the devices.
- **SS (Slave Select)** – Selects and activates the Slave device.

**Circuit Connections**

| Master Arduino | Slave Arduino | Signal |
|---|---|---|
| D10 | D10 | SS |
| D11 | D11 | MOSI |
| D12 | D12 | MISO |
| D13 | D13 | SCK |
| GND | GND | Common Ground |

In this experiment, I programmed the Master Arduino to transmit numerical values every second. The Slave Arduino received these values, multiplied them by two and transmitted the calculated results back to the Master during the next SPI transfer.

The Master Arduino compared the received value with the expected result and displayed SUCCESS or FAILED on the Serial Monitor.

During the implementation, I encountered issues related to COM port accessibility and incorrect data reception. After troubleshooting these issues, I successfully established bidirectional communication between both Arduino boards.

For example, when the Master transmitted 50, the Slave received 50 and returned 100. The Master successfully verified the response.

Through this experiment, I gained practical knowledge of Master-Slave communication, full-duplex data transfer, clock synchronisation, interrupt handling and debugging embedded systems.

**Slave Arduino Output**

![Slave Arduino Serial Monitor](https://github.com/bhargavabm/images/blob/main/WhatsApp%20Image%202026-12-24%20at%202.31.04%20PM.jpeg?raw=true)

**Master Arduino Output**

![Master Arduino Serial Monitor](https://github.com/bhargavabm/images/blob/main/WhatsApp%20Image%202026-12-24%20at%202.30.49%20PM.jpeg?raw=true)

---
