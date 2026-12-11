# Automated Juice Mixing and Bottle Dispensing System

## Project Overview

This project involves the development of a PLC-based automated juice mixing and bottle dispensing system designed to automate the processes of tank filling, timed mixing, and liquid dispensing. The system uses Mitsubishi PLC ladder logic for process control and a Human-Machine Interface (HMI) for operator interaction and process monitoring.

The project was developed using Mitsubishi GX Works2 for PLC programming and GT Designer3 for HMI development, with testing conducted using a physical Mitsubishi FX3U-24MR PLC trainer and available laboratory components.

## Project Objectives

- Automate the tank filling, mixing, and bottle dispensing sequence.
- Implement sensor-based control and timed process operations through PLC ladder logic.
- Develop an HMI for process monitoring, operator control, and status visualization.
- Demonstrate the PLC program using a physical PLC trainer.

## My Contributions

- Designed the process sequence and developed the PLC ladder logic using Mitsubishi GX Works2.
- Designed the HMI using GT Designer3 to provide process controls, status indicators, timer displays, and tank-level visualization.
- Prepared and tested the PLC program using a physical Mitsubishi FX3U-24MR trainer.

## Technologies Used

| Category | Tools / Components |
|---|---|
| PLC | Mitsubishi FX3U-24MR |
| PLC Programming | Mitsubishi GX Works2 |
| HMI Development | GT Designer3 |
| Control Method | PLC Ladder Logic |
| System Components | Sensors, Valves/Cylinders, DC Motor, Conveyor |

## System Operation


## System Flowchart


## System Flowchart

The following flowchart illustrates the main operating sequence of the automated juice mixing and bottle dispensing system, including standard operation, multi-cycle mixing, bottle dispensing, and system reset.

### Main Operating Sequence

```mermaid
flowchart TD
    A([System Ready]) --> B{Mixing settings selected?}

    B -- No --> C[Set default mixing time to 10 seconds<br/>Loop counter = 0]
    B -- Yes --> D[Select mixing time:<br/>X5 = 3s, X6 = 5s, X7 = 8s<br/>Each selection increments loop counter]

    C --> E[Press START X0]
    D --> E

    E --> F[Green light Y7 ON]
    F --> G[Extend inlet valve Y1<br/>Fill tank]
    G --> H{Level Sensor 1 X10<br/>detects 100%?}

    H -- No --> G
    H -- Yes --> I[Close inlet valve Y2]
    I --> J[Wait 2 seconds]
    J --> K[Run DC motor Y5<br/>for selected mixing time]

    K --> L{Additional mixing<br/>cycles remaining?}
    L -- Yes --> M[Update loop counter]
    M --> K
    L -- No --> N[Open dispensing valve Y3]

    N --> O[Fill positioned bottle<br/>with 10% of tank juice]
    O --> P[Close dispensing valve Y4]
    P --> Q[Run conveyor Y11<br/>for 2 seconds]
    Q --> R{Tank empty?<br/>Level Sensor 2 X11}

    R -- No --> N
    R -- Yes --> S[Close dispensing valve Y4]
    S --> T[Reset process parameters]
    T --> A
```

### Stop and Emergency Functions

```mermaid
flowchart TD
    A([Process Running]) --> B{Control input?}

    B -- STOP X1 --> C[Pause current process]
    C --> D[Red light Y10 ON]
    D --> E{START X0 pressed?}
    E -- No --> E
    E -- Yes --> F[Resume process<br/>from paused state]

    B -- E-STOP X2 --> G[Stop process immediately]
    G --> H[Red light Y10 ON<br/>Buzzer Y6 ON]
    H --> I{RESET/HOMING X4 pressed?}
    I -- No --> I
    I -- Yes --> J[Reset parameters<br/>Close open valves]
    J --> K([Return to Ready State])
```


The system operates in two modes: Standard Process and Multi-Cycle Process. Both modes automate tank filling, juice mixing, and bottle dispensing through PLC-controlled sequencing.

### 1. Standard Process

The standard process begins when the operator presses the START button (X0). The system sets the mixing duration to 10 seconds and initializes the process without additional mixing loops. The GREEN LIGHT (Y7) turns on to indicate that the system is active, and the INLET VALVE (Y1) extends to fill the tank.

When the tank reaches its full level, LEVEL SENSOR 1 (X10) detects the condition, and the inlet valve retracts to close (Y2). After a 2-second delay, the DC MOTOR (Y5) starts and mixes the juice for 10 seconds.

After mixing, the DRAIN/DISPENSE VALVE (Y3) opens to dispense juice from the tank into the bottle positioned on the conveyor (Y11). Each bottle is filled with approximately 10% of the tank's juice. Once dispensing is completed for a bottle, the valve closes (Y4), and the conveyor moves for 2 seconds to position the next empty bottle.

The dispensing sequence repeats until the tank is empty. LEVEL SENSOR 2 (X11) detects the empty condition, and the drain/dispense valve closes (Y4). The system resets its parameters and returns to its ready state.

### 2. Multi-Cycle Process

The multi-cycle process follows the same filling and dispensing sequence as the standard process, but allows the operator to select the mixing duration and the number of mixing cycles before starting.

The operator selects the desired mixing duration using one of the following buttons:

| Input | Mixing Duration |
|---|---|
| X5 | 3 seconds |
| X6 | 5 seconds |
| X7 | 8 seconds |

Each press of a mixing-time selection button also increments the LOOP counter by one. Once the desired settings are selected, the operator presses START (X0) to begin the process.

After the tank is filled and the initial delay is completed, the DC MOTOR performs the selected mixing duration. Instead of immediately dispensing the juice, the system repeats the mixing operation until the LOOP counter reaches zero. Once all selected mixing cycles are completed, the system proceeds with bottle dispensing, following the same sequence used in the standard process.

### 3. Stop, Emergency Stop, and Reset Functions

**STOP (X1):** Pauses the current process and turns on the RED LIGHT (Y10) to indicate that the machine is inactive. When the START button (X0) is pressed again, the process resumes from where it was paused.

**E-STOP (X2):** Immediately stops the process and activates the RED LIGHT (Y10) and BUZZER (Y6) to indicate an emergency condition.

**RESET/HOMING (X4):** Resets the system parameters and closes any open valves. The reset/homing function can be activated regardless of whether the emergency stop has been released.

### 4. PLC Trainer Implementation Note

During implementation on the physical PLC trainer, the STOP push button (X1) uses a normally closed (NC) physical contact. The input is energized when the trainer is powered on and de-energizes when the button is pressed.

To accommodate this input behavior, the X1 contact in the ladder program was changed from an NC contact to an NO contact before uploading the program to the trainer. This allows the rung to remain active while X1 is energized and open when the STOP button is pressed, enabling the intended stop function.

## PLC Program

<p align="center">
  <a href="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/28108aeb74b5704cc7a35670ebdc78e19fc0b2d0/Images/PLC%20Ladder%20Logic%20Program/Screenshot%202026-11-22%20222006.png" target="_blank">
    <img src="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/28108aeb74b5704cc7a35670ebdc78e19fc0b2d0/Images/PLC%20Ladder%20Logic%20Program/Screenshot%202026-11-22%20222006.png" width="90%"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/28108aeb74b5704cc7a35670ebdc78e19fc0b2d0/Images/PLC%20Ladder%20Logic%20Program/Screenshot%202026-11-22%20222036.png" target="_blank">
    <img src="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/28108aeb74b5704cc7a35670ebdc78e19fc0b2d0/Images/PLC%20Ladder%20Logic%20Program/Screenshot%202026-11-22%20222036.png" width="90%"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/28108aeb74b5704cc7a35670ebdc78e19fc0b2d0/Images/PLC%20Ladder%20Logic%20Program/Screenshot%202026-11-22%20222102.png" target="_blank">
    <img src="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/28108aeb74b5704cc7a35670ebdc78e19fc0b2d0/Images/PLC%20Ladder%20Logic%20Program/Screenshot%202026-11-22%20222102.png" width="90%"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/28108aeb74b5704cc7a35670ebdc78e19fc0b2d0/Images/PLC%20Ladder%20Logic%20Program/Screenshot%202026-11-22%20222123.png" target="_blank">
    <img src="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/28108aeb74b5704cc7a35670ebdc78e19fc0b2d0/Images/PLC%20Ladder%20Logic%20Program/Screenshot%202026-11-22%20222123.png" width="90%"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/28108aeb74b5704cc7a35670ebdc78e19fc0b2d0/Images/PLC%20Ladder%20Logic%20Program/Screenshot%202026-11-22%20222147.png" target="_blank">
    <img src="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/28108aeb74b5704cc7a35670ebdc78e19fc0b2d0/Images/PLC%20Ladder%20Logic%20Program/Screenshot%202026-11-22%20222147.png" width="90%"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/28108aeb74b5704cc7a35670ebdc78e19fc0b2d0/Images/PLC%20Ladder%20Logic%20Program/Screenshot%202026-11-22%20222254.png" target="_blank">
    <img src="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/28108aeb74b5704cc7a35670ebdc78e19fc0b2d0/Images/PLC%20Ladder%20Logic%20Program/Screenshot%202026-11-22%20222254.png" width="90%"/>
  </a>
</p>

## HMI Design

<p align="center">
  <a href="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/a10cdc5bc2ec10ee4b053d03478c720eb359cc8b/Images/HMI%20Design/HMI_DESIGN.png" target="_blank">
    <img src="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/a10cdc5bc2ec10ee4b053d03478c720eb359cc8b/Images/HMI%20Design/HMI_DESIGN.png" width="90%"/>
  </a>
</p>

## Hardware and Implementation

<p align="center">
  <a href="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/226a5672e462201cbf6078fd833d1dbcb5832abc/Images/Hardware%20and%20Implementation/PLC%20Trainer.jpg" target="_blank">
    <img src="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/226a5672e462201cbf6078fd833d1dbcb5832abc/Images/Hardware%20and%20Implementation/PLC%20Trainer.jpg" width="90%"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/226a5672e462201cbf6078fd833d1dbcb5832abc/Images/Hardware%20and%20Implementation/Control%20Panel%20Board.jpg" target="_blank">
    <img src="https://github.com/earljasperendaya/automated-juice-mixing-dispensing-system/blob/226a5672e462201cbf6078fd833d1dbcb5832abc/Images/Hardware%20and%20Implementation/Control%20Panel%20Board.jpg" width="90%"/>
  </a>
</p>

## Testing and Results

The PLC program was tested using a physical Mitsubishi FX3U-24MR trainer to demonstrate the system's control sequence and interaction with the available hardware components.

The testing focused on the implementation of the PLC ladder logic, input and output responses, and the programmed sequence for the automated juice mixing and dispensing process.

### Testing Areas

- **PLC Program Execution:** Tested the uploaded ladder logic on the Mitsubishi FX3U-24MR PLC trainer.
- **Input and Output Control:** Examined the response of the connected input devices and output components based on the programmed control logic.
- **Process Sequencing:** Evaluated the programmed sequence for tank filling, timed mixing, and bottle dispensing.
- **HMI Operation:** Developed the GT Designer3 interface for operator controls and process monitoring.

### Results

The project demonstrated the implementation of PLC-based process control using Mitsubishi GX Works2 and an HMI developed through GT Designer3.

Further testing evidence, including actual hardware setup photographs, program screenshots, and observed system responses, will be included in this repository.

## Project Documentation

This section contains supporting materials related to the design, programming, and implementation of the automated juice mixing and bottle dispensing system.

The following documentation will be organized and added to the repository:

- **System Flowchart:** Visual representation of the complete operating sequence, including standard and multi-cycle processes.
- **PLC Ladder Logic:** Selected GX Works2 program screenshots and supporting program documentation.
- **HMI Design:** GT Designer3 interface screenshots showing operator controls, indicators, and process visualization.
- **I/O Assignment:** List of PLC input and output addresses and their corresponding functions.
- **Hardware Implementation:** Photographs and descriptions of the Mitsubishi FX3U-24MR trainer and connected components.
- **Testing Evidence:** Available screenshots and photographs documenting program execution and observed system responses.

## Project Demonstration

A video demonstration of the project is available, showing the PLC trainer setup, connected wiring, output components mounted on the demonstration board, and an explanation of the system's operating sequence.

**Video Demonstration Link:** https://drive.google.com/file/d/18F4rIKQbaD37dZSWa1OlpGiErLWb3jXM/view?usp=sharing

## Future Improvements

Although the project demonstrates PLC-based automation of juice mixing and bottle dispensing, several improvements could further enhance its functionality, monitoring capabilities, and operational reliability.

- **Improved Liquid Measurement:** Implement a more precise liquid-level or flow measurement system to improve dispensing consistency for each bottle.
- **Enhanced HMI Monitoring:** Add more detailed process information, including production counts, operating status, and system alarms.
- **Fault Detection and Alarms:** Incorporate additional fault monitoring for sensor failures, abnormal operating conditions, and component malfunctions.
- **Production Data Monitoring:** Add production counters and operating data to help monitor the number of bottles processed and overall system performance.
- **Improved Safety Features:** Introduce appropriate safety devices and control measures to improve operator protection during machine operation.

---

**Project Type:** Academic Group Project  
**Programming Software:** Mitsubishi GX Works2  
**HMI Software:** GT Designer3
