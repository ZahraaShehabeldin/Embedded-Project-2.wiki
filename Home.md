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

