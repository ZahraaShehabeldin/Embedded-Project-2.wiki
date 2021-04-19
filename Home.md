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


