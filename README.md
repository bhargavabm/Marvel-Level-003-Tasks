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

## Task 08 - Interfacing STM32 Nucleo with L298N Motor Driver (Embedded)

**Objective**

To interface an STM32 Nucleo board with an L298N motor driver and control the speed and direction of a DC motor using Pulse Width Modulation (PWM) and GPIO pins.

**Outcomes and Learning**

Through this task, I learned about interfacing motor drivers with microcontrollers and controlling the speed and direction of DC motors using PWM signals.

In this project, I used an STM32 Nucleo-F446RE development board, an L298N motor driver, a DC motor and a Variable Regulated Power Supply (VRPS).

I used STM32CubeIDE to configure the GPIO pins, system clock and timer peripherals. I programmed the microcontroller using Embedded C and STM32 HAL libraries and uploaded the program through the built-in ST-LINK programmer.

I configured Timer 2 Channel 3 (TIM2_CH3) to generate a PWM signal with a frequency of 500 Hz to control the motor speed.

### Pin Configuration

| STM32 Pin | L298N Pin | Function |
|-----------|-----------|----------|
| PB10 (D6) | ENA | PWM Speed Control |
| PB4 (D5) | IN1 | Direction Control |
| PB5 (D4) | IN2 | Direction Control |
| GND | GND | Common Ground |

### Timer Configuration

| Parameter | Value |
|-----------|-------|
| System Clock | 180 MHz |
| APB1 Timer Clock | 90 MHz |
| Timer | TIM2 |
| Channel | Channel 3 |
| Prescaler | 89 |
| Counter Period | 1999 |
| PWM Frequency | 500 Hz |

### Working Principle

The L298N motor driver operates on the H-Bridge principle, which allows the direction of rotation of a DC motor to be controlled by changing the polarity of the voltage applied across its terminals.

I controlled the direction of the motor by changing the logic states of the GPIO pins PB4 and PB5. The speed of the motor was controlled by varying the duty cycle of the PWM signal supplied to the ENA pin of the motor driver.

The following PWM values were used to control the motor speed.

| PWM Value | Duty Cycle | Motor Operation |
|-----------|------------|-----------------|
| 0 | 0% | Stop |
| 1000 | 50% | Low Speed |
| 1500 | 75% | Medium Speed |
| 2000 | 100% | Maximum Speed |

I programmed the motor to initially rotate in the forward direction at three different speed levels, followed by a two-second pause. The motor then rotated in the reverse direction with the same speed variations. This sequence repeated continuously.

An external power supply was provided to the motor driver using a VRPS, while the STM32 board was powered through a USB connection.

During the implementation, I encountered difficulties related to code generation, ST-LINK server installation and uploading the program to the microcontroller. By troubleshooting these issues, I successfully compiled and uploaded the program and demonstrated the speed and direction control of the DC motor.

Through this task, I gained practical knowledge of Embedded C programming, STM32CubeIDE, timer configuration, PWM generation, GPIO interfacing, H-Bridge motor drivers and hardware debugging. I also understood the applications of motor control systems in electric vehicles, robotics and industrial automation.

### Hardware Circuit Connections

![STM32 Nucleo with L298N Motor Driver](https://github.com/bhargavabm/images/blob/main/WhatsApp%20Image%202026-12-26%20at%204.03.47%20PM.jpeg?raw=true)

### Working Demonstration

[![DC Motor Speed and Direction Control using STM32 Nucleo](https://img.youtube.com/vi/i9g5u_EkZAw/hqdefault.jpg)](https://youtube.com/shorts/i9g5u_EkZAw?feature=share)

[▶ Click here to watch the working demonstration](https://youtube.com/shorts/i9g5u_EkZAw?feature=share)

---
