# 5. Concept Evaluation and Product Architecture

Project: Wireless Mobile Cement Dispensing Bot

The objective of this project is to design a compact, low-cost, mobile cement dispensing system that can carry dry cement and dispense a measured quantity wirelessly. The proposed system will minimize manual handling and exposure to cement dust, reduce physical effort, material wastage, and ensure dosage consistency.

The following evaluation compares four alternative design architectures. The scores are preliminary and should be validated against the design sketches and prototype testing results.

## 5.1 Pugh Chart

The Pugh chart compares four design concepts against a datum design (Design 3) using a set of selection criteria. The scoring convention is as follows:

- `++` = significantly better than the datum (+2)
- `+` = better than the datum (+1)
- `0` = same as the datum (0)
- `-` = worse than the datum (-1)
- `--` = significantly worse than the datum (-2)

### 5.1.1 Weighted Comparison Table

| Design Objectives | Weight | Design 1 | Design 2 | Design 3 (Datum) | Design 4 |
|:---|---:|:---:|:---:|:---:|:---:|
| Safety | 9 | + | 0 | 0 | - |
| Dispensing Accuracy | 10 | ++ | + | 0 | + |
| Portability | 6 | + | ++ | 0 | - |
| Dust Control | 9 | ++ | + | 0 | ++ |
| Ease of Prototyping | 8 | + | ++ | 0 | - |
| Use of Standard Parts | 6 | + | ++ | 0 | - |
| Cost Effectiveness | 6 | 0 | ++ | 0 | -- |
| Wireless Operation | 5 | ++ | + | 0 | + |
| Weighted Total | | 77 | 73 | 0 | -8 |

Note: This is a provisional weighted selection table for the four assumed design architectures. The weighted total was calculated by multiplying individual scores by the weights and summing the results.

### Design descriptions

- Design 1: Mobile hopper with a motorized screw (auger) dispenser, load-cell measurement, and wireless control
- Design 2: Mobile hopper with a motorized gravity gate, load-cell measurement and wireless control
- Design 3: Datum design – hopper with a mobile gate
- Design 4: Vacuum or pneumatic cement transfer and dispensing system

### 5.1.2 Justification for Scores Given

#### Design 1: Motorized Screw Dispenser

| Objective | Score | Justification |
|:---|---:|---:|
| Safety | + | Wireless operation lets the operator stay away from the dispensing nozzle; protective covers and an emergency stop are mandatory |
| Dispensing Accuracy | ++ | Motorized auger screw and load-cell measurement let the operator stop dispensing near the target weight |
| Portability | + | A mobile base can carry the hopper and the motor-driven dispenser, although the system will be heavy |
| Dust Control | ++ | Enclosed hopper and auger can minimize dust compared to manual scooping and pouring |
| Ease of Prototyping | + | Commercial geared motors, augers, load cells, and microcontrollers are readily available, although the mechanical design requires precision |
| Use of Standard Parts | + | Fasteners, motors, wheels, and off-the-shelf electronics are available; the auger cover needs fabrication |
| Cost Effectiveness | 0 | Metering and measurement functions may add to the cost, so the design is provisionally scored equal to the datum |

| Wireless Operation | ++ | Wireless operation can be used to set the target weight, initiate dispensing, indicate the status, and provide feedback on the quantity

#### Design 2: Motorized Gravity Gate
| Objective | Score | Justification |
|:---|---:|---:|
| Safety | 0 | Manual gate opening exposes the operator to cement dust, although the operator can stay away from the hopper |
| Dispensing Accuracy | + | Load-cell measurement helps achieve consistent weights, although the flow rate may be hard to estimate |
| Portability | ++ | Gate dispensers are generally lighter and have fewer parts than screw mechanisms |
| Dust Control | + | An enclosed hopper helps keep cement dust in check, although some dust escapes when the gate opens |
| Ease of Prototyping | ++ | A hopper, gate, and load-cell can be fabricated with standard hinges, fasteners, and actuators |
| Use of Standard Parts | ++ | Standard parts include actuators, fasteners, sheet metal, hinges, power supplies, and microcontrollers |
| Cost Effectiveness | ++ | The dispenser lacks a motor, reducing fabrication and maintenance costs |
| Wireless Operation | + | Wireless control of the gate is relatively straightforward, although it takes more effort to stop dispensing near the target weight
#### Design 3: Datum Design – Basic Mobile Hopper
Design 3 establishes the baseline performance for a hopper with a mobile gate.
| Objective | Score | Justification |
|:---|---:|---:|
| Safety | 0 | Establishes the baseline for safety |
| Dispensing Accuracy | 0 | Establishes the baseline for dispensing accuracy |
| Portability | 0 | Establishes the baseline for portability |
| Dust Control | 0 | Establishes the baseline for dust control |
| Ease of Prototyping | 0 | Establishes the baseline for ease of fabrication |
| Use of Standard Parts | 0 | Establishes the baseline for use of standard parts |
| Cost Effectiveness | 0 | Establishes the baseline for cost-effectiveness |
| Wireless Operation | 0 | Establishes the baseline for wireless operation
#### Design 4: Vacuum or Pneumatic Cement Dispensing
| Objective | Score | Justification |
|:---|---:|---:|
| Safety | – | Additional precautions are needed with high-pressure equipment |
| Dispensing Accuracy | + | Metering can be achieved with an appropriate vacuum system |
| Portability | – | High-pressure blowers, vacuum pumps, flexible tubing, and filters add weight and complexity to the system |
| Dust Control | ++ | An enclosed path with vacuum filtration minimizes dust dispersion during transport and dispensing |
| Ease of Prototyping | – | Fabrication involves solving several fluid power and sealing challenges |
| Use of Standard Parts | – | Some parts are standard, but an integrated vacuum system may require specialized components |
| Cost Effectiveness | – – | The added equipment and complexity can make the system prohibitively expensive |
| Wireless Operation | + | Electronic controls can be used to operate the system remotely, although wireless operation does not reduce complexity
## 5.2 Selected Design
Recommended concept: Design 1 – mobile auger-based cement dispenser with load-cell feedback and wireless control
It has the highest weighted score (77) among the four options and offers the best combination of controlled material flow, measurement, and remote operation. It also incorporates several desirable features that can be added later, such as a battery indicator, low-material warning, and dispensing logs.
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/be1019e8-2033-45a5-a79c-b8b52708bc30" />
 

<img width="1448" height="1086" alt="WhatsApp Image 2026-10-13 at 3 32 30 PM" src="https://github.com/user-attachments/assets/db741896-e79e-4a98-a206-86a8d1fcbd35" />




### 5.2.1 Reasons for Selecting Design 1
1. Dispensing accuracy: The system includes a load cell to measure cement weight instead of relying on the operator’s perception
2. Controlled material flow: A motorized auger lets the operator regulate the material flow instead of using a manual gate
3. Reduced dust exposure: An enclosed hopper and auger reduce cement dust in the working environment compared to manual scooping and pouring
4. Portability: A wheeled base lets the operator transport the dispenser to the desired location
5. Wireless operation: The operator can set the target weight and start/stop dispensing from a distance
6. Expandable design: The dispenser can be upgraded to indicate low material levels and include dispensing records
### 5.2.2 Engineering Considerations
- The hopper and auger need to be durable against abrasive materials and resistant to corrosion
- The hopper geometry should facilitate free material flow to avoid clogging
- Vibration effects on the load cell need to be minimized by isolating it from the main frame
- The dispenser’s microcontroller should be programmed to account for material inertia to avoid over-dispensing
- Moving parts should be protected by covers, and an emergency stop should be included
- Electronics should be protected from dust and physical damage
- The dispensing accuracy, mobility, and overall cost need to be validated by prototyping
Prototype recommendation: A small-scale prototype should use a wheeled stand, an enclosed hopper, a low-voltage gear motor, an auger, a load cell, a microcontroller, a motor driver, a battery, and a wireless module. Test the dispensing mechanism on a stand before adding wheels and other features
## 5.3 Product Architecture
Product architecture refers to the way in which a product is organized into discrete elements.
### 5.3.1 Main Product Modules
| Module | Main Components | Primary Function |
|:---|:---|:---|
| Mobile Platform | Chassis, wheels, and drive motors | Moves the dispenser and carries cement |
| Cement Storage | Hopper, lid, seals, and outlet | Stores cement and controls material flow |
| Metering Mechanism | Auger, housing, bearings, and motor | Transfers material to the dispensing outlet |
| Quantity Measurement | Load cell, mounting plate, and amplifier | Measures the weight of the dispensed material |
| Control System | Microcontroller and motor drivers | Controls dispensing and motion |
| Wireless Interface | Bluetooth/Wi-Fi module and operator interface | Communicates with the operator |
| Power System | Battery, regulators, switches, and wiring | Distributes power to the dispenser subsystems |
| Safety System | Emergency stop, covers, seals, and protections | Minimizes operator danger and equipment damage
The final configuration depends on whether the load cell measures the entire hopper or a separate receiving weight platform. The quantity measurement function must be able to differentiate between the dispensed and the remaining material.
### 5.3.2 Architecture Description
The mobile platform holds the hopper, metering mechanism, power supply, and control electronics. The hopper stores cement and feeds it into the motorized auger. The auger rotates to transfer material to the dispensing outlet, where the load cell measures the dispensed quantity. The control system receives wireless input from the operator, regulates dispensing, and provides feedback on the quantity.
The power system distributes power to the dispenser’s drive motor, auger, and electronics. The safety system ensures operator safety during dispensing and transport by protecting the operator from hazards and minimizing mechanical and electrical failures.
## 5.4 Function Clustering
Function clustering groups similar functions and integrates related components to form modules. Grouping similar functions into modules helps simplify the assembly, testing, and maintenance processes and supports future product development.
| Function Cluster | Functions | Components |
|:---|:---|:---|
| Mobility | Move, steer, and stop the bot | Chassis, wheels, and motor drives |
| Storage | Store cement and protect it from environmental effects | Hopper, lid, and structural frame |
| Material Flow | Transfer material to the dispensing outlet | Auger, bearings, and motor |
| Quantity Measurement | Measure the dispensed material | Load cell, amplifier, and controller |
| Wireless Control | Communicate with the operator | Bluetooth/Wi-Fi module and interface |
| Feedback Control | Regulate dispensing and motor speed | Microcontroller and motor driver |
| Power Supply | Store and distribute power | Battery, regulators, switches, and wiring |
| Safety and Dust Management | Reduce cement dust exposure and operator risk | Enclosures, guards, emergency stop, and filters
### Function Cluster Descriptions
1. Mobility: This cluster moves the dispenser to the desired location and orients it for dispensing
2. Storage: This cluster holds the material in a covered compartment to protect it from the elements
3. Material flow: This cluster transports the material to the dispensing outlet using a screw conveyor
4. Quantity measurement: This cluster uses a load cell to measure the dispensed material
5. Wireless control: This cluster lets the operator send commands to the dispenser and receive status updates
6. Feedback control: This cluster regulates dispensing and motor speed based on the measured material quantity
7. Power supply: This cluster provides power to the dispenser’s electronics and mechanical components
8. Safety and dust management: This cluster reduces cement dust exposure by enclosing mechanical parts and protecting the operator from moving parts and high voltages
## 5.5 Interaction Between Subsystems
Cement dispensing bot has four main subsystems: material, data, spatial, and energy. Although these systems perform different tasks, they must work together to form a working system.
### 5.5.1 Subsystem Table
| Subsystem | Inputs | Outputs | Main Components |
|:---|:---|:---|:---|
| Material | Dry cement, mechanical loads, and motion | Stored, transported, and dispensed cement | Hopper, auger, outlet, chassis, and wheels |
| Data | Wireless commands, load-cell signals, and motor feedback | Motor commands, measured mass, alerts, and status | Controller, wireless module, load-cell amplifier, and sensors |
| Spatial | Position, dimensions, clearances, and worksite conditions | Machine location, alignment, and collision avoidance | Chassis, hopper, auger, wheels, and mounting structure |
| Energy | Battery power and operator power commands | Mechanical motion, material transport, and electronics power | Battery, motors, motor drivers, and power regulators
### 5.5.2 Interaction Table
| Subsystem Interaction | Type of Interaction | Description | Design Consideration |
|:---|:---|:---|:---|
| Material ↔ Data | Measurement and feedback | The load-cell measures the dispensed cement, and the controller uses this information to stop dispensing. | Calibration and material isolation are needed to achieve accurate measurements and minimize errors due to vibration and material inertia. |
| Material ↔ Spatial | Layout and movement | The hopper, auger, and wheels must fit within the machine’s dimensions while maintaining functionality. | Avoid machine rollover, dispensing obstructions, and interference between the wheels and the dispensing mechanism. |
| Material ↔ Energy | Motion and forces | The auger motor converts electrical energy into rotational motion to transport the material. The drive motor provides mechanical power to move the machine. | Select appropriate motor ratings to overcome friction and achieve the desired dispensing rate. |
| Data ↔ Energy | Power and signal integrity | The controller, wireless module, load-cell amplifier, and sensors require stable power supply and signal integrity. | Isolate the motor drive electronics from the signal processing and wireless circuits to minimize noise and voltage fluctuations. |
| Data ↔ Spatial | Operating state and position sensing | The controller uses the position and motion information to manage dispensing and navigation. | The dispensing operation can be disabled when the machine is not in the correct position or is moving |
| Spatial ↔ Energy | Resistance and motion | The terrain, wheel size, ground friction, and machine center of gravity affect energy consumption and machine motion. | Size the battery according to the expected motor current, duty cycle, and operating time. Keep the center of gravity low to maximize stability. |
### 5.5.3 Detailed Subsystem Interactions
#### 1. Material Subsystem
The material subsystem transports dry cement from the hopper to the dispensing outlet. It must be designed to minimize dust generation and exposure while ensuring consistent material flow. The dispensing outlet must allow the operator to direct the material stream into the desired receiving container.
#### 2. Data Subsystem
The data subsystem receives wireless operator commands, processes the dispensing data, and provides feedback to the operator. It consists of the dispensing controller, the wireless communication module, and the quantity measurement circuitry. The data management function must be carefully tuned to minimize measurement errors due to mechanical vibrations, material inertia, and signal noise.
#### 3. Spatial Subsystem
The spatial subsystem defines the overall layout of the mobile dispenser. It determines the placement of the hopper, auger, wheels, and other components to ensure functionality while minimizing the machine’s size and weight. The hopper and dispensing outlet must be located in an accessible position, and the working part of the auger must be isolated from the main frame.
#### 4. Energy Subsystem
The energy subsystem supplies electrical power to the drive motor, auger motor, controller, and other electronics. The power source consists of a rechargeable battery and voltage regulators that provide stable power to the different subsystems. The battery size must be selected according to the motor current requirements and estimated operating time.
| Cost Effectiveness | 6 | 0 | ++ | 0 | -- |
| Wireless Operation | 5 | ++ | + | 0 | + |
| Weighted Total | | 77 | 73 | 0 | -8 |

Note: These are provisional scores for the assumed architectures below. The weighted total is calculated by considering the weights of each criterion.

### Description of design alternatives

Design 1: Mobile hopper with a motorised auger (screw) dispenser, load-cell measurement and wireless control.
Design 2: Mobile hopper with a motorised gravity gate, load-cell measurement and wireless control.
Design 3: Basic mobile hopper with a dispensing gate (datum).
Design 4: Cement transfer and dispensing using vacuum or pneumatic system.
## 5.1.2 Justification for Scores Given
### Design 2: Motorised gravity gate + load cell
| Objective | Score | Justification |
|:---|:---:|:---|
| Safety | 0 | Wireless operation is possible, but an open gate will let out cement dust unless enclosed. |
| Dispensing Accuracy | + | A load cell can measure the dispensed mass, although the flow rate and bridging may affect the consistency. |
| Portability | ++ | The gravity gate mechanism has smaller components than a motorised auger, and could be light. |
| Dust Control | + | Enclosure of hopper reduces dust, but the flow opening may let some dust out. |
| Ease of Prototyping | ++ | The hopper, gate actuator, load cell and microcontroller could be assembled with relative ease. |
| Use of Standard Parts | ++ | Common actuators, fasteners, hinges, sheet metal and electronics could be used. |
| Cost Effectiveness | ++ | Fewer mechanisms than in design 1, reducing the fabrication and maintenance costs. |
| Wireless Operation | + | Wireless operation is relatively simple, but stopping at the target mass may require precision gate control. |
### Design 3: Basic hopper (datum)
Design 3 is a reference point for the comparison, and does not have load measuring, motorised gate or wireless control.
| Objective | Score | Justification |
|:---|:---:|:---|
| Safety | 0 | Establishes the reference point for the comparison. |
| Dispensing Accuracy | 0 | Establishes the reference point for the comparison. |
| Portability | 0 | Establishes the reference point for the comparison. |
| Dust Control | 0 | Establishes the reference point for the comparison. |
| Ease of Prototyping | 0 | Establishes the reference point for the comparison. |
| Use of Standard Parts | 0 | Establishes the reference point for the comparison. |
| Cost Effectiveness | 0 | Establishes the reference point for the comparison. |
| Wireless Operation | 0 | Establishes the reference point for the comparison. |
### Design 4: Vacuum or pneumatic transfer system
| Objective | Score | Justification |
|:---|:---:|:---|
| Safety | - | Higher operating pressure or suction creates additional safety concerns, requiring additional protection. |
| Dispensing Accuracy | + | Controlled transfer of cement allows accurate dispensing, but requires additional measurement or metering mechanism. |
| Dispensing Accuracy | + | Controlled transfer of cement allows accurate dispensing, but requires additional measurement or metering mechanism. |
| Portability | - | The additional equipment needed for vacuum or pressure systems adds bulk and weight. |
| Dust Control | ++ | Encapsulation of the transfer reduces the amount of dust dispersed into the air. |
| Ease of Prototyping | - | Additional considerations for airflow, enclosures, valves and filtration add to the complexity. |
| Use of Standard Parts | - | Encapsulation and valves may require additional parts, although blowers or vacuum pumps are generally available. |
| Cost Effectiveness | -- | Extra equipment and maintenance increase the cost significantly. |
| Wireless Operation | + | Electronic systems can be controlled remotely, but do not reduce complexity of transfer mechanism. |
## 5.2 Selected Design
Recommended concept: Design 1 — Mobile auger-based cement dispenser with load-cell feedback and wireless control.
Design 1 has the best provisional weighted score of 77. It provides the combination of controlled dispensing, quantity measurement, portability and wireless operation.












### Justification for the choice
1. Dispensing Accuracy: The use of a load cell in design 1 allows measuring of the dispensed quantity, rather than relying on visual estimation.
2. Controlled Flow: An auger allows regulation of the material flow and reduction of dust compared to a gravity gate.
3. Reduced Dust: An enclosed hopper and auger minimises the dispersion of cement dust.
4. Portability: A wheeled platform allows transport of the hopper to the desired location.
5. Wireless Operation: The dispensing unit can be controlled remotely, including the selection of the dispensed quantity.
6. Expansion Potential: Additional features, such as battery status indication, low-cement warnings and dispensing history tracking, can be added in the future. This design can be refined to provide more functions.
### Additional considerations
- The hopper and auger need to be wear-resistant and not absorb moisture.
- The hopper geometry should reduce the risk of clogging.
- The load cell needs to be calibrated and protected from vibrations.
- The controller needs to compensate for inertia of the auger motor.
- Moving parts should be enclosed, and an emergency stop provided.
- The electronics need to be protected from dust and accidental contact.
- The prototype needs to be tested for accuracy, stability, battery performance and cost.
Prototype recommendation: Use a small wheeled platform, covered hopper, low-voltage geared motor, auger, load cell, microcontroller, motor driver, battery and wireless link. Test the dispensing mechanism on a stand before adding the wheeled platform.
## 5.3 Product Architecture
Product architecture deals with allocation of the product’s functions to physical components.
### 5.3.1 Main Modules
| Module | Main Components | Primary Function |
|:---|:---|:---|
| Mobile Platform | Wheels, frame, chassis and drive motors | Transport the machine and cement |
| Cement Storage | Covered hopper, lid, seals and outlet | Store cement and reduce dust emission |
| Metering Mechanism | Auger, housing, bearings and geared motor | Transfer cement to the outlet |
| Quantity Measurement | Load cell, mounting plate and amplifier | Measure the mass of dispensed cement |
| Control System | Microcontroller, motor drivers and software | Control movement and dispensing mechanism |
| Wireless Interface | Bluetooth/WiFi module and operator interface | Receive input and provide operational feedback |
| Power System | Rechargeable battery, regulators, switches and wiring | Distribute power to the subsystems |
| Safety System | Emergency stop, guards, seals and protection | Reduce the risks to the operator and equipment |
The final configuration depends on the measurement method: does the load cell measure the dispensed cement, or the mass of cement in the hopper? The measurement system needs to differentiate between the mass of cement dispensed and the mass of cement in the hopper.
### 5.3.2 Architecture Description
The mobile platform carries the hopper, metering mechanism and power supply. The hopper holds dry cement and feeds the metering mechanism. The motorised auger transports cement to the outlet, while the load cell measures the dispensed quantity. The control system receives operator input and regulates the motor. The power system distributes the power to the motors and electronics. The safety system protects the operator and equipment.
## 5.4 Function Clustering



# Cement-Dispensing Mobile Prototype

## Overview

A small autonomous (or semi-autonomous) cart that carries cement in a hopper and meters it out through a rotary vane gate while driving along a path.

## Components List

| No. | Component |
|-----|-----------|
| 1 | Hopper lid |
| 2 | Cement bed |
| 3 | Central wheel / rotor |
| 4 | Rotary vane gate (with gearmotor vane drive) |
| 5 | Straight chute |
| 6 | Arduino + motor driver (controller) |
| 7 | Power bank |
| 8 | IR obstacle sensor |
| 9 | Chain / belt drive |
| 10 | DC drive motor |
| 11 | Rear drive wheel |
| 12 | Front caster |
| 13 | PVC / acrylic chassis |

## Mechanisms and Where They Are Used

| No. | Mechanism | Location in Prototype | Function |
|-----|-----------|-----------------------|----------|
| 1 | Gravity feed (hopper) | Hopper (1) and cement bed (2) | Tapered funnel lets cement flow to the outlet by gravity. |
| 2 | Rotary vane (star-wheel) metering | Central rotor (3) inside vane gate (4) | Each pocket holds a fixed volume of cement, releasing it in measured doses. Acts as an air-lock/gate that stops flow when stationary. |
| 3 | Gearmotor drive (speed reduction) | Vane drive motor beside the rotor | Reduces speed and increases torque so the vane wheel turns slowly and strongly against the cement load. |
| 4 | Direct shaft coupling | Shaft between gearmotor and rotor (3) | Transfers rotation straight to the vane wheel. |
| 5 | Gravity discharge chute | Straight chute (5) below the rotor | Guides metered cement to the ground in a straight, controlled stream. |
| 6 | Belt / chain drive | Between DC drive motor (10) and rear drive wheel (11) via (9) | Transmits power, allows speed/torque reduction, and absorbs shock (belt). |
| 7 | Wheeled locomotion (rear drive + front caster) | Rear drive wheel (11), front caster (12) | Rear wheel propels the cart; swiveling caster supports the front and allows turning. |
| 8 | Electronic control (microcontroller + driver) | Controller (6) | Reads the sensor, switches drive and vane motors on/off, and sets speed. |
| 9 | Sensor-based obstacle detection | IR obstacle sensor (8) at the front | Detects objects ahead and signals the controller to stop or avoid; prevents dispensing in the wrong place. |
| 10 | Portable DC power supply | Power bank (7) | Powers the electronics and motors. |
| 11 | Structural frame | PVC / acrylic chassis (13) | Light, rigid base holding hopper, motors, electronics and wheels. |

## Working Sequence

1. Cement is loaded into the hopper (1, 2) and the lid is closed.
2. The power bank (7) energizes the controller (6).
3. The controller runs the DC drive motor (10); the belt/chain drive (9) turns the rear wheel (11), moving the cart on the rear wheel and front caster (12).
4. The gearmotor turns the rotary vane gate (3, 4), metering cement into the straight chute (5) and onto the ground.
5. If the IR sensor (8) detects an obstacle, the controller stops the drive motor and/or the vane motor.

Function clustering groups functions into clusters that define modules for construction, testing, maintenance and development.
| Function Cluster | Functions | Components Involved |
|:---|:---|:---|
| Mobility | Move, steer and stop the bot | Chassis, wheels, drive motors and motor drivers |
| Storage | Store cement and protect it from moisture | Hopper, lid, seals and supporting frame |
| Material Flow | Transfer cement to the outlet | Auger, housing, bearings and geared motor |
| Quantity Measurement | Measure delivered mass and compare it with the target | Load cell, amplifier and controller |
| Wireless Control | Receive commands and transmit operating status | Wireless module and operator interface |
| Feedback Control | Regulate dispensing based on measured mass | Microcontroller, software and motor driver |
| Energy Management | Store, regulate and distribute power | Battery, regulators, switches and wiring |
| Safety and Dust Management | Reduce exposure and protect moving and electrical components | Covers, seals, guards, emergency stop and suitable filtration |
### Description of Clusters
1. Mobility: Moving the bot from place to place, and controlling its orientation and speed.
2. Storage: Holding cement in a dry hopper and reducing the exposure of cement and equipment to the environment.
3. Material flow: Feeding cement from the hopper to the auger, and further to the outlet.
4. Quantity measurement: Using a load cell to measure the dispensed quantity.
5. Wireless control: Receiving operator commands via Bluetooth or WiFi and transmitting the status information.
6. Feedback control: Processing the measurement information and regulating the dispensing motor to reach the target quantity.
7. Energy management: Allocating the power from the battery to the motors and electronics.
8. Safety and dust management: Preventing exposure to cement dust and protecting the moving parts and electronics from the environment.
## 5.5 Interaction Between Subsystems
The dispense bot comprises four subsystems: material, data, spatial and energy. Each subsystem contains multiple components, and the four subsystems interact in a complex manner. In general, the subsystems exist to perform a specific set of functions, but these functions are achieved through the interaction between components. The interactions are described below.
### 5.5.1 Subsystem Table
| Subsystem | Inputs | Outputs | Main Components |
|:---|:---|:---|:---|
| Material | Dry cement, mechanical loads and motion | Stored, transported and dispensed cement | Hopper, auger, outlet, chassis and wheels |
| Data | Wireless commands, load-cell signals and motor feedback | Motor commands, measured mass, alerts and status | Controller, wireless module, load cell and software |
| Spatial | Position, dimensions, clearances and worksite conditions | Machine placement, alignment and collision avoidance | Chassis, hopper, wheels, auger and mounting structure |
| Energy | Battery energy and operator power commands | Mechanical movement, cement feeding and electronic operation | Battery, motors, motor drivers and power regulators |
### 5.5.2 Interaction Table
| Subsystem Interaction | Type of Interaction | Description | Design Consideration |
|:---|:---|:---|:---|
| Material ↔ Data | Measurement and feedback | The load cell measures cement mass, and the controller uses this measurement to regulate the auger. | Calibrate the load cell and compensate for vibration and material falling after shutdown. |
| Material ↔ Spatial | Physical layout and movement | The hopper, auger and chassis must fit within a compact workspace while being accessible. | Prevent tipping, blockages and interference between wheels and dispensing outlet. |
| Material ↔ Energy | Mechanical energy conversion | The auger motor converts electrical energy into rotation to move cement, while the drive motors move the loaded bot. | Select motors with sufficient torque for the expected cement load and material resistance. |
| Data ↔ Energy | Power and electrical signals | The controller, wireless module, load-cell amplifier and sensors require regulated power. | Prevent motor electrical noise and voltage drops from disrupting measurements or communication. |
| Data ↔ Spatial | Position and operating information | The controller uses the bot position and operating state to manage dispensing and movement. | Permit dispensing only when the bot is positioned correctly and, if required, not moving. |
| Spatial ↔ Energy | Movement resistance and power demand | The material load, terrain, wheel size and chassis geometry defines the power needs for movement. | Keep the centre of mass low, and ensure the battery power is sufficient for the expected operations. |
