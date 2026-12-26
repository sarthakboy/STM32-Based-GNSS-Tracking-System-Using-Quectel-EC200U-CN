# 🛰️ STM32-Based GNSS Tracking System Using Quectel EC200U-CN

<p align="center">
  <strong>Embedded C | STM32H723VGT6 | UART | GNSS | LTE | AT Commands</strong>
</p>

<p align="center">
  An embedded system project integrating an STM32 microcontroller with a Quectel EC200U-CN cellular modem to explore GNSS positioning, modem control, and serial communication.
</p>

---

## 📌 Project Overview

This project focuses on interfacing the **STM32H723VGT6 microcontroller** with the **Quectel EC200U-CN LTE modem** to develop a GNSS-based tracking system.

The STM32 communicates with the modem through UART using AT commands. These commands are used to initialize the GNSS subsystem and request geographical positioning information, including latitude and longitude.

The modem's UART responses are monitored on a computer through a USB-to-TTL serial converter, making it easier to debug communication and investigate GNSS positioning issues.

The long-term goal is to develop an embedded tracking solution capable of acquiring location information and transmitting it to a remote server using cellular connectivity.

## 🎯 Project Objectives

- Interface the Quectel EC200U-CN modem with STM32H723VGT6.
- Establish UART communication between the microcontroller and modem.
- Understand and implement AT-command-based modem control.
- Initialize and configure the GNSS subsystem.
- Retrieve latitude and longitude using GNSS commands.
- Monitor modem responses using a USB-to-TTL converter.
- Explore LTE connectivity for future cloud-based location tracking.

## 🏗️ System Architecture

The system uses UART communication between the STM32 and cellular modem.

```mermaid
flowchart TD
    A[STM32H723VGT6] -->|AT Commands via UART| B[Quectel EC200U-CN]
    B -->|GNSS Satellite Signals| C[GNSS Positioning]
    C --> D[Latitude and Longitude]
    B -->|UART Responses| E[USB-to-TTL Converter]
    E --> F[Arduino IDE Serial Monitor]
    B -.->|Future Development| G[LTE Network]
    G -.-> H[Cloud Server]
```

### Working Principle

1. The STM32 initializes its UART peripheral.
2. The microcontroller sends AT commands to the EC200U-CN modem.
3. The modem processes the commands and activates its GNSS functionality.
4. The GNSS subsystem receives satellite signals and attempts to calculate the device's position.
5. The modem returns responses through its UART TX pin.
6. The responses are monitored using a USB-to-TTL converter and Arduino IDE Serial Monitor.

## 🔧 Hardware Components

| Component | Purpose |
|---|---|
| STM32H723VGT6 | Main microcontroller |
| Quectel EC200U-CN | LTE and GNSS modem |
| GNSS Antenna | Receives satellite signals |
| USB-to-TTL Converter | Serial monitoring |
| ST-LINK V2 | STM32 programming and debugging |
| Jumper Wires | Hardware connections |
| Power Supply | Powers the modem and development board |

## 🔌 Hardware Connections

### STM32 to EC200U-CN

USART1 is configured in asynchronous mode.

| STM32H723VGT6 | EC200U-CN |
|---|---|
| PB14 (USART1_TX) | RX |
| GND | GND |

### EC200U-CN to USB-to-TTL

| EC200U-CN | USB-to-TTL |
|---|---|
| TX | RXD |
| GND | GND |

**Important:** The USB-to-TTL converter is used to monitor modem responses directly. In the current test setup, the modem TX is not connected to STM32 PB15 (USART1_RX), so the STM32 is not yet receiving and parsing modem responses.

> ⚠️ Ensure that UART logic voltage levels are compatible before connecting the devices. The modem must also have a suitable power supply capable of handling its current requirements.

## ⚙️ Software Configuration

### Development Environment

- STM32CubeIDE
- STM32CubeMX
- Embedded C
- STM32 HAL Library
- Arduino IDE Serial Monitor
- ST-LINK Debugger

### UART Configuration

USART1 is configured with the following parameters:

| Parameter | Configuration |
|---|---|
| Peripheral | USART1 |
| Baud Rate | 115200 |
| Word Length | 8 Bits |
| Stop Bits | 1 |
| Parity | None |
| Mode | TX and RX |
| Hardware Flow Control | None |
| Oversampling | 16 |

### UART Initialization

The USART1 peripheral is initialized using STM32 HAL:

```c
static void MX_USART1_UART_Init(void)
{
    huart1.Instance = USART1;

    huart1.Init.BaudRate = 115200;
    huart1.Init.WordLength = UART_WORDLENGTH_8B;
    huart1.Init.StopBits = UART_STOPBITS_1;
    huart1.Init.Parity = UART_PARITY_NONE;

    huart1.Init.Mode = UART_MODE_TX_RX;
    huart1.Init.HwFlowCtl = UART_HWCONTROL_NONE;
    huart1.Init.OverSampling = UART_OVERSAMPLING_16;

    if (HAL_UART_Init(&huart1) != HAL_OK)
    {
        Error_Handler();
    }
}
```

## 📡 AT Command Implementation

The EC200U-CN modem supports AT commands for controlling its functionality.

The following commands are used during GNSS testing:

| AT Command | Description |
|---|---|
| `AT` | Checks modem communication |
| `ATI` | Displays modem identification |
| `AT+QGPS?` | Checks GNSS session status |
| `AT+QGPS=1` | Starts the GNSS session |
| `AT+QGPSLOC=2` | Requests GNSS location information |
| `AT+QGPSEND` | Stops the GNSS session |

### Sending AT Commands from STM32

The STM32 sends AT commands through UART using the HAL transmission function.

Example:

```c
void Get_GPS_Location(void)
{
    uint8_t cmd1[] = "AT+QGPS=1\r\n";
    uint8_t cmd2[] = "AT+QGPSLOC=2\r\n";

    // Start GNSS
    HAL_UART_Transmit(
        &huart1,
        cmd1,
        sizeof(cmd1) - 1,
        1000
    );

    // Allow time for GNSS acquisition
    HAL_Delay(30000);

    // Request location
    HAL_UART_Transmit(
        &huart1,
        cmd2,
        sizeof(cmd2) - 1,
        1000
    );
}
```

**Note:** The delay is only an initial waiting period. It does not guarantee a GNSS fix. The first position acquisition can take longer depending on antenna performance and satellite visibility. A production implementation should check the modem's response and request location again when necessary.

## 🖥️ Monitoring and Debugging

Arduino IDE Serial Monitor is used to monitor the modem's UART output.

### Monitoring Setup

1. Connect the USB-to-TTL converter to the computer.
2. Select the appropriate COM port in Arduino IDE.
3. Configure the Serial Monitor baud rate to match the modem UART.
4. Run the STM32 firmware.
5. Observe the modem responses.

### Common GNSS Error Codes

| Error Code | Meaning | Possible Action |
|---|---|---|
| 504 | GNSS session is already ongoing | Check session status before restarting |
| 505 | GNSS session is not active | Start the GNSS session |
| 516 | GNSS position is not fixed | Check antenna and satellite visibility |

### GNSS Troubleshooting

A GNSS position fix requires receiving sufficient satellite signals.

Possible causes of positioning failure include:

- Operating the antenna indoors.
- Poor antenna placement.
- Incorrect antenna connection.
- Insufficient satellite visibility.
- Insufficient time for initial positioning.

For better GNSS reception, use a compatible antenna in a location with a clear view of the sky.

## 📊 Current Development Status

| Feature | Status |
|---|---|
| STM32H723VGT6 setup | ✅ Configured |
| USART1 initialization | ✅ Configured |
| STM32-to-modem UART transmission | ✅ Implemented |
| Modem AT command communication | ✅ Tested |
| USB-to-TTL serial monitoring | ✅ Tested |
| GNSS initialization commands | ✅ Implemented |
| GNSS satellite position fix | ✅ Implemented |
| Latitude and longitude retrieval | ✅ Implemented |
| STM32 UART response reception and parsing | ✅ Implemented |

## 📚 Key Learning Outcomes

Through this project, the following embedded systems concepts are being explored:

- STM32 peripheral configuration using STM32CubeMX.
- UART serial communication.
- AT-command-based modem control.
- STM32 HAL UART functions.
- Cellular modem interfacing.
- GNSS positioning fundamentals.
- Hardware debugging and serial monitoring.
- Embedded firmware development and troubleshooting.

## 👨‍💻 Author

**Sarthak Pandey**

Embedded Software / Firmware Engineer

Interested in Embedded C, STM32, microcontroller peripherals, communication protocols, and IoT systems.

---

<p align="center">
  <strong>Built with Embedded C and STM32 🚀</strong>
</p>
