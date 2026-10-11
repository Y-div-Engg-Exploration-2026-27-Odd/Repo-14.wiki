# Activity — Components, Working Principle & References

## 1. INTRODUCTION

# CEMENT DISPENSER BOT

<!-- Insert your finalised concept sketch here: drag and drop the image into the wiki editor -->

### Cement Dispenser Bot

The Cement Dispenser Bot is a compact, remotely operated mobile rover designed to carry dry cement to a work location and dispense a controlled, measurable quantity with minimal manual handling. On small and medium construction sites, cement is still carried, scooped and poured by hand and the quantity is judged by eye. This exposes workers to cement dust and alkaline wet cement, adds physical strain, and gives batches of inconsistent strength. The bot integrates **storage, transport, controlled dispensing, quantity measurement and wireless operation** in one low-cost unit so that the operator can stay clear of the dust while the amount delivered is accurate and repeatable.

This page focuses on gathering and analysing pertinent information related to mobile construction automation, including the working principle of each sub-system, the components required, structural and safety considerations, and the design choices made in the morphological chart. By analysing these parameters, developers gain practical knowledge of hopper flow, screw/rotary/gate metering, load-cell weighing, motor control and wireless sensing for a small-scale prototype.

**Concepts considered (from the morphological chart and concept sketches)**

| Concept | Approach | Key mechanisms |
|---|---|---|
| Concept 1 | Precision 4-wheel drive | Hopper, screw conveyor, servo gate, adjustable nozzle, load cell, ESP32, ultrasonic sensor, Li-ion pack, aluminium frame |
| Concept 2 | Low-cost 2-wheel drive | Hopper, rotary vane gate, straight chute, timer-based dosing, Arduino UNO, IR sensor, power bank, PVC frame |
| Concept 3 | Tracked heavy-duty | Cylindrical bin with cone, solenoid-operated sliding gate, flexible hose, LiDAR, Raspberry Pi, lead-acid battery, mild-steel hull |
| Concept 4 | Manual push cart with automatic dosing | Container, stepper-driven lead-screw gate, wide outlet, load cell, ESP32, power bank, PVC/aluminium frame |

---

## 2. INFORMATION COLLECTED BY VARIOUS RESOURCES

| Sl. No | Component | Type | Working Principle / Construction / Interaction | Reference / Source |
|---|---|---|---|---|
| 1 | Dry Portland cement (dispensed material) | Material – Dispensed Medium | Fine powder with a loose bulk density of about 1,440 kg/m³, so a 50 kg bag occupies about 0.035 m³ (about 35 L). A 2 to 5 kg prototype payload is therefore only about 1.4 to 3.5 L. Wet cement is alkaline and abrasive and causes dermatitis and burns; dust irritates the eyes, nose and throat. Exposure limits are set for total dust and respirable dust (figures differ by source and year, so verify the current regulation before quoting). This is why the bot dispenses at a distance and why the material must be kept dry. | [cdc.gov/niosh](https://archive.cdc.gov/www_cdc_gov/niosh/pel88/65997-15.html), [weeklysafety.com](https://weeklysafety.com/blog/health-hazards-working-with-cement), [bricknbolt.com](https://www.bricknbolt.com/blogs-and-articles/construction-guide/1-bag-cement-volume) |
| 2 | Hopper / storage bin (funnel-shaped, cylindrical bin with cone, or open container) | Mechanical – Storage | Gravity-fed storage that narrows to an outlet. Cohesive powders can form an arch (bridge) across the outlet or a stable rat-hole in the bed, stopping flow. The outlet must be larger than the critical arching dimension, and steeper, smoother walls promote "mass flow" where the whole bed moves. Industrial rules of thumb are for large silos, so the prototype hopper outlet and wall angle must be validated by testing with real cement. | [chemengonline.com](https://www.chemengonline.com/hopper-design-principles), [chemengonline.com (arching)](https://www.chemengonline.com/facts-fingertips-hopper-outlet-geometry-arching/), [jenike.com](https://jenike.com/?p=174), [bulkinside.com](https://bulkinside.com/bulk-solids-handling/storage-transportation/) |
| 3 | Screw conveyor (shaft, helical flights, trough, end bearings, coupling) – Concept 1 | Mechanical – Dispensing | A helical screw rotates inside a trough or tube and pushes the powder forward along its axis to the outlet. Output per revolution is roughly the swept volume of one pitch times the fill factor times the bulk density, so the delivered quantity is proportional to screw turns. Needs bearings at the ends and a close-fitting trough; flights wear faster with abrasive materials. | [vaia.com](https://vaia.com/en-us/explanations/engineering/chemical-engineering/screw-conveyors), [rcet.org.in](https://www.rcet.org.in/uploads/academics/regulation2021/rohini_56316239008.pdf), [processingmagazine.com](https://digital.processingmagazine.com/processing-september-2023/page-24) |
| 4 | Rotary vane gate (rotary valve) – Concept 2 | Mechanical – Dispensing | A vaned rotor turns inside a housing. Material from the hopper fills the pockets between the vanes at the top and drops out at the bottom as the rotor turns. It meters by volume: throughput = pocket volume × number of vanes × rotor speed × fill efficiency. Fill efficiency falls if the rotor is run too fast, so the dose is set by running time and calibrated by test dispensing. | [firgelliauto.com](https://www.firgelliauto.com/blogs/mechanisms/rotary-valve), [patents.google.com (US6237816)](https://patents.google.com/patent/US6237816), [processingmagazine.com](https://digital.processingmagazine.com/processing-september-2023/page-24) |
| 5 | Sliding gate plate, push-pull solenoid and return spring – Concept 3 | Mechanical / Electromechanical – Flow Control | A plate slides across the hopper throat. A push-pull solenoid (coil, iron plunger, return spring) pulls the plate open when energised and the spring closes it when power is removed. The coil must be switched through a transistor or MOSFET with a flyback diode, because it draws far more current than a microcontroller pin can supply and produces a voltage spike when switched off. Do not keep it energised continuously, as the coil overheats. | [zbotic.in](https://zbotic.in/solenoid-guide-door-locks-valves-and-automation-projects/), [littlebirdelectronics.com.au](https://littlebirdelectronics.com.au/collections/solenoids/products/small-push-pull-solenoid), [ti.com](https://ti.com/document-viewer/ja-jp/lit/html/slvae59) |
| 6 | NEMA 17 stepper motor with lead screw and travelling nut – Concept 4 | Mechanical / Electromechanical – Flow Control | The stepper turns a threaded rod; the nut, prevented from rotating, travels along the rod and moves the gate. For a TR8×8 lead screw the nut moves 8 mm per revolution, which is 0.04 mm per full step (200 steps per revolution), so the gate opening can be set very precisely. It is open-loop, and the nut is not spring-loaded so reversing direction causes some backlash. Drive it from a stepper driver module. | [pololu.com (stepper with lead screw)](https://pololu.com/product/2689), [pololu.com (travelling nut)](https://pololu.com/product/2688), [ece.gatech.edu (L298N datasheet)](https://ece4873y202008.ece.gatech.edu/sd20f27/L298N-Datasheet.pdf) |
| 7 | MG996R high-torque servo motor and linkage – Concept 1 | Electromechanical – Actuator | A servo holds a shaft angle set by a 50 Hz PWM signal (pulse of about 1 to 2 ms). Through a horn and push-rod it slides the gate plate open or closed. Seller figures for torque range from roughly 9 to 13 kg·cm depending on supply voltage. It must be powered from a separate 5 to 7.2 V supply, not the ESP32 5 V pin, with all grounds joined. | [esp32io.com](https://esp32io.com/tutorials/esp32-mg996r), [probots.co.in](https://probots.co.in/mg996r-high-torque-servo-motor-180-degree-9kg-servo.html), [espboards.dev](https://www.espboards.dev/sensors/mg996r) |
| 8 | DC geared motors (wheel drive, conveyor drive, rotary-gate drive) | Electromechanical – Movement | A brushed DC motor with a reduction gearbox gives low speed and higher torque. Direction follows polarity and speed follows PWM duty. Typical hobby 4WD kit motors are 1:48, 3 to 6 V and about 0.8 kg·cm, which suits a light chassis but not a multi-kilogram payload. A cement-carrying prototype needs higher-torque 12 V geared motors. | [botland.com.pl](https://botland.com.pl/en/robot-chassis/7289-chassis-rectangle-4wd-4-wheel-robot-chassis-with-dc-motor-drive.html), [robu.in](https://robu.in/product/longer-version-4-wd-double-layer-smart-car-chassis), [kspelectronics.in](https://kspelectronics.in/product/4wd-smart-car-chassis-kit-longer-version/) |
| 9 | L298N dual H-bridge motor driver module | Electronics – Actuator Driver | A dual H-bridge chip that reverses motor current for direction control, with PWM on the enable pins for speed. Supply 5 to 35 V, about 2 A continuous per channel, and about 2 V drop across the bridge, so the motor sees less than the supply voltage. Each module drives two DC motors, so a 4WD bot needs two modules (or paired motors per channel). It can also drive a small bipolar stepper. | [microcontrollerslab.com](https://microcontrollerslab.com/l298n-dc-motor-driver-module-arduino-tutorial/), [docs.circuit.rocks](https://docs.circuit.rocks/motors/l298n/), [ece.gatech.edu](https://ece4873y202008.ece.gatech.edu/sd20f27/L298N-Datasheet.pdf) |
| 10 | Bar-type strain-gauge load cell and HX711 amplifier (weighing platform) – Concepts 1 and 4 | Electronics – Sensing (Weight) | Strain gauges bonded to a metal bar change resistance when it bends under load and are wired as a Wheatstone bridge. The HX711 is a 24-bit ADC and amplifier that sends the reading to the ESP32 over a two-wire interface. The scale is zeroed (tare) and calibrated with a known weight. Readings drift (creep) slowly under constant load and are disturbed by vibration, so weigh while the bot is stationary and re-tare before each dose. | [randomnerdtutorials.com](https://randomnerdtutorials.com/esp32-load-cell-hx711/), [lastminuteengineers.com](https://lastminuteengineers.com/hx711-load-cell-digital-weighing-scale-arduino-tutorial/), [zbotic.in](https://zbotic.in/?p=596238) |
| 11 | ESP32 development board | Electronics – Controller | Dual-core 240 MHz microcontroller with built-in Wi-Fi and Bluetooth and about 34 GPIO pins (PWM, ADC, I2C, SPI, UART). It runs the dosing loop, reads the HX711 and sensors, drives the motor drivers and servo, and receives commands from the phone over Bluetooth or Wi-Fi. | [thingsboard.io](https://thingsboard.io/docs/pe/devices-library/esp32-dev-kit-v1/), [randomnerdtutorials.com](https://randomnerdtutorials.com/esp32-load-cell-hx711/) |
| 12 | Arduino UNO (with Bluetooth serial module) – Concept 2 | Electronics – Controller | Simple 5 V microcontroller used for the low-cost concept: it switches the L298N for the drive and gate motors, reads the IR sensor, and runs timer-based dosing. It has no built-in wireless, so a Bluetooth serial module is added. | [microcontrollerslab.com](https://microcontrollerslab.com/l298n-dc-motor-driver-module-arduino-tutorial/) |
| 13 | Raspberry Pi and RPLIDAR A1 – Concept 3 | Electronics – Controller and Perception | The Pi runs higher-level navigation code. The RPLIDAR A1 is a laser-triangulation scanner that spins to give a 360° scan within about 12 m at about 5.5 Hz (up to 8,000 samples per second) over a UART or USB link, which lets the tracked bot map obstacles. It adds cost and power draw, and is intended for indoor or shaded use. | [adafruit.com](https://www.adafruit.com/product/4010), [waveshare.com](https://www.waveshare.com/wiki/RPLIDAR_A1) |
| 14 | HC-SR04 ultrasonic sensor – Concept 1 | Electronics – Perception | A 10 µs trigger pulse makes it emit a burst of 40 kHz sound; the echo pin stays high for the time the sound takes to return, so distance = (echo time × speed of sound) / 2. Range about 2 cm to 4 m. It is powered at 5 V, so the echo line needs a divider or level shift for the 3.3 V ESP32. Cement dust can affect it, so mount it with some protection. | [microcontrollerslab.com](https://microcontrollerslab.com/hc-sr04-ultrasonic-esp32-tutorial/), [circuitdigest.com](https://circuitdigest.com/microcontroller-projects/interfacing-hcsr04-ultrasonic-sensor-module-with-esp32) |
| 15 | FC-51 IR obstacle sensor – Concept 2 | Electronics – Perception | An infrared LED emits light and a receiver detects the reflection from a nearby object. Detection range is about 2 to 30 cm, set by an onboard potentiometer, with a wide beam angle. The digital output goes low when an obstacle is detected. Surface colour and ambient light affect reliability. | [instructables.com](https://www.instructables.com/FC-51-IR-Sensor), [playembedded.org](https://playembedded.org/detecting-obstacle-with-ir-sensor-and-arduino/), [microcontrollerslab.com](https://microcontrollerslab.com/infrared-sensor-interfacing-arduino/) |
| 16 | 18650 Li-ion cells (2S pack) with BMS – Concept 1 | Electronics – Power Source | Two 3.7 V cells in series give 7.4 V nominal (8.4 V full). The battery management system (BMS) protects against overcharge (about 4.25 V per cell), over-discharge (about 2.5 to 3.0 V per cell), over-current and short circuit. Use a charger that outputs 8.4 V for a 2S pack, and match the cells. | [probots.co.in](https://probots.co.in/lithium-battery-charger-bms-18650-protection-module-circuit-2s-3a.html), [open-electronics.org](https://oe2.open-electronics.org/?p=46320), [phippselectronics.com](https://www.phippselectronics.com/support/2s-18650-lithium-battery-protection-bms-board-7-4v-10a/) |
| 17 | Sealed lead-acid battery (12 V) – Concept 3 | Electronics – Power Source | Cheap, robust and able to supply high current, but heavy: a 12 V 7 Ah unit weighs about 2.1 to 2.7 kg. Needs a lead-acid charging profile and should not be charged inside a sealed enclosure. Its weight also helps the tracked bot's stability. | [wiltronics.com.au](https://www.wiltronics.com.au/product/78863/12vdc-7ah-sealed-lead-acid-battery/), [rs-online.com](https://ph.rs-online.com/web/p/lead-acid-batteries/5375488), [smartrdistribution.com](https://www.smartrdistribution.com/?p=16114) |
| 18 | 4WD / 2WD wheeled chassis kit – Concepts 1 and 2 | Mechanical – Structural | Double-deck acrylic or aluminium frame with geared motors and 65 mm wheels, with the lower deck for motors and battery and the upper deck for controller and sensors. Reviewers note that standard kits suit smooth surfaces and need care with payload, so the frame and motors must be upgraded for cement. A two-wheel kit with a caster is the cheapest option. | [robu.in](https://robu.in/product/longer-version-4-wd-double-layer-smart-car-chassis), [kspelectronics.in](https://kspelectronics.in/product/4wd-smart-car-chassis-kit-longer-version/), [hackster.io](https://hackster.io/products/buy/116955) |
| 19 | Tracked (tank) chassis – Concept 3 | Mechanical – Structural and Movement | Metal frame with drive sprockets, idlers, road wheels and rubber or plastic tracks, driven by two or four geared DC motors. Steering is by skid steer (differential speed of the two sides). The tracks spread the load and cope with rough ground better than wheels. | [makerstore.com.au](https://www.makerstore.com.au/?p=142319), [littlebirdelectronics.com.au](https://littlebirdelectronics.com.au/products/multi-chassis-tank-version), [probots.co.in](https://probots.co.in/mini-tank-chassis-tracked-robot-car-crawler-kit.html) |
| 20 | Vibration motor (eccentric-mass) on the hopper wall – Concepts 1 and 3 | Electromechanical – Flow Aid | A small motor with an off-centre weight shakes the hopper wall to help break arches. Caution from the bulk-solids literature: vibration can compact a cohesive powder and make arching worse if the outlet is closed, so run it only in short bursts while the gate is open. | [bulkinside.com](https://bulkinside.com/bulk-solids-handling/storage-transportation/), [jenike.com](https://jenike.com/?p=174) |
| 21 | Frame materials (aluminium, mild steel, PVC or acrylic) | Material – Structural | Aluminium is light, corrosion-resistant and easy to cut and drill (2 mm panels are used in off-the-shelf chassis kits). Mild steel is stronger and heavier, and suits the tracked hull. PVC and acrylic are cheap and easy to work for the low-cost concepts. | [makerstore.com.au](https://www.makerstore.com.au/?p=142319), [robu.in](https://robu.in/product/longer-version-4-wd-double-layer-smart-car-chassis) |
| 22 | Prototype consumables and safety items | Material – Auxiliary Build | Dry cement (or fine dry sand as a safer test substitute for first trials), gaskets and dust seals for bearings and enclosures, fasteners, jumper wires, mini breadboard, fuse, and personal protective equipment (respirator, goggles, gloves). Do not dry-sweep cement dust. | [elcosh.org](https://www.elcosh.org/record/document/1527/d000225.pdf), [weeklysafety.com](https://weeklysafety.com/blog/health-hazards-working-with-cement) |

---

## 3. COMPONENTS AND SUB-COMPONENTS REQUIRED

| Sl. No | Component | Type | Working Principle / Construction / Interaction |
|---|---|---|---|
| 1 | Chassis and wheels or tracks | Mechanical – Structural Component | The physical frame that carries the hopper, dispensing module, electronics and battery. Concept 1: 4-wheel aluminium chassis. Concept 2: 2-wheel PVC or acrylic frame with a front caster. Concept 3: mild-steel hull on tracks. Concept 4: cart frame with one large wheel and a front caster. |
| 2 | Drive motors and drive train | Mechanical – Movement Component | DC geared motors on each wheel (Concepts 1, 2) or on the track sprockets (Concept 3) move the bot. Concept 4 has no drive motor; the operator pushes the cart by its handle. |
| 3 | Storage module (hopper, cylindrical bin or container, with lid) | Mechanical – Storage Component | Holds the dry cement and feeds it by gravity to the dispensing mechanism. A tight lid keeps moisture and dust out. The outlet is shaped to avoid bridging. |
| 4 | Dispensing mechanism | Mechanical – Dispensing Component | Concept 1: screw conveyor in a trough. Concept 2: rotary vane gate. Concept 3: sliding gate plate. Concept 4: sliding gate plate on the container wall. This is the part that decides how the quantity is set. |
| 5 | Gate or flow actuator | Electromechanical – Actuator | Concept 1: servo motor and linkage. Concept 2: DC gearmotor turning the rotor. Concept 3: solenoid with return spring. Concept 4: stepper motor with lead screw and nut. |
| 6 | Nozzle or outlet | Mechanical – Output Component | Directs the cement to the target. Concept 1: adjustable nozzle flap. Concept 2: straight chute. Concept 3: flexible hose. Concept 4: wide outlet chute. |
| 7 | Weighing platform and load cells (with HX711) | Mechanical and Electronics – Measurement Component | The dispensing module sits on a platform supported by load cells. The ESP32 reads the weight change to know how much cement has left (Concepts 1 and 4). Concepts 2 and 3 use timing instead. |
| 8 | Vibration motor | Electromechanical – Flow Aid | Fitted to the hopper or cone wall (Concepts 1 and 3) to break cement arches, run only while the gate is open. |
| 9 | Controller | Electronics – Controller | ESP32 (Concepts 1 and 4), Arduino UNO (Concept 2) or Raspberry Pi (Concept 3). Reads the sensors, runs the control logic and commands the motor drivers and actuators. |
| 10 | Motor drivers and switching circuits | Electronics – Actuator Driver | L298N H-bridge modules for the DC motors (and optionally a small stepper), a stepper driver module for Concept 4, and a MOSFET with flyback diode for the solenoid in Concept 3. They let the low-current controller switch the motors. |
| 11 | Obstacle sensor | Electronics – Perception Sensor | Ultrasonic sensor (Concept 1), IR sensor (Concept 2) or LiDAR (Concept 3) mounted at the front to detect obstacles and trigger a stop. Concept 4 has no sensor because the operator steers. |
| 12 | Wireless link | Electronics – Communication | Bluetooth (Concepts 1 and 2) or Wi-Fi (Concepts 3 and 4) between the operator's phone or laptop and the controller, so the user can drive and set the quantity from a safe distance. |
| 13 | User interface and feedback | Electronics – Output Interaction | Phone app or control box with display for setting the target quantity and showing the dispensed weight, with a status LED and buzzer for completion and fault alerts. |
| 14 | Emergency stop | Electronics – Safety Component | A switch that cuts power to the motors immediately, wired on the motor supply so it works even if the software hangs. |
| 15 | Power system | Electronics – Power Source | Battery pack (Li-ion with BMS, lead-acid, or power bank), a fuse, and regulators that give 5 V for the electronics and a separate rail for the motors and servo, with grounds joined. |
| 16 | Dust-sealed enclosures and gaskets | Mechanical – Protection Component | A closed box around the controller, drivers and wiring, and seals around bearings and shaft openings, to stop cement dust from damaging electronics and moving parts. |
| 17 | Wiring harness, connectors and fasteners | Material – Auxiliary Component | Wires, connectors, mini breadboard or terminal blocks, screws and brackets that join the modules, so each module can be removed and replaced separately. |

---

## 4. WORKING PRINCIPLE OF CEMENT DISPENSER BOT

The sequence below describes **Concept 1 (precision 4WD)**, which is the full closed-loop version. Differences for the other concepts are listed afterwards.

1. **Power Distribution:** The 2S 18650 battery pack, protected by the BMS, supplies regulated power. A 5 V rail feeds the ESP32 and sensors, and a separate rail feeds the L298N drive motors, conveyor motor and servo, so that motor surges do not reset the controller. An emergency-stop switch can cut the motor rail at any time.
2. **Refill and Zero:** The operator fills the hopper with dry cement wearing a respirator and goggles, then closes the lid. With the bot stationary, the ESP32 zeros (tares) the load cells so that the weight of the hopper and cement is the starting point.
3. **Command and Quantity Setting:** Over Bluetooth, the operator drives the bot from a safe distance and enters the required quantity of cement (target weight) in the phone app.
4. **Drive to Work Location:** The ESP32 sends PWM and direction signals to the L298N drivers to move the four geared hub motors. The ultrasonic sensor measures the distance ahead, and the ESP32 stops the bot if an obstacle comes closer than the set limit.
5. **Settle and Record Start Weight:** At the work location the bot stops. The ESP32 waits for the load-cell reading to stabilise (motion and drift disturb it) and stores the starting weight.
6. **Dispensing:** The ESP32 opens the servo gate through the horn and push-rod linkage and starts the conveyor motor. Cement falls from the funnel hopper into the trough, and the rotating screw pushes it to the outlet, where the adjustable nozzle directs it. The vibration motor runs in short bursts only while the gate is open, to prevent bridging.
7. **Closed-Loop Quantity Control:** The load cells report the falling weight through the HX711. The ESP32 calculates dispensed weight = starting weight − current weight, slows the screw as the target approaches, then stops the screw and closes the gate when the target is reached. A small allowance is made for cement still in flight.
8. **Feedback and Fault Detection:** The app displays the dispensed weight, and an LED and buzzer signal completion. If the screw is running but the weight is not falling (jam or empty hopper), the ESP32 stops the motor and raises an alarm.
9. **Repeat or Shut Down:** The operator can move to the next location and repeat from step 5. At the end of the job the bot is powered down, and cement dust is cleaned with dry-cleanup methods (no dry sweeping).

### 4.1 How the other concepts differ

| Step | Concept 2 (Low-cost 2WD) | Concept 3 (Tracked heavy-duty) | Concept 4 (Manual push cart) |
|---|---|---|---|
| Drive (steps 3 and 4) | Arduino drives two geared wheel motors through an L298N; the IR sensor gives a short-range stop; Bluetooth module for commands | Raspberry Pi drives the track motors; LiDAR scans the surroundings for obstacles; Wi-Fi link | No drive motor; the operator pushes the cart by the handle; no obstacle sensor |
| Dispensing (step 6) | The gearmotor turns the rotary vane gate, and each vane pocket carries a fixed volume of cement to the chute | The solenoid pulls the sliding gate plate open against the return spring; cement falls into the cone and out through the flexible hose; the vibration motor assists flow | The stepper turns the lead screw so the nut raises the gate plate; a sloped floor wedge guides cement to the slot and out through the wide outlet |
| Quantity control (step 7) | **Open loop:** dose = vane pocket volume × number of vanes × revolutions × fill efficiency × bulk density, calibrated by weighing a test dispense; the timer stops the rotor | **Open loop:** dose set by gate open time and calibrated by weighing a test dispense | **Closed loop:** the load cells report the weight and the ESP32 closes the gate with the stepper at the target |
| Power (step 1) | Power bank or Li-Po pack | 12 V sealed lead-acid battery | Power bank |

---

## 5. DESIGN CONSIDERATIONS IDENTIFIED DURING RESEARCH

| Sl. No | Finding | Effect on the design |
|---|---|---|
| 1 | Vibration can compact a cohesive powder and worsen arching if the outlet is closed. | Run the vibration motor only in short bursts while the gate is open, and test whether it helps at all with real cement. |
| 2 | Standard hobby 4WD and 2WD chassis kits use small motors (about 0.8 kg·cm each) and are intended for smooth surfaces. | Use higher-torque 12 V geared motors and a reinforced frame for the cement payload, and keep the prototype payload small (about 2 to 5 kg). |
| 3 | Industrial arching rules of thumb give outlet sizes far larger than a prototype hopper allows. | Draw the cement across the whole outlet with the screw or gate, make the walls steep and smooth, and validate the hopper by testing. |
| 4 | Load-cell readings drift slowly under constant load and are disturbed by vibration. | Weigh while the bot is stationary, wait for the reading to settle, re-tare before each dose, and isolate the weighing platform from the wheel motors. |
| 5 | The MG996R servo and solenoid draw much more current than the controller can supply. | Use separate supply rails for them, join the grounds, and use a MOSFET and flyback diode for the solenoid. |
| 6 | The L298N drops about 2 V across the bridge. | Choose the supply voltage allowing for this loss, or use a more efficient MOSFET driver. |
| 7 | A 2S Li-ion pack needs a matching BMS and an 8.4 V charger. | Match the cells, fit the BMS, and charge only with a 2S charger. |
| 8 | Cement dust affects ultrasonic sensors, bearings and electronics, and is a health hazard. | Seal the electronics box and bearings, protect the sensor, wear PPE, and clean with dry-cleanup methods. |
| 9 | The RPLIDAR A1 is meant for indoor or shaded use and adds cost. | Keep LiDAR only for the tracked concept, or replace it with ultrasonic sensing for a small prototype. |

---

## 6. REFERENCES

**Cement properties and safety**
- NIOSH / OSHA, Portland Cement exposure limits: https://archive.cdc.gov/www_cdc_gov/niosh/pel88/65997-15.html
- Weekly Safety, Health Hazards of Working With Cement in Construction: https://weeklysafety.com/blog/health-hazards-working-with-cement
- eLCOSH, Cement and Concrete safety walkaround checklist: https://www.elcosh.org/record/document/1527/d000225.pdf
- BricknBolt, 1 Bag Cement Volume: https://www.bricknbolt.com/blogs-and-articles/construction-guide/1-bag-cement-volume

**Hopper, flow and dispensing mechanisms**
- Chemical Engineering, Hopper Design Principles: https://www.chemengonline.com/hopper-design-principles
- Chemical Engineering, Hopper Outlet Geometry and Arching: https://www.chemengonline.com/facts-fingertips-hopper-outlet-geometry-arching/
- Jenike & Johanson, Arching and Ratholing: https://jenike.com/?p=174
- Processing Magazine, Ensuring effective material flow from bulk solids storage vessels: https://www.processingmagazine.com/material-handling-dry-wet/powder-bulk-solids/article/21285706/ensuring-effective-material-flow-from-bulk-solids-storage-vessels
- Processing Magazine, Metering powders and bulk solids (screw feeders, rotary valves): https://digital.processingmagazine.com/processing-september-2023/page-24
- Bulk Inside, Storage and transportation of bulk solids: https://bulkinside.com/bulk-solids-handling/storage-transportation/
- Vaia, Screw conveyors: https://vaia.com/en-us/explanations/engineering/chemical-engineering/screw-conveyors
- RCET lecture notes, Screw conveyor: https://www.rcet.org.in/uploads/academics/regulation2021/rohini_56316239008.pdf
- Firgelli, Rotary Valve Mechanism: https://www.firgelliauto.com/blogs/mechanisms/rotary-valve
- US Patent 6,237,816, Rotary valve and method of operating it: https://patents.google.com/patent/US6237816

**Actuators, motors and drivers**
- ESP32 with MG996R servo: https://esp32io.com/tutorials/esp32-mg996r
- MG996R specifications: https://probots.co.in/mg996r-high-torque-servo-motor-180-degree-9kg-servo.html and https://www.espboards.dev/sensors/mg996r
- Solenoid guide: https://zbotic.in/solenoid-guide-door-locks-valves-and-automation-projects/
- Small push-pull solenoid: https://littlebirdelectronics.com.au/collections/solenoids/products/small-push-pull-solenoid
- Texas Instruments, solenoid drive application note: https://ti.com/document-viewer/ja-jp/lit/html/slvae59
- Pololu, NEMA 17 stepper motor with lead screw: https://pololu.com/product/2689
- Pololu, travelling nut for TR8×8 threaded rod: https://pololu.com/product/2688
- L298N tutorial: https://microcontrollerslab.com/l298n-dc-motor-driver-module-arduino-tutorial/
- L298N module specifications: https://docs.circuit.rocks/motors/l298n/
- L298N datasheet and stepper wiring: https://ece4873y202008.ece.gatech.edu/sd20f27/L298N-Datasheet.pdf

**Sensing and control**
- ESP32 with load cell and HX711: https://randomnerdtutorials.com/esp32-load-cell-hx711/
- Digital weighing scale with HX711: https://lastminuteengineers.com/hx711-load-cell-digital-weighing-scale-arduino-tutorial/
- Strain gauge and Wheatstone bridge guide (creep and drift): https://zbotic.in/?p=596238
- ESP32 Dev Kit V1 specifications: https://thingsboard.io/docs/pe/devices-library/esp32-dev-kit-v1/
- HC-SR04 with ESP32: https://microcontrollerslab.com/hc-sr04-ultrasonic-esp32-tutorial/ and https://circuitdigest.com/microcontroller-projects/interfacing-hcsr04-ultrasonic-sensor-module-with-esp32
- FC-51 IR obstacle sensor: https://www.instructables.com/FC-51-IR-Sensor, https://playembedded.org/detecting-obstacle-with-ir-sensor-and-arduino/ and https://microcontrollerslab.com/infrared-sensor-interfacing-arduino/
- RPLIDAR A1: https://www.adafruit.com/product/4010 and https://www.waveshare.com/wiki/RPLIDAR_A1

**Power**
- 2S 18650 BMS boards: https://probots.co.in/lithium-battery-charger-bms-18650-protection-module-circuit-2s-3a.html, https://oe2.open-electronics.org/?p=46320 and https://www.phippselectronics.com/support/2s-18650-lithium-battery-protection-bms-board-7-4v-10a/
- 12 V 7 Ah sealed lead-acid battery: https://www.wiltronics.com.au/product/78863/12vdc-7ah-sealed-lead-acid-battery/, https://ph.rs-online.com/web/p/lead-acid-batteries/5375488 and https://www.smartrdistribution.com/?p=16114

**Chassis kits**
- 4WD double-layer smart car chassis: https://robu.in/product/longer-version-4-wd-double-layer-smart-car-chassis, https://kspelectronics.in/product/4wd-smart-car-chassis-kit-longer-version/ and https://botland.com.pl/en/robot-chassis/7289-chassis-rectangle-4wd-4-wheel-robot-chassis-with-dc-motor-drive.html
- 2WD smart car kit listing: https://hackster.io/products/buy/116955
- Tracked chassis kits: https://www.makerstore.com.au/?p=142319, https://littlebirdelectronics.com.au/products/multi-chassis-tank-version and https://probots.co.in/mini-tank-chassis-tracked-robot-car-crawler-kit.html