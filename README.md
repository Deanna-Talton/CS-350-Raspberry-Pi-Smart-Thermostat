# CS-350-Raspberry-Pi-Smart-Thermostat

## Project Overview

This project is a functional smart thermostat prototype developed using a Raspberry Pi 4B and Python. The system integrates temperature sensing, user input, visual status indicators, an LCD interface, and serial communication to demonstrate how embedded software can monitor environmental conditions and control hardware in response to user-defined settings.

The thermostat continuously monitors the ambient temperature using an AHT20 temperature and humidity sensor. Users can select between **Off**, **Heat**, and **Cool** operating modes and adjust the desired temperature setpoint using physical push buttons. A 16x2 LCD provides current system information, while red and blue LEDs communicate heating and cooling status. The prototype also generates periodic status messages over UART to simulate communication between the embedded thermostat and an external server.

Beyond implementing the working prototype, this project evaluates how the design could transition from a Raspberry Pi-based development platform to a dedicated embedded architecture suitable for a production smart thermostat.

## System Architecture

The prototype combines several hardware interfaces and communication technologies:

| Component | Purpose / Interface |
| --- | --- |
| Raspberry Pi 4B | Primary processing platform |
| AHT20 Temperature Sensor | Measures ambient temperature through I2C |
| 16x2 Character LCD | Displays time, temperature, operating mode, and setpoint |
| Three Push Buttons | GPIO-based user input for mode and setpoint control |
| Red PWM LED | Indicates heating status |
| Blue PWM LED | Indicates cooling status |
| UART Serial Interface | Simulates transmission of thermostat data to an external server |

Python provides the software layer connecting these components and coordinating the behavior of the complete system.

## Thermostat Operation

The thermostat is organized around three operating states: **Off**, **Heat**, and **Cool**. A physical button cycles the system through these states, while two additional buttons increase or decrease the desired temperature setpoint by one degree.

| Mode | Condition | System Response |
| --- | --- | --- |
| Off | Any temperature | Red and blue LEDs remain off |
| Heat | Current temperature below setpoint | Red LED fades in and out |
| Heat | Current temperature at or above setpoint | Red LED remains solid |
| Cool | Current temperature above setpoint | Blue LED fades in and out |
| Cool | Current temperature at or below setpoint | Blue LED remains solid |

The LCD provides a continuously updated user interface. Its first line displays the current date and time, while the second line alternates between the measured room temperature and the current operating mode with its configured setpoint.

The thermostat also formats the operating state, current temperature, and setpoint as a comma-delimited status message and transmits the information through UART every 30 seconds. This behavior represents how an embedded thermostat could communicate its current status to an external system.

## State Machine Design

A finite state machine manages the thermostat's three operating modes. The system begins in the **Off** state and transitions sequentially from **Off → Heat → Cool → Off** whenever the mode button is pressed.

Using a state machine separates the behavior associated with each operating mode and creates clearly defined transitions between them. Each state determines how the output hardware should respond to the relationship between the measured temperature and the configured setpoint.

The repository includes the state machine diagram used to visualize these transitions and expected LED behaviors before and during implementation.

## Hardware and Software Integration

A major focus of the project was coordinating several hardware interfaces within a single Python application.

The AHT20 sensor communicates with the Raspberry Pi through the **I2C bus**. Because temperature information can be requested from more than one execution path, the implementation uses a thread lock to prevent simultaneous access to the sensor.

Physical push buttons connected through **GPIO** provide event-driven user input. Rather than continuously polling each button, button events invoke the appropriate state-machine or setpoint-control method.

The red and blue indicators are implemented using **PWM-controlled LEDs**, allowing the program to create both solid and fading status indications. The program compares the current temperature with the configured setpoint and updates the appropriate LED according to the active thermostat mode.

A separate thread manages the LCD interface so display updates can continue while the rest of the thermostat remains responsive. The application also uses **UART serial communication** to produce periodic status updates containing the thermostat mode, current temperature, and setpoint.

Together, these components demonstrate the integration of sensing, user input, output control, concurrency, and device communication within an embedded application.

## Architecture Analysis and Production Recommendation

The Raspberry Pi 4B provides an effective prototyping environment because it offers substantial processing resources, GPIO connectivity, support for I2C and UART, and integrated Wi-Fi. However, a production thermostat does not require all of the resources or operating-system overhead of a general-purpose Linux single-board computer.

To evaluate a potential production implementation, three architectures were considered:

- **Raspberry Pi 4B**
- **Microchip PIC32MZ-W1**
- **NXP i.MX RT1060**

The analysis considered processing and memory resources, peripheral support, wireless connectivity, security capabilities, and the hardware necessary to support the thermostat's requirements.

The **Microchip PIC32MZ-W1** was selected as the recommended architecture for a production implementation. It provides an embedded microcontroller platform with integrated Wi-Fi, Flash and RAM appropriate for a focused embedded application, extensive GPIO and peripheral support, wireless security capabilities, and available support for cloud-connected applications.

Compared with the Raspberry Pi, this architecture avoids the unnecessary resources and operating-system overhead of a complete single-board computer. Compared with the NXP solution evaluated in the project, it also reduces the need for additional components by integrating wireless connectivity and application storage capabilities more directly into the architecture.

This progression from a Raspberry Pi prototype to a production architecture demonstrates the distinction between selecting hardware that is convenient for development and selecting hardware that best satisfies the technical and business requirements of a final embedded product.

## Repository Contents

### `Thermostat.py`

The primary Python implementation of the smart thermostat. It contains the state-machine logic, temperature sensing, GPIO input handling, PWM LED control, LCD management, multithreading, and UART communication used by the prototype.

### `ThermostatStateMachine.pdf`

A visual representation of the thermostat's Off, Heat, and Cool states, including state transitions and the expected LED behavior associated with temperature conditions.

### `Smart-Thermostat-Architecture-Analysis.docx`

A technical analysis comparing potential hardware architectures for a production smart thermostat and documenting the reasoning behind the final architecture recommendation.

## Skills Demonstrated

This project demonstrates experience with:

- Python development for embedded systems
- Raspberry Pi hardware integration
- Finite state-machine design
- GPIO input and output
- Pulse-width modulation (PWM)
- I2C device communication
- UART serial communication
- Sensor integration
- LCD interfaces
- Event-driven programming
- Multithreading and synchronization
- Hardware and software troubleshooting
- Embedded architecture analysis
- Translating business and technical requirements into hardware recommendations

---

# Project Reflection

## What I Did Well

One of the strongest aspects of this project was integrating multiple hardware and software components into a complete working system. Earlier development and testing allowed individual concepts such as GPIO, PWM, sensors, displays, and state machines to be understood separately. The final thermostat required those pieces to operate together reliably as one application.

I also improved significantly in systematic troubleshooting. Embedded development introduced situations where a problem could originate in the Python application, GPIO configuration, physical wiring, sensor communication, or interaction between concurrent parts of the program. I became more deliberate about isolating components, verifying expected behavior, making focused changes, and retesting rather than changing multiple things at once.

## Opportunities for Improvement

If I continued developing this project, I would spend additional time designing fault handling and considering how the system should respond when a hardware component becomes unavailable. A production embedded device must operate reliably for long periods, making graceful recovery from sensor, communication, or peripheral failures particularly important.

I would also continue separating hardware-specific functionality from higher-level thermostat logic. Additional abstraction would make it easier to test application behavior without requiring the physical Raspberry Pi hardware and would simplify adapting the software to different sensors or platforms.

## Tools and Resources Added to My Support Network

This project strengthened my ability to use technical documentation, hardware specifications, library documentation, and component references when working with unfamiliar technology. Learning to locate the correct documentation and translate hardware requirements into working software became an important part of the development process.

I also developed a more structured troubleshooting process that I can carry into future projects. Documentation provides a starting point, but being able to isolate a problem, test individual components, examine program output, verify hardware connections, and methodically eliminate possible causes is equally valuable.

## Transferable Skills

The most transferable skill from this project is the ability to break a larger system into smaller components that can be designed, implemented, and tested individually before integration. This approach applies to embedded development as well as larger software systems.

The project also strengthened my experience with Python, event-driven programming, state machines, concurrent execution, hardware interfaces, and communication protocols. Working directly with physical components reinforced the importance of considering the complete system rather than assuming that correct application logic alone guarantees correct behavior.

The architecture analysis provided another transferable skill: evaluating technology according to requirements rather than simply selecting the most powerful platform. Comparing processing resources, memory, peripheral support, connectivity, security, and implementation complexity demonstrated how technical decisions should be connected to the actual needs of a system.

## Maintainability, Readability, and Adaptability

Maintainability and readability were supported through descriptive naming, organized classes and methods, extensive comments, and separation of responsibilities within the application. The state-machine structure provides clearly defined operating modes and transitions, while dedicated methods handle responsibilities such as temperature measurement, display management, LED updates, button events, and serial output.

The design also provides opportunities for adaptation. Individual components or behaviors can be modified without completely restructuring the thermostat logic. Separating state behavior from peripheral-management functionality provides a foundation that could be extended with additional operating modes, alternative sensors, network communication, data logging, or other smart thermostat capabilities.

## Conclusion

The Raspberry Pi Smart Thermostat project brought together software development, hardware integration, communication protocols, concurrency, state-machine design, and architecture analysis in a single embedded system. More importantly, it required moving beyond writing software in isolation and considering how code interacts with physical components and architectural constraints.

The completed prototype demonstrates the ability to translate system requirements into working hardware and software behavior, while the accompanying architecture analysis extends that work into consideration of how a prototype could evolve into a more appropriate production design. The project strengthened both my technical embedded-systems knowledge and my approach to designing, troubleshooting, documenting, and evaluating complete computing systems.
