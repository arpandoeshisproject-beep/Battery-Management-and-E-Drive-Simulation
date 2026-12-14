:::writing{variant="document" id="84261"}
# Battery Management and E-Drive Simulation

## Project Overview

This project focuses on battery management and electric drivetrain simulation using MATLAB/Simulink.

Developed as a Major Project under the E-Drive: A 45-Day Industrial Training Programme on Electric Vehicles and Simulation Software by MyEquation.

The project integrates a battery management model with an electric drive system to simulate vehicle operation, battery State of Charge (SOC) monitoring, low-battery protection and external charging behaviour.

## Project Objectives

1. Implement battery SOC monitoring during vehicle operation.
2. Simulate battery discharge as the vehicle operates.
3. Automatically stop vehicle operation when SOC falls below 10%.
4. Simulate battery SOC recovery when an external charging current source is connected.

## Key Functionalities

- Real-time battery SOC monitoring.
- SOC threshold detection using a Compare-To-Constant block.
- Dynamic battery discharge modelling.
- Automatic motor cut-off below 10% SOC.
- External charger detection.
- Battery charging simulation.
- Vehicle speed and motor current monitoring.

## Simulation Platform

- MATLAB
- Simulink
- Simscape (include if required by your model)

## Repository Structure

```text
Battery-Management-and-E-Drive-Simulation/
│
├── Simulink_Model/
│   └── myequation.slx
│
├── Documentation/
│   └── Edrive_PROJECT REPORT.pdf
│
├── Video_Demonstration/
│   └── MAJOR PROJECT.mp4
│
├── Screenshots/
│   └── WHOLE DRIVETRAIN.png
│
├── README.md
└── .gitignore
```

## How to Run

1. Clone or download this repository.
2. Open MATLAB.
3. Navigate to the `Simulink_Model` directory.
4. Open `myequation.slx`.
5. Ensure the required MATLAB toolboxes and libraries are installed.
6. Run the simulation and observe the drivetrain and battery responses.

## Project Documentation

Refer to the `Documentation` folder for the complete technical project report.

The `Video_Demonstration` folder contains the project demonstration.

## Training Programme

E-Drive: Electric Vehicle and Software Simulation  
MyEquation – 45-Day Industrial Training Programme

:::