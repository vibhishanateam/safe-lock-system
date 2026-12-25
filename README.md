# safe-lock-system
automatic fpga based safe lock system 

# 🔐 FPGA-Based Safe Lock System
### Hardware Implementation Using EDGE Artix-7 FPGA

**Team Vibhishana | VLSI Virtuoso**  
Department of Electronics and Communication Engineering  
RGUKT Srikakulam | Academic Year 2026–2027

---

## 📌 Project Overview

The **FPGA-Based Safe Lock System** is a digital access-control system designed using Verilog HDL and implemented on the EDGE Artix-7 FPGA development board.

The system provides secure door access by validating a four-bit password entered through FPGA slide switches. A Finite State Machine (FSM) controls password verification, access authorization, incorrect-attempt handling, password changes, and door monitoring.

When the correct password is entered, the system grants access and controls the servo motor and solenoid lock. If an incorrect password is entered, access is denied, the buzzer indicates an error, and the remaining attempts are updated.

An LCD displays the current system state and remaining attempts, while a seven-segment display shows password or timer information.

## 🎯 Objectives

- Design an FPGA-based digital safe lock using Verilog HDL.
- Implement four-bit password entry and comparison.
- Control access using a Finite State Machine.
- Provide access-granted and access-denied indications.
- Implement limited password attempts and security timers.
- Interface an LCD and seven-segment display.
- Control a servo motor, solenoid lock, and buzzer.
- Monitor door-related conditions using IR sensors.

## ✨ Features

- Four-bit password entry using slide switches.
- Password verification using Verilog HDL.
- FSM-based access-control operation.
- Access-granted and access-denied states.
- Limited password attempts.
- 30-second wrong-attempt countdown.
- One-hour lockout after three incorrect attempts.
- Two-minute buzzer alert when the one-hour lockout begins.
- Five-minute access timer after successful authentication.
- Password change functionality.
- LCD display for system state and remaining attempts.
- Multiplexed seven-segment display for password and timer information.
- Servo motor and solenoid lock control.
- IR sensor and IR sensor strip for door/object monitoring.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Verilog HDL | RTL design and control logic |
| AMD Xilinx Vivado | Design, synthesis, implementation, and FPGA programming |
| EDGE Artix-7 FPGA | Main hardware controller |
| Finite State Machine | System operation and state transitions |
| LCD | System status and remaining-attempt display |
| Seven-segment display | Password and timer display |
| IR sensor and sensor strip | Door/object monitoring |
| Servo motor | Door mechanism control |
| Solenoid lock | Electromagnetic locking mechanism |
| Buzzer | Error and security alerts |

## 🧱 Hardware Components

- EDGE Artix-7 FPGA development board
- Slide switches for password entry
- Push buttons for enter, change, done, and reset
- LCD module
- Seven-segment display
- IR sensor and IR sensor strip
- Servo motor
- Solenoid lock
- Buzzer
- Suitable external power supplies and driver circuits

**Clock frequency:** 50 MHz

> Safety note: The servo motor and solenoid lock require suitable external power arrangements and driver circuitry. Do not power the solenoid directly from an FPGA I/O pin.

## 🏗️ System Architecture

```text
        Slide Switches
      (4-bit Password)
               |
               v
       Password Entry
               |
               v
       Password Comparison
               |
               v
      Finite State Machine
               |
       +-------+-------+
       |               |
       v               v
  Access Granted   Access Denied
       |               |
       v               v
  Door Control    Attempt Counter
       |               |
       v               v
 Servo + Solenoid   Buzzer + Timer
       |
       v
   Door Monitoring
    (IR Sensors)

       Display Outputs
       +-------------+
       | LCD Display |
       | Seven-Segment|
       +-------------+
```

## 🔄 Working Principle

1. The FPGA board is powered on and the reset input initializes the controller.
2. The user enters a four-bit password using the slide switches.
3. The enter button submits the password.
4. The FSM moves to the `COMPARE` state to verify the entered password.
5. If the password is correct, the controller enters `GRANTED`, activates the door-control outputs, and starts the five-minute access timer.
6. If the password is incorrect, the controller enters `DENIED`, activates the buzzer, and reduces the remaining attempts.
7. A 30-second countdown prevents another attempt during the wrong-attempt delay.
8. After three incorrect password entries, the one-hour lockout timer starts and password entry is disabled.
9. The buzzer remains active for two minutes when the one-hour lockout begins.
10. The change button allows the user to enter the `ACCESS CHANGE` state and configure a new password.
11. The done button confirms the password-change operation.
12. The IR sensor inputs are monitored during door operation, and the controller returns to the secured condition when the required conditions are satisfied.

## 🔁 Finite State Machine (FSM)

The controller uses the following states:

| State | Description |
|---|---|
| `ENTERED` | Waits for password entry and the enter button |
| `COMPARE` | Compares the entered password with the stored password |
| `GRANTED` | Grants access and starts the access timer |
| `DENIED` | Denies access, updates attempts, and handles error indication |
| `ACCESS CHANGE` | Allows the stored password to be changed |
| `CLOSE CHECK` | Monitors door-related conditions before returning to secured operation |

The FSM coordinates password verification, timer operation, door control, and display updates.

## ⏱️ Security Timers

| Timer | Duration | Function |
|---|---|---|
| Wrong-attempt timer | 30 seconds | Temporarily disables password entry after an incorrect password |
| Lockout timer | 1 hour | Disables password entry after three incorrect attempts |
| Buzzer alert timer | 2 minutes | Provides an audible alert when the one-hour lockout begins |
| Access timer | 5 minutes | Controls the permitted access interval after successful authentication |

All timer counters use the 50 MHz EDGE Artix-7 board clock as their reference.

## 🖥️ Display Operation

### LCD

The LCD displays the current FSM state on the first row and the remaining password attempts on the second row.

Example:

```text
GRANTED
ATTEMPTS: 3
```

The actual message depends on the current controller state and display implementation.

### Seven-Segment Display

The multiplexed seven-segment display can show:

- Entered password information.
- The remaining 30-second countdown.
- The one-hour lockout countdown, starting at `60:00`.
- Other selected timer information.

## 💻 FPGA Implementation

The design is developed and integrated using Verilog HDL and AMD Xilinx Vivado.

Implementation workflow:

1. Develop the Verilog RTL modules.
2. Integrate the top-level safe lock controller.
3. Create and run simulation testbenches.
4. Assign FPGA pins using the board-specific XDC constraints file.
5. Run synthesis and implementation.
6. Generate the FPGA bitstream.
7. Program the EDGE Artix-7 board.
8. Verify password entry, display operation, timers, buzzer, sensors, and door-control outputs.

## 🧪 Hardware Verification

The project is verified on the EDGE Artix-7 FPGA board using physical switches, push buttons, displays, sensors, and door-control components.

The following conditions are checked:

- Correct initialization after reset.
- Correct four-bit password reading.
- Correct password comparison.
- Access granted for a valid password.
- Access denied for an invalid password.
- Reduction of remaining attempts.
- Lockout activation after the allowed incorrect attempts are exhausted.
- Password-change operation.
- LCD and seven-segment display functionality.
- Buzzer response during error and alert conditions.
- Servo motor and solenoid lock operation.
- Monitoring of door-related IR sensor inputs.

## 📸 Project Demonstration

The hardware implementation uses the EDGE Artix-7 FPGA board, with an LCD for system status and a seven-segment display for password or timer information.

**Project documentation:** [Open the Safe Lock System Document](./Safelock%20document)

**Project demonstration video:** Refer to the demonstration link provided in the project document.

## 🔮 Future Scope

- Keypad-based password entry.
- Longer and user-configurable passwords.
- RFID or biometric authentication.
- Wireless monitoring using Wi-Fi or Bluetooth.
- Mobile application-based access notifications.
- Event logging for successful and unsuccessful access attempts.
- Battery backup during power failure.
- Improved enclosure and mechanical door integration.

## 👥 Team Vibhishana

**VLSI Virtuoso Community**  
Department of Electronics and Communication Engineering  
RGUKT Srikakulam

Project team members:

1. P. Navadeep
2. K. Sirisha
3. M. Malleswari
4. Ch. Veera Lakshmi

## 📄 Project Documentation

For the detailed design methodology, module explanations, FSM operation, hardware implementation, and verification procedure, refer to the complete project document.

📘 **[Read the Complete Safe Lock System Document](./Safelock%20document)**

## 📜 Conclusion

The FPGA-Based Safe Lock System demonstrates the practical application of Verilog HDL, sequential digital logic, FSM control, counters, timers, and display interfacing.

Implemented on the EDGE Artix-7 FPGA development board, the system integrates password-based access control with security timers, display modules, a buzzer, IR sensors, a servo motor, and a solenoid lock.

The project provides practical experience in RTL design, FPGA implementation, hardware interfacing, and digital access-control system development.

---

**Developed by Team Vibhishana | VLSI Virtuoso**
