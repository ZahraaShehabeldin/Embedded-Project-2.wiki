# Embedded Systems - Project2: Car Parking System

This project is done for the Embedded Systems Course at the American University in Cairo in Spring 2021.<br/>
Instructor: Dr. Mohamed Shalan <br/>

Done By:
- Dareen Hussein (ID: 900170917)
- Marwa Sulaiman (ID: 900172284)
- Zahraa Shehabeldin (ID: 900171683)<br/>

## Project Idea
We propose an embedded based car parking system that presents a solution to better organize and monitor the free and occupied parking spaces and reduce the parking traffics and time wastages.

The car parking system proposes pre-booking of parking slots at the entrance. To clarify, the available, occupied and booked parking slots are shown on a screen in the entrance, and the driver gets to choose one of the available slots to book through a message sent by his/her phone. The MCU is connected to a Bluetooth module that receives this booking and changes the chosen slot from ‘available’ to ‘reserved’ on the screen, and once the driver parks the car; the slot will be displayed as ‘occupied’. All the parking slots are provided with IR sensors that detect whether each slot is occupied or not and sends this information to the MCU on a real-time basis so it always displays accurate data. 

Example scenario:
* A car driver enters the parking area and chooses slot no.6 out of the displayed available slots. 
* Slot 6 is marked reserved so it can’t be chosen by the next driver in line.
* When the driver parks his car in slot 6, the IR sensor will detect that the slot is occupied and send this data to the MCU.
* The MCU changes the display to mark slot 6 as ‘occupied’ accordingly.
* Once the park becomes free again, the IR will detect it and it will be marked as ‘available’ in the display.

## Objective

The main objective of this project is to implement a smart parking system in order to reduce the problems such as traffic congestion in parking spaces.
The prime objectives of this project are:
* Provide a new and more organized method to park a vehicle.
* Provide information about the vacant slot where the vehicle has to be parked.
* Provide proper management with context to traffic management in parking areas, thus saving time for the driver.

## Components
### Software components:
* Keil uVision 5
* STM32CubeMX

### Hardware components:
* STM32 Nucleo-32: STM32L432KC 
  * The STM32 Nucleo-32 board provides an affordable and flexible way for users to try out new concepts and build prototypes by choosing from the various combinations of performance and power consumption features, provided by the STM32 microcontroller. It has 32-pins. These pins can be configured to work as input GPIO pins or as output pins to drive different modules like LEDs, relays, etc, as well as different alternative functions.
* Bluetooth Module: HC-06 
  * This module can be embedded in the customer applications. In this system, a Bluetooth module is used for booking slots at the entrance.
* Sharp GP2Y0A02YK0F IR sensors 
  * An IR sensor is an electronic device that emits in order to sense some aspects of the surroundings. In this system, an IR sensor is used to detect the vehicle's existence at the parking lot.
* 5v power supply

## Architecture
The Block diagram is used to describe the system:
![Block diagram](https://github.com/ZahraaShehabeldin/Embedded-Project-2/blob/main/WiKi-Images/Embedded_Pr2%20(1).png)
This picture is a demo for the actual parking:
![demo](https://github.com/ZahraaShehabeldin/Embedded-Project-2/blob/main/WiKi-Images/parking.jpg)