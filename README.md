# ARM7-Based Real-Time Digital Automotive Instrument Cluster

An embedded automotive dashboard monitoring system developed using two **LPC2129 ARM7 microcontrollers** communicating over the **CAN bus**. The system collects vehicle-related inputs on Node A, transmits the information through CAN, and receives and displays the information on Node B through UART while controlling dashboard indicator LEDs.

## Project Overview

The project is divided into two controller nodes:

### Node A – Sensor Acquisition and CAN Transmitter

- Reads temperature from an LM35 sensor using the ADC.
- Reads a potentiometer input to represent vehicle speed.
- Uses an HC-SR04 ultrasonic sensor for distance measurement and fuel-level estimation.
- Detects driver switch inputs through external interrupts.
- Packs sensor values and switch states into a CAN message.
- Transmits the message to Node B using CAN1.

### Node B – CAN Receiver and Dashboard Output

- Receives CAN messages from Node A using CAN1.
- Extracts the received sensor values and switch states.
- Sends vehicle information to a serial terminal through UART0.
- Controls LEDs representing the headlight, indicator, and central-lock status.

## System Architecture

```text
 LM35 ─────────────┐
 Potentiometer ────┼──> Node A (LPC2129)
 HC-SR04 ──────────┤       │
 Driver switches ──┘       │ CAN1
                           ▼
                     CAN Transceiver
                           │
                       CAN Bus
                           │
                     CAN Transceiver
                           │
                           ▼
                  Node B (LPC2129)
                    │           │
                  UART0       GPIO LEDs
                    │
              Serial Terminal
```

## Hardware Requirements

| Component | Quantity | Purpose |
|---|---:|---|
| LPC2129 ARM7 development board | 2 | CAN transmitter and receiver nodes |
| LM35 temperature sensor | 1 | Temperature measurement |
| Potentiometer | 1 | Variable analog input for speed representation |
| HC-SR04 ultrasonic sensor | 1 | Distance measurement for fuel-level estimation |
| CAN transceiver module | 2 | Interface between MCU CAN signals and CAN bus |
| Switches | 3 | Headlight, indicator, and central-lock input simulation |
| LEDs | As required | Dashboard/status indication |
| CAN bus cable | 1 | Connects the two CAN nodes |

## Pin Connections

The following table is compiled from the GPIO masks and peripheral selections present in the supplied Node A and Node B source code. Confirm the physical board header labels and wiring before powering the circuit.

### Node A – Sensor, Switch and Status Connections

| LPC2129 pin | Peripheral / function | Connected component / purpose | Direction |
|---|---|---|---|
| P0.0 | TXD0 | UART0 transmit to serial terminal | Output |
| P0.1 | RXD0 | UART0 receive from serial terminal | Input |
| P0.8 | GPIO | HC-SR04 Trigger | Output |
| P0.9 | GPIO | HC-SR04 Echo | Input |
| P0.14 | EINT1 | Switch input 1 (mapped to headlight status in Node B) | Input |
| P0.15 | EINT2 | Switch input 2 (mapped to indicator status in Node B) | Input |
| P0.16 | EINT0 | Switch input 3 (mapped to central-lock status in Node B) | Input |
| P0.17 | GPIO | Node A status LED 1 | Output |
| P0.18 | GPIO | Node A status LED 2 | Output |
| P0.19 | GPIO | Node A status LED 3 | Output |
| P0.24 | CAN1 TXD1 | CAN1 transmit signal to CAN transceiver | CAN peripheral |
| P0.25 | CAN1 RXD1 | CAN1 receive signal from CAN transceiver | CAN peripheral |
| P0.27 | AD0.0 | LM35 analog output (ADC channel 0) | Analog input |
| P0.28 | AD0.1 | Potentiometer wiper (ADC channel 1) | Analog input |

### Node B – CAN, UART and Dashboard LED Connections

| LPC2129 pin | Peripheral / function | Connected component / purpose | Direction |
|---|---|---|---|
| P0.0 | TXD0 | UART0 transmit to serial terminal | Output |
| P0.1 | RXD0 | UART0 receive from serial terminal | Input |
| P0.14 | GPIO | Headlight status LED | Output |
| P0.15 | GPIO | Indicator status LED | Output |
| P0.16 | GPIO | Central-lock status LED | Output |
| P0.24 | CAN1 TXD1 | CAN1 transmit signal to CAN transceiver | CAN peripheral |
| P0.25 | CAN1 RXD1 | CAN1 receive signal from CAN transceiver | CAN peripheral |

### CAN Bus Wiring

| Node A CAN transceiver | Node B CAN transceiver | Connection |
|---|---|---|
| CANH | CANH | Connect together |
| CANL | CANL | Connect together |
| GND | GND | Common ground |
| TXD | LPC2129 CAN1 RXD1 (P0.25) | Transceiver logic input from MCU CAN TXD1 should be wired according to the transceiver's TXD pin |
| RXD | LPC2129 CAN1 TXD1 (P0.24) | Transceiver logic output to MCU CAN RXD1 |

**Note:** The transceiver's TXD/RXD labels are from the transceiver's perspective. Follow the module datasheet and board schematic for the exact wiring. Use proper CAN bus termination at the two physical ends of the bus.

### Pin Mapping Notes

- The source code defines HC-SR04 `TRIG` as bit 8 and `ECHO` as bit 9 of `IOPIN0`, corresponding to P0.8 and P0.9.
- The source configures EINT1, EINT2 and EINT0 on P0.14, P0.15 and P0.16 respectively.
- Node A drives status LEDs on P0.17, P0.18 and P0.19.
- Node B drives dashboard LEDs on P0.14, P0.15 and P0.16.
- ADC channel 0 and channel 1 are used in the Node A application for temperature and speed inputs respectively. On LPC2129 these correspond to P0.27 (AD0.0) and P0.28 (AD0.1).
- CAN1 uses P0.24 (TXD1) and P0.25 (RXD1). The supplied CAN initialization explicitly sets the P0.25 pin-selection bit; verify that P0.24 is configured for CAN1 TXD1 in the final hardware project and board setup.
- The supplied source defines P0.9 as the HC-SR04 Echo input, but the Echo pulse measurement loop is commented out in the shown `get_distance_cm()` implementation. Verify this before claiming a fully working ultrasonic measurement.

## Communication Configuration

| Parameter | Configuration |
|---|---|
| Microcontroller | LPC2129 ARM7 |
| CAN controller | CAN1 |
| CAN baud rate | 125 kbps |
| CAN identifier used | `0x100` |
| CAN data length | 8 bytes |
| UART interface | UART0 |
| UART baud rate | 9600 bps |

## Software Requirements

- Keil µVision 5
- Flash Magic
- Serial terminal application
- Embedded C toolchain / compiler for LPC2129

## Working Principle

1. Node A initializes the ADC, CAN1, UART0, timers, GPIO and external interrupts.
2. The LM35 and potentiometer provide analog inputs that are converted using the ADC.
3. The ultrasonic sensor interface is used for distance-based fuel-level estimation.
4. External interrupt events update the switch-status flags.
5. Node A packs the acquired values and switch flags into CAN message data and transmits the frame with identifier `0x100`.
6. Node B receives the CAN frame and extracts the transmitted values.
7. Node B prints the received vehicle information through UART0 and updates the dashboard LEDs based on the received switch flags.

## Repository Structure

```text
ARM7-Automotive-Instrument-Cluster/
├── Node_A/
│   ├── main.c
│   ├── adc.c
│   ├── can1_driver.c
│   ├── ultrasonic.c
│   ├── uart0_driver.c
│   ├── Externalinterrupt.c
│   ├── delay.c
│   └── header.h
├── Node_B/
│   ├── main_nodeB.c
│   ├── can1_driver.c
│   ├── uart0_driver.c
│   └── header.h
├── Documentation/
│   └── Project_Report.pdf
├── README.md
└── .gitignore
```

Adjust the folder and file names to match the actual files added to this repository.

## Applications

- Automotive dashboard and instrument-cluster prototypes
- CAN-based embedded communication
- Vehicle parameter monitoring
- Embedded sensor interfacing and GPIO control

## Future Enhancements

- Add CAN receive interrupt handling on Node B.
- Add sensor fault detection and CAN communication error reporting.
- Add warning alerts for high temperature and low fuel level.
- Extend the system to support additional vehicle control nodes.
- Improve the dashboard display with an LCD or graphical display.

  ## Authors

- M. Anjali
- V. Srinija
- M. UdayaKumar Reddy
- Z. Samarth Sagar

## Acknowledgement

This project was developed as a hands-on embedded systems project using the LPC2129 ARM7 microcontroller, Embedded C, sensor interfacing, external interrupts, UART and CAN communication.


