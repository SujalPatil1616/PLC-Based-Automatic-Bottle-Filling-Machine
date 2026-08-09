# PLC-Based Automatic Bottle Filling Machine

## Project Overview

The **PLC-Based Automatic Bottle Filling Machine** is an industrial automation and control-system simulation developed using **CODESYS V3.5**. The system demonstrates how a **PLC, sensors, actuators, conveyor mechanism, and filling valve** can work together to automate the bottle-filling process.

The control system is designed around a PLC-based control panel in which the input conditions from the bottle detection sensor, bottle positioning sensor, and filling-complete sensor are processed using **PLC logic**. The outputs control the conveyor motor and filling valve according to the current operating condition.

The main inputs used in the control logic are:

- `Start` – Starts or enables the automatic operation.
- `BottleDetected` – Indicates that a bottle has been detected on the conveyor.
- `BottlePositioned` – Indicates that the bottle has reached the filling position.
- `FillingComplete` – Indicates that the filling operation has been completed.

The main outputs are:

- `Conveyor` – Controls the conveyor movement.
- `FillingValve` – Controls the filling operation.

The PLC logic follows a simple sequence. When the system is started and a bottle is detected, the conveyor moves the bottle toward the filling position. While the bottle has not yet reached the required position, the conveyor remains ON and the filling valve remains OFF. Once the bottle is positioned, the conveyor stops and the PLC checks the filling-complete condition. If filling is not complete, the filling valve is activated. After the filling operation is completed, the valve is switched OFF and the conveyor can move the filled bottle toward the next stage. When the system is stopped, all outputs are switched OFF to place the machine in a safe state.

The control logic was implemented using **IEC 61131-3 Structured Text (ST)** in CODESYS. The logic can also be represented as a ladder-logic-based control sequence because the operation is fundamentally based on input conditions controlling corresponding outputs.

### System Visualization

The following visualization represents the complete automated filling-machine process, including the conveyor, bottle detection sensor, bottle positioning sensor, filling valve, PLC, machine status, and operating sequence.

![PLC-Based Automatic Bottle Filling Machine Visualization](Machine_Visualisation.jpeg)

### PLC Control Logic

The PLC program contains the input and output variables required for the automatic filling sequence. The logic continuously evaluates the input conditions and controls the conveyor and filling valve accordingly.

![PLC Control Logic](Automated_Filling_Machine_Control_System_PLC_Code.png)

The following test cases were used to verify the operation of the PLC control system.

### Test Case 1 – Bottle Approaching Filling Position

In the first test case, the system is started and a bottle is detected by the bottle sensor, but the bottle has not yet reached the filling position.

**Input Conditions:**

- Start = TRUE
- BottleDetected = TRUE
- BottlePositioned = FALSE
- FillingComplete = FALSE

**Expected Output:**

- Conveyor = TRUE
- FillingValve = FALSE

The PLC detects the bottle and keeps the conveyor running so that the bottle can move toward the filling position. The filling valve remains OFF because the bottle has not yet reached the required position.

![Test Case 1 - Bottle Approaching Filling Position](01_Bottle_Approaching_Filling_Position.png)

---

### Test Case 2 – Bottle Positioned and Filling Started

In the second test case, the bottle has reached the filling position. The bottle-position sensor becomes active while the filling operation is not yet complete.

**Input Conditions:**

- Start = TRUE
- BottleDetected = TRUE
- BottlePositioned = TRUE
- FillingComplete = FALSE

**Expected Output:**

- Conveyor = FALSE
- FillingValve = TRUE

The PLC stops the conveyor to keep the bottle stationary at the filling position and activates the filling valve. The bottle can now be filled.

![Test Case 2 - Bottle Positioned and Filling Started](02_Bottle_Positioned_Filling_Started.png)

---

### Test Case 3 – Filling Completed and Bottle Discharged

In the third test case, the bottle has been positioned and the filling operation has been completed.

**Input Conditions:**

- Start = TRUE
- BottleDetected = TRUE
- BottlePositioned = TRUE
- FillingComplete = TRUE

**Expected Output:**

- Conveyor = TRUE
- FillingValve = FALSE

The PLC recognizes that the filling operation is complete and switches OFF the filling valve. The conveyor is then activated to move the filled bottle away from the filling station and prepare the system for the next bottle.

![Test Case 3 - Filling Completed and Bottle Discharging](03_Filling_Completed_Bottle_Discharging.png)

---

### Test Case 4 – System Stopped / Safe State

In the fourth test case, the Start input is switched OFF. This represents the system being stopped by the operator or placed in a safe state.

**Input Conditions:**

- Start = FALSE
- BottleDetected = FALSE
- BottlePositioned = FALSE
- FillingComplete = FALSE

**Expected Output:**

- Conveyor = FALSE
- FillingValve = FALSE

When the Start signal is OFF, the PLC disables the machine outputs. Both the conveyor and filling valve remain OFF, ensuring that the system does not continue operating when the machine is stopped.

![Test Case 4 - System Stopped Safe State](04_System_Stopped_Safe_State.png)

The four test cases demonstrate the complete operating sequence of the automated filling machine, from detecting an approaching bottle, positioning and filling it, completing the filling operation, discharging the filled bottle, and finally placing the machine in a safe stopped state.

## Key Features

- PLC-based industrial automation
- CODESYS V3.5 simulation
- Automatic bottle detection
- Conveyor motor control
- Bottle positioning control
- Automatic filling-valve control
- Filling-complete detection
- Sequential control logic
- Safe system shutdown
- Multiple test-case validation
- Machine visualization and simulation

## Software Used

- **CODESYS V3.5 SP22 Patch 3**
- **CODESYS Control Win V3 x64**
- IEC 61131-3 Structured Text (ST)
- PLC-based control-system simulation

## Applications

This type of PLC-based automation can be applied in:

- Beverage bottling plants
- Water filling systems
- Pharmaceutical packaging
- Chemical liquid filling
- Food-processing industries
- Industrial production lines

## Conclusion

The project demonstrates the implementation of a basic **industrial bottle-filling automation system using PLC control logic**. The combination of sensors, conveyor control, filling-valve control, and sequential PLC logic enables the machine to perform the complete filling process automatically. The simulation and test cases verify that the system responds correctly to different operating conditions while maintaining a safe state when the system is stopped.
