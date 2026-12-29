# Microcontroller-Based Calculator

## 1. Introduction

This project demonstrates the design and implementation of
a four-function calculator using the Renesas RA2E1 ARM microcontroller.

The application was developed using e² studio and the
Flexible Software Package (FSP), with a bare-metal-style
software architecture without an RTOS.

<img width="452" height="407" alt="image" src="https://github.com/user-attachments/assets/2ffb8ba5-742e-40a0-8e2f-cfeb18c71f9f" />


## 2. Development Environment

- MCU: Renesas RA2E1 128KB flash, 16KB SRAM (4.3KB flash and 1.2KB SRAM used)
- IDE: e² studio
- Software Framework: FSP
- Programming Language: C
- Operating System: None (Bare-metal)

## 3. System Features

The calculator supports four arithmetic operations:

- Addition (+)
- Subtraction (-)
- Multiplication (*)
- Division (/)

## 4. Hardware Design

This section describes the hardware architecture,
including the microcontroller, input interface,
and display interface.
<img width="1330" height="700" alt="image" src="https://github.com/user-attachments/assets/8f516570-0701-4187-ba90-b4cb54e3d57f" />

## 5. Software Design

The software architecture includes:

- System initialization
- User input processing
- Arithmetic calculation
- Display control

<img width="1330" height="900" alt="image" src="https://github.com/user-attachments/assets/2bfec578-b96c-42ea-9bb2-ec6e3141f6c7" />




## 6. Implementation

- Prevents multiple key inputs by disabling KINT on the first edge and re-enabling it after key release

## 7. Testing and Results

Functional testing and validation results
will be documented here.

## 8. Conclusion

This project provides a practical example of
embedded software development using the Renesas RA2E1.

