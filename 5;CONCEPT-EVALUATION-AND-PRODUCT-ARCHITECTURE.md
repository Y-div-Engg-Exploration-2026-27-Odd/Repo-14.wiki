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

### Design | Dimensions | Components | Circuit | Working Principle

An autonomous cement dispensing robot designed to reduce manual labour in cement transportation and dispensing at construction sites. The prototype integrates a rear-wheel two-wheel-drive mechanism, cement storage hopper, screw agitator, stepper motor-operated dispensing gate, and IR-based obstacle detection system.

---

##  1. Project Overview

The Autonomous Cement Dispenser is a compact, battery-powered mobile robot designed to transport dry cement and dispense it at the required location with minimal human intervention.

The system uses two DC motors to drive the rear wheels, while the front wheels provide passive support. A screw agitator transfers cement from the hopper towards the dispensing outlet, and a stepper motor controls the opening and closing of the dispensing gate.

An Arduino UNO acts as the main controller and coordinates the movement, material feeding, dispensing, and obstacle detection mechanisms.

### Main Features

- Rear-wheel two-wheel-drive mechanism.
- Two DC motors for robot movement.
- Approximately 10-litre cement storage hopper.
- Screw agitator for continuous cement feeding.
- Stepper motor-operated dispensing gate.
- IR-based obstacle detection.
- Arduino UNO-based control system.
- 12 V rechargeable battery supply.
- 5 V buck converter for voltage regulation.
- Lightweight acrylic sheet chassis.
- Compact and modular construction.

---

## 2. Problem Statement

There is a need for a compact, low-cost, mobile cement dispensing system that can transport dry cement to the required construction location and dispense it with minimal manual handling, reducing workers' exposure to cement dust and physical strain.

The prototype is designed within approximate dimensions of **480 × 380 × 360 mm**, including wheels, with a main chassis size of **400 × 300 mm** and a cement hopper capacity of approximately **10 litres (0.35 ft³)**.

The system uses a rear-wheel two-wheel-drive arrangement powered by two DC motors and operates using a 12 V battery. A screw agitator driven by a 12 V geared DC motor moves cement towards the dispensing outlet and helps prevent material blockage.

A stepper motor-operated gate controls the cement discharge through an approximately 50 × 50 mm opening. An Arduino UNO coordinates the operation of the motors and dispensing mechanism, while an IR sensor detects obstacles and initiates the programmed safety response.

The complete prototype uses an acrylic sheet frame and commonly available electronic components to achieve a compact, affordable, and easy-to-maintain design.

The main objective is to integrate cement storage, transportation, material feeding, controlled dispensing, and obstacle detection into a single mobile prototype.

---

##  3. Basic Survey and Requirements

### 3.1 Basic Survey

**Existing Solutions**

- Manual cement handling: Requires workers to carry, scoop, and pour cement manually, creating dust and physical strain.
- Traditional cement transportation: Uses wheelbarrows and manual labour, requiring continuous human effort.
- Large cement dispensing machines: Expensive, bulky, and unsuitable for small construction requirements.
- Gravity-based dispensers: Allow cement to flow but provide limited control over material discharge.
- Screw conveyor systems: Help move cement and prevent clogging but are generally used in fixed installations.

**Gap:**

There is a need for a compact, low-cost, mobile cement dispenser that combines cement storage, transportation, obstacle detection, and automatic dispensing in a single system.

### 3.2 Basic Requirements

**Functional Requirements**

- Move around the construction area using a rear-wheel two-wheel-drive mechanism.
- Transport dry cement from one location to another.
- Store cement securely inside a hopper.
- Prevent cement from spilling during movement.
- Move cement towards the outlet using a screw agitator.
- Dispense cement through an automatically controlled gate.
- Control the dispensing gate using a stepper motor.
- Detect obstacles using an IR sensor.
- Prevent dispensing when an obstacle is detected.
- Control the complete operation using an Arduino-based system.
- Supply power to the motors and electronic components using a battery.

**Constraints**

- Compact design suitable for small construction areas.
- Hopper capacity of approximately 10 litres.
- Two-wheel drive using two DC motors.
- Operate using a 12 V battery.
- Use a buck converter to provide regulated 5 V power.
- Low-cost design using easily available components.
- Suitable for handling dry cement only.
- Electronics should be protected from cement dust.
- Simple construction, operation, and maintenance.

**Safety Requirements**

- Detect obstacles during robot movement.
- Prevent cement dispensing when an obstacle is detected.
- Ensure stable movement while carrying cement.
- Secure the hopper to avoid material spillage.
- Protect electrical connections from cement dust.
- Clean the hopper and screw agitator regularly.
- Inspect wheels, motors, and dispensing mechanisms periodically.

---

##  4. Identifying Clients' Objectives

1. Reduce workers' exposure to cement dust.
2. Reduce manual effort in carrying and handling cement.
3. Transport cement to the required construction location.
4. Provide a stable and mobile wheel-drive system.
5. Store cement safely inside a hopper.
6. Prevent cement from spilling during transportation.
7. Make the robot compact and easy to operate.
8. Ensure smooth movement on construction surfaces.
9. Automatically move cement towards the dispensing outlet.
10. Prevent cement from getting stuck inside the hopper.
11. Dispense cement through an automatic gate mechanism.
12. Control the flow of cement during dispensing.
13. Detect obstacles in the robot's path.
14. Prevent dispensing when an obstacle is detected.
15. Automate movement and dispensing using a microcontroller.
16. Provide a reliable power supply for motors and electronic components.
17. Reduce human involvement in cement transportation and dispensing.
18. Develop a low-cost, efficient, and easy-to-maintain prototype.

---

##  5. Prototype Dimensions and Specifications

### 5.1 Main Prototype Dimensions

| Parameter | Specification |
|---|---|
| Main chassis length | 400 mm |
| Main chassis width | 300 mm |
| Main assembly height | 360 mm |
| Overall length (with wheels) | 480 mm |
| Overall width (with wheels) | 380 mm |
| Overall height | 360 mm |
| Frame height | 80 mm |
| Main prototype volume | 1.525 ft³ (approx.) |
| Hopper capacity | 10 litres |
| Hopper volume | 0.35 ft³ |

### 5.2 Mechanical Specifications

| Parameter | Specification |
|---|---|
| Drive arrangement | Rear-wheel 2WD |
| Number of drive motors | 2 DC motors |
| Front wheels | Passive support wheels |
| Frame material | Acrylic sheet |
| Hopper type | Covered tapered hopper |
| Screw diameter | 25 mm |
| Screw pitch | 25 mm |
| Screw motor | 12 V DC geared motor |
| Dispensing gate | Stepper motor-operated |
| Gate opening | 50 × 50 mm |

---

##  6. Product Architecture

Product architecture refers to the arrangement of a product into different physical modules, where each module performs a specific function.

### 6.1 Main Product Modules

| Module | Main Components | Primary Function |
|---|---|---|
| Mobile Platform | Acrylic frame, wheels, DC motors | Moves the dispenser and carries cement |
| Cement Storage | Hopper and lid | Stores dry cement |
| Material Feeding | Screw agitator and geared motor | Transfers cement towards the outlet |
| Dispensing Mechanism | Dispensing gate and stepper motor | Controls cement discharge |
| Obstacle Detection | IR sensor | Detects obstacles |
| Control System | Arduino UNO and L298N drivers | Controls movement and dispensing |
| Power System | 12 V battery and buck converter | Supplies and regulates electrical power |
| Structural System | Acrylic sheet and mounting supports | Supports the complete assembly |

### 6.2 Architecture Description

The mobile platform forms the base of the cement dispenser and supports the hopper, motors, battery, and electronic components.

The rear-wheel drive arrangement uses two DC motors to provide movement, while the front wheels provide passive support.

The cement storage module consists of a covered hopper that stores approximately 10 litres of dry cement.

Cement moves towards the outlet through a screw agitator driven by a 12 V geared DC motor.

The dispensing mechanism consists of a gate operated by a stepper motor. The gate controls the opening and closing of the cement outlet.

The Arduino UNO acts as the main controller and coordinates the wheel motors, screw agitator, dispensing mechanism, and IR sensor.

The power system consists of a 12 V battery and a buck converter that provides regulated 5 V power to compatible electronic components.

The complete assembly is supported by an acrylic sheet frame.

---

## 7. Function Clustering

Function clustering groups similar functions and associated components into separate modules.

### 7.1 Function Cluster Table

| Function Cluster | Functions | Components |
|---|---|---|
| Mobility | Move, turn, and transport the robot | Chassis, wheels, two DC motors |
| Storage | Store cement and protect it from external exposure | Hopper and lid |
| Material Flow | Move cement towards the outlet | Screw agitator and geared motor |
| Dispensing | Control cement discharge | Dispensing gate and stepper motor |
| Obstacle Detection | Detect objects in the robot's path | IR sensor |
| Control | Process sensor inputs and control mechanisms | Arduino UNO and motor drivers |
| Power Management | Supply and regulate electrical power | Battery and buck converter |
| Structural Support | Support mechanical and electrical components | Acrylic sheet frame |

### 7.2 Function Cluster Descriptions

**1. Mobility**

Moves the cement dispenser using two rear-wheel drive motors. The front wheels provide passive support and stability.

**2. Storage**

Stores dry cement inside a covered hopper and reduces exposure to external conditions.

**3. Material Flow**

Transfers cement from the hopper towards the dispensing outlet using a rotating screw agitator.

**4. Dispensing**

Controls the release of cement through a gate operated by a stepper motor.

**5. Obstacle Detection**

Detects nearby obstacles using an IR sensor and sends signals to the Arduino controller.

**6. Control**

Processes sensor inputs and controls the movement motors, screw agitator, and dispensing gate.

**7. Power Management**

Distributes electrical power from the battery and provides regulated voltage through the buck converter.

**8. Structural Support**

Holds the mechanical and electrical components together using an acrylic sheet frame.

---

##  8. Interaction Between Subsystems

The cement dispenser consists of four major interacting subsystems:

1. Material Subsystem
2. Data Subsystem
3. Spatial Subsystem
4. Energy Subsystem

### 8.1 Subsystem Table

| Subsystem | Inputs | Outputs | Main Components |
|---|---|---|---|
| Material | Dry cement and mechanical movement | Stored, transported, and dispensed cement | Hopper, screw agitator, outlet and gate |
| Data | Sensor signals and control inputs | Motor commands and operating actions | Arduino UNO, IR sensor and motor drivers |
| Spatial | Chassis dimensions, wheel arrangement and surroundings | Robot movement and obstacle response | Acrylic frame, wheels and motors |
| Energy | 12 V battery supply | Electrical power for movement, feeding and control | Battery, motors, drivers and buck converter |

### 8.2 Subsystem Interaction Table

| Subsystem Interaction | Type | Description |
|---|---|---|
| Material ↔ Data | Control and operation | Arduino controls the screw agitator and dispensing gate |
| Material ↔ Spatial | Physical arrangement | Hopper, screw, and outlet are mounted on the chassis |
| Material ↔ Energy | Mechanical energy conversion | Geared motor rotates the screw agitator |
| Data ↔ Energy | Power and signals | Controller and sensors receive regulated power |
| Data ↔ Spatial | Obstacle detection | IR sensor detects obstacles and sends signals to the controller |
| Spatial ↔ Energy | Movement and power | Rear drive motors convert electrical energy into mechanical movement |

### 8.3 Detailed Subsystem Interactions

#### 1. Material Subsystem

The material subsystem is responsible for storing, moving, and dispensing dry cement.

Cement is stored inside the hopper. Due to the tapered hopper arrangement, cement moves towards the lower outlet.

The screw agitator transfers cement towards the dispensing mechanism.

The dispensing gate controls the release of cement through the outlet.

#### 2. Data Subsystem

The data subsystem consists of the Arduino UNO, IR sensor, and motor drivers.

The Arduino UNO acts as the main controller and processes the input received from the IR sensor.

Based on the operating conditions, it controls the two rear-wheel drive motors, screw agitator motor, and stepper motor-operated dispensing gate.

When an obstacle is detected, the controller performs the programmed obstacle-response action and prevents unsafe dispensing.

#### 3. Spatial Subsystem

The spatial subsystem defines the physical arrangement and movement of the prototype.

The acrylic sheet chassis supports the hopper, battery, motors, and electronic enclosure.

Two DC motors are mounted to drive the rear wheels, while the front wheels provide passive support.

The hopper is positioned above the screw agitator and dispensing mechanism to allow cement to move towards the outlet.

#### 4. Energy Subsystem

The energy subsystem supplies electrical power to the complete prototype.

A 12 V battery acts as the main power source.

The battery supplies power to the DC drive motors, geared DC motor, and motor driver circuits according to their electrical requirements.

A buck converter reduces the 12 V supply to regulated 5 V for the Arduino UNO and other compatible components.

The stepper motor receives power through a compatible stepper motor driver.

---

## 9. Component List and Specifications

| No. | Component | Quantity | Function |
|---|---|---:|---|
| 1 | DC geared motor (wheel drive) | 2 | Drives the rear wheels |
| 2 | DC geared motor (agitator) | 1 | Operates the screw agitator |
| 3 | L298N motor driver | 2 | Controls the DC motors |
| 4 | Stepper motor | 1 | Operates the dispensing gate |
| 5 | Stepper motor driver | 1 | Controls the stepper motor |
| 6 | IR sensor | 1 | Detects obstacles |
| 7 | Arduino UNO | 1 | Main controller |
| 8 | 12 V battery | 1 | Main power supply |
| 9 | Buck converter | 1 | Converts 12 V to 5 V |
| 10 | Acrylic sheet | As required | Chassis and structural support |
| 11 | Wheels | 4 | Two driven rear wheels and two passive front wheels |
| 12 | Cement hopper with lid | 1 | Stores cement |
| 13 | Screw agitator | 1 | Transfers cement towards the outlet |
| 14 | Dispensing gate | 1 | Controls cement discharge |
| 15 | Electronic enclosure | 1 | Protects control electronics |

---

##  10. Electrical System and Connections

The electrical system consists of the Arduino UNO, two L298N motor drivers, IR sensor, stepper motor driver, battery, and buck converter.

### 10.1 Proposed Arduino Pin Connections

| Module | Arduino UNO Pin |
|---|---|
| IR Sensor OUT | D2 |
| Wheel Driver IN1 | D7 |
| Wheel Driver IN2 | D8 |
| Wheel Driver IN3 | D10 |
| Wheel Driver IN4 | D11 |
| Wheel Driver ENA | D5 (PWM) |
| Wheel Driver ENB | D6 (PWM) |
| Stepper Driver STEP | D3 |
| Stepper Driver DIR | D4 |
| Stepper Driver ENABLE | D12 (optional) |
| Screw Driver IN1 | A0 |
| Screw Driver IN2 | A1 |
| Screw Driver ENA | D9 (PWM) |

**Note:** The stepper driver connections above are a proposed STEP/DIR arrangement suitable for drivers such as A4988 or DRV8825. Verify the actual driver before wiring. A compatible external supply and common signal ground are required. The screw driver must have a compatible motor supply.

### 10.2 Power Distribution

- The 12 V battery supplies the main power.
- The L298N drivers receive the required motor supply.
- The buck converter converts 12 V to regulated 5 V.
- The Arduino UNO and compatible sensors receive regulated 5 V.
- The stepper motor receives power through its dedicated driver.
- All controller and driver signal grounds must be connected appropriately.

---

## 11. Working Principle

The Autonomous Cement Dispenser operates by combining mobile transportation, screw-based cement feeding, controlled dispensing, and obstacle detection.

### Working Sequence

1. **Cement Loading:** Dry cement is filled into the hopper, and the lid is closed.
2. **Power Supply:** The 12 V battery supplies electrical power to the prototype.
3. **Controller Initialization:** Arduino UNO initializes the motor drivers and IR sensor.
4. **Robot Movement:** Two DC motors drive the rear wheels while the front wheels provide passive support.
5. **Screw Agitation:** The 12 V geared DC motor rotates the screw agitator and moves cement towards the dispensing outlet.
6. **Obstacle Detection:** The front-mounted IR sensor checks for nearby obstacles.
7. **Gate Operation:** When dispensing is permitted, the stepper motor operates the dispensing gate.
8. **Cement Discharge:** Cement passes through the dispensing outlet.
9. **Gate Closure:** The stepper motor closes the gate when dispensing is stopped or an obstacle is detected.
10. **Operation Completion:** The system remains ready for the next movement or dispensing operation.

---

##  12. Overall Prototype Specifications

| Parameter | Specification |
|---|---|
| Prototype Name | Autonomous Cement Dispenser |
| Robot Type | Mobile Cement Dispenser |
| Drive Arrangement | Rear-wheel 2WD |
| Drive Motors | 2 DC motors |
| Front Wheels | Passive support |
| Frame Material | Acrylic sheet |
| Chassis Dimensions | 400 × 300 mm |
| Main Assembly Dimensions | 400 × 300 × 360 mm |
| Overall Dimensions | 480 × 380 × 360 mm |
| Hopper Capacity | Approximately 10 litres |
| Hopper Volume | Approximately 0.35 ft³ |
| Screw Diameter | 25 mm |
| Screw Pitch | 25 mm |
| Screw Motor | 12 V DC geared motor |
| Gate Opening | Approximately 50 × 50 mm |
| Gate Actuator | Stepper motor |
| Controller | Arduino UNO |
| Motor Driver | L298N |
| Obstacle Sensor | IR sensor |
| Main Power | 12 V battery |
| Regulated Power | 5 V buck converter |

---

##  13. Safety and Design Considerations

- The acrylic frame must support the complete assembly without excessive bending.
- The hopper must be securely mounted to prevent material spillage.
- The screw agitator should be properly aligned with the dispensing outlet.
- The stepper motor must provide sufficient torque for gate operation.
- The IR sensor should be positioned to detect obstacles in front of the robot.
- The electronic enclosure should protect circuits from cement dust.
- Electrical connections must be insulated and secured.
- Motor drivers must be protected against overheating.
- The battery must be operated within its rated voltage and current limits.
- The hopper and screw agitator should be cleaned regularly to prevent cement accumulation.

---

##  14. Design Limitations

The current prototype is designed for small-scale dry cement transportation and dispensing.

The following features are not included in the present design:

- GPS-based navigation.
- Fully autonomous path planning.
- Wireless Bluetooth or Wi-Fi operation.
- Load-cell-based cement quantity measurement.
- Automatic target-weight dispensing.
- Wet concrete handling or cement mixing.
- Heavy industrial cement transportation.
- Verified dispensing accuracy or calibrated mass measurement.

The IR sensor provides obstacle detection, but the robot does not perform autonomous route planning.

The stepper motor controls the dispensing gate, but the quantity of cement discharged is not measured by a load cell.

---

##  15. Future Scope

The prototype can be improved in future versions by integrating:

1. Wireless Bluetooth or Wi-Fi control.
2. Ultrasonic sensors for improved obstacle detection.
3. Load-cell-based cement quantity measurement.
4. LCD or OLED display for operating information.
5. Battery-level monitoring.
6. Emergency-stop functionality.
7. Improved dust-resistant enclosure.
8. Automatic dispensing quantity control.
9. Improved screw agitator design for better material flow.
10. Advanced autonomous navigation.

These features are proposed improvements and are not part of the current prototype.

---

## 16. Conclusion

The Autonomous Cement Dispenser Prototype demonstrates the integration of mechanical, electrical, and embedded control systems into a single mobile cement dispensing unit.

The prototype combines a rear-wheel two-wheel-drive mechanism, a covered cement hopper, a screw agitator, a stepper motor-operated dispensing gate, and an IR-based obstacle detection system.

The Arduino UNO coordinates the different operations, while the 12 V battery and buck converter provide electrical power to the system.

The use of an acrylic sheet frame and commonly available components makes the design suitable for a low-cost educational engineering prototype.

The project aims to reduce manual cement handling, minimize workers' exposure to cement dust, and improve convenience in small-scale construction applications.

---

## 17. Project Information

| Field | Details |
|---|---|
| Project Name | Autonomous Cement Dispenser Prototype |
| Domain | Robotics and Embedded Systems |
| Controller | Arduino UNO |
| Programming Platform | Arduino IDE |
| Drive System | Rear-wheel 2WD |
| Material Handling | Screw Agitator |
| Dispensing Mechanism | Stepper Motor-operated Gate |
| Obstacle Detection | IR Sensor |
| Frame Material | Acrylic Sheet |
| Power Supply | 12 V Battery |

**Project Category:** Academic Engineering Prototype

**Application:** Small-scale construction and cement handling

**Project Status:** Prototype Design and Development
