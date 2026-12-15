# Smart Door Reminder
A smart door reminder system combining digital logic and embedded systems.

**Digital Logic & Embedded Systems Project**

- **Author:** James Do
- **University:** Texas State University
- **Major:** Electrical Engineering
- **Course:** EE 2320 – Digital Logic
- **Semester:** Fall 2026
- **Completed:** December 2026
-------------------------------------------------------------------------------------------------------------------------
## Project Demonstration
[Watch the Project Demonstration Video](https://drive.google.com/file/d/19vpXX23c8JSaCd5vdEctObe6TMfxO8HT/view?usp=sharing) 

-------------------------------------------------------------------------------------------------------------------------

## 1. Project Overview
The Smart Door Reminder is an individual engineering project designed and 
developed for the Digital Logic course at Texas State University.
The purpose of this project is to remind users when a door is left open or unlocked. 
The system combines digital logic circuits, sensors, timing circuits, 
and Arduino programming to provide real-time visual and automated voice reminders.

## 2. System Functionality
- **Red LED:** The door is open.
- **Yellow LED:** The door is closed but unlocked.
- **Green LED:** The door is closed and locked.
- Activates LCD and voice reminders after a three-second delay.
- Repeats reminders while the door remains open or unlocked.
- Stops all reminders when the door is properly closed and locked.

## 3. Hardware Components
- Arduino Nano Every
- DFPlayer Mini
- 74LS Series Logic ICs
- Magnetic Reed Switch
- Microswitch
- LCD 1602 I2C
- LED Indicators
- 8Ω 3W Speaker
- MicroSD Card
- Breadboards
- Resistors and Capacitors

## 4. Engineering Design & Development
I initially designed and built the system using digital logic ICs, NE555 timers, 
counters, flip-flops, and a buzzer. After multiple rounds of testing and troubleshooting, 
I independently upgraded the system to a second version by integrating Arduino Nano Every, 
DFPlayer Mini, and an LCD display. The upgraded version simplified the circuit design, 
improved system functionality, and introduced automated visual and voice reminders.
The final design combines digital logic circuits with embedded programming 
to create a more practical and interactive reminder system.

## 5. Circuit Design
The final circuit design integrates digital logic circuits with Arduino Nano Every 
to process sensor inputs, monitor door and lock status, and control the reminder system.
- Digital logic circuits process signals from the magnetic reed switch and microswitch.
- LED indicators display the current door and lock status.
- Arduino Nano Every manages the timing and reminder functions.
- The LCD display provides visual notifications.
- DFPlayer Mini and the speaker provide automated voice reminders.

## 6. Hardware Development
I designed and constructed a miniature house using recycled wood and transparent plastic panels.
The transparent design allows viewers to easily observe the internal electronic components, wiring, 
circuit connections, and overall system operation. The removable panels also provide easy access 
to the internal hardware for testing, troubleshooting, and future improvements.

## 7. Technical Skills Applied
- Digital Logic Design
- Embedded Systems
- Circuit Design
- C/C++ Programming
- Arduino Development
- Microcontroller Programming
- Hardware Prototyping
- Hardware and Software Integration
- Circuit Troubleshooting
- System Testing
- Technical Documentation

## 8. Engineering Challenges & Lessons Learned
Throughout this project, I faced several challenges with circuit design, component selection, 
and hardware integration. I learned how to read datasheets, troubleshoot circuits, 
test individual components, and combine hardware with Arduino programming. 
This project also helped me improve my problem-solving skills and ability to learn independently.

## 9. Project Documentation
- [Final Project Report (PDF)](PROJECT%20REPORT%20JAMESDO.pdf)
- [Supplemental Files (PDF)](https://github.com/JamesDo2000-tai/Smart-Door-Reminder/blob/main/SUPPLEMENTAl%20PROJECT%20JAMESDO.pdf)

## 10. Future Improvements
I would like to upgrade the Smart Door Reminder into a Smart Automatic Door Closing and Locking System.
The upgraded system would automatically close and lock the door if the user forgets, 
while an obstacle detection sensor would help prevent the door from closing on objects in its path.

