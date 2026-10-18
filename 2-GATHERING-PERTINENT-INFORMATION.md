

# Poojari Bot Project

## 1. Gathering Pertinent Information

The Poojari Bot is a **portable and semi-automatic robotic system** designed to perform basic pooja activities like a real poojari. It helps arrange pooja materials, perform aarti, control movement, and assist users during religious rituals. Its portable design allows it to be moved conveniently from one place to another. The semi-automatic system allows users to provide commands while the robot performs selected activities through programmed instructions. It combines mechanical components, electronic sensors, actuators, and an ESP32 microcontroller to perform the required tasks.

## 2. Types of Robot Movement

### 1. Cartesian Movement
The robot moves in straight lines along the X, Y, and Z axes. This helps position pooja materials accurately.

### 2. Cylindrical Movement
The robot moves vertically, rotates around an axis, and extends its arm to reach different positions.

### 3. Polar Movement
The robot uses rotational and angular movements to reach different positions, such as moving an aarti plate around a deity.

### 4. Articulated Movement
The robot uses joints and links to perform flexible arm movements, such as picking up and placing pooja materials.

## 3. Basic Components of Poojari Bot

| Sl. No. | Component | Description |
|---|---|---|
| 1 | Gripper | Holds and releases lightweight pooja materials. |
| 2 | Actuators (Motors) | Provide movement to arms, wheels, and the aarti mechanism. |
| 3 | Sensors | Detect obstacles, objects, and changes in surroundings. |
| 4 | Transmission System | Transfers motion from motors to moving parts. |
| 5 | ESP32 Controller | Acts as the brain of the robot. It receives commands, processes sensor signals, and sends control signals to the motor drivers. |
| 6 | H-Bridge Motor Driver | Controls the direction of suitable DC motors by changing the polarity of the voltage supplied to them. |
| 7 | Battery | Provides portable power to the robot and allows it to operate without a continuous wired power supply. |
| 8 | Gripper Mechanism | Helps hold and release lightweight pooja materials. |
| 9 | Aarti Mechanism | Supports controlled circular movement of the aarti plate. Appropriate safety measures are necessary when handling a real flame. |
| 10 | Transmission Mechanism | Uses gears, belts, or linkages to transfer motor movement to the required mechanism. |

## 4. Important Components and Their Functions

### 1. DC Motors
Used for basic rotational movement, such as moving the robot or rotating a mechanism.

### 2. Stepper Motors
Provide precise angular movement and can be used to control the aarti plate's position.

### 3. Servo Motors
Control the angular position of the robotic arm, gripper, or other movable parts.

### 4. Sensors
Provide feedback about nearby objects and obstacles, helping the robot operate more safely.

### 5. ESP32 Controller
Acts as the brain of the robot. It receives commands, processes sensor signals, and sends control signals to the motor drivers.

### 6. H-Bridge Motor Driver
Controls the direction of suitable DC motors by changing the polarity of the voltage supplied to them.

### 7. Battery
Provides portable power to the robot and allows it to operate without a continuous wired power supply.

### 8. Gripper Mechanism
Helps hold and release lightweight pooja materials.

### 9. Aarti Mechanism
Supports controlled circular movement of the aarti plate. A secure holder and appropriate safety measures are necessary when handling a real flame.

### 10. Transmission Mechanism
Uses gears, belts, or linkages to transfer motor movement to the required mechanism.