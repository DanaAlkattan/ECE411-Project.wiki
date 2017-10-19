10/12/2016, Group 10
## LED Matrix Maze Project Proposal
## Team Members:
* Thao Tran
* Dana Alkattan
* William Boyd
* Andrew Vo
###  Overview
Our project is to create an interactive self-generating maze game. A single player will navigate an entry point to its destination on a 16x16 LEDs Matrix Maze by tilting the board which was set up with an Accelerometer sensor. The team will implement an algorithm for the self-generating maze and how to control the entry point via C programming language.

### Background  
We were presented with the requirements for this practicum that the project must:  
* Have one or more sensors (inputs).
* Have one or more actuators (outputs).
* Have one or more processing modules which control actuators based on sensors.
* Use a two or more layer PCB.
* Use 25% or more surface mount components that can be hand soldered.


In order to complete with the requirements for the practicum class, we are designing a tilt maze type game for an LED matrix. The product will have as actuators one or two individual LEDs and an LED matrix. It will have as sensors one or two simple buttons and an accelerometer. We believe that this design will meet the project requirements and is realizable in the time allowed.

###  Objectives 
* Get familiar with EagleCad to create PCB.
* To use AVR Programming Kit to burn Bootloader onto AVR Microcontroler.
* To gain experience in soldering surface mount components onto PCB board.
* To have project be assembled, debugged and tested at the end of the course.
* To gain experience in project management; i.e. documentation, budgeting, Timeline, etc..  

### Project Requirement
* Have one or more sensors (inputs).
* Have one or more actuators (outputs).
* Have one or more processing modules which control actuators based on sensors.
* Use a two or more layer PCB.
* Use 25% or more surface mount components that can be hand soldered.

###  Statement
As a part of ECE 411 and future capstone project preparation, our team is implementing a tilt maze type game using the disciplined design process that taught in class. This practicum project is intended to give us some necessary implementation skills as well as project management. We believe this design will meet all the aspects and requirement. Our goal is to have a working project to demonstrate at the end of the course. 

### Design and Technical Approach   
The project will be designed and debugged in specific steps:  
1. Code the maze program using Arduino UNO.
2. Design schematic for each section of project.  
3. Wire and test each section individually using Arduino UNO as Microcontroller.
4. Wire and test each section using individual Atmel328p as Microcontroller.  
5. Prepare final design schematic and board for production. 

### Documentation and Access
All the code and documentation files of the project will be shared via GitHub (https://github.com/DanaAlkattan/ECE411-Project).

### Functionality and Performance
This device will be based on the Atmel atmega 328p microcontroller. The product will have one or two buttons to handle power on and reset, and one or two LEDs to indicate the state of the device: on/off, game ready/game started. There will be an LED matrix that will display the game, and an accelerometer input will convert the tilt of the device to movement on the LED screen.   
This device will function in environments between 0 C and 60 C. It will use as a power source two AA batteries in series or 1 9volt battery.

### Evaluation
The following methods and factor will be used in order to evaluate the efficacy of the Project:
* Timing.
* Cost vs Benefit Analysis.
* Teamwork and Communication via each member.

###  Milestone
| Tasks                                          | Expected Finish Date|
|------------------------------------------------|---------------------|
| Team Form                                      | 10/05/17|         
| Project Idea List                              | 10/12/17| 
| Project Decision and Proposal                  | 10/19/17|
| Preliminary Schematic                          | 10/26/17|
| Final Schematic                                | 11/02/17|
| Preliminary layout                             | 11/09/17|
| Final layout                                   | 11/16/17|
| Preliminary Report                             | 11/23/17|
| Final Report                                   | 11/30/17|
| Presentation                                   | 12/4-12/8|

### Project Component list
* ATmega328 8-bits AVR microcontrollers
* Crystal oscillators
* Accelerometers
* 8 X 8 LED Matrices
* Resistors 
* Capacitors 
* 5V voltage regulators 
* Battery holders
* 9V batteries (for powering up the chip)

###  Project Budget 
Estimated cost varies between 75$-200$ per board. The total cost is estimated around 500$.


     