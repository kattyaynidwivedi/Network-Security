# Network Security Simulations

This repository contains educational Python scripts demonstrating network flooding techniques. These scripts simulate **TCP SYN Flood** and **UDP Flood** attacks, designed to help network administrators and security enthusiasts understand the mechanics of Denial of Service (DoS) attacks and test network defense mechanisms.

> **⚠️ Disclaimer:** These scripts are strictly for educational and testing purposes. Do not use them against any network or system without explicit, authorized permission. The authors are not responsible for any misuse or damage caused by these tools.

## Features

*   **TCP SYN Flood Simulation (`SYN_FLOOD.py`)**: Simulates a basic SYN flood attack by rapidly sending TCP connection attempts without completing the handshake.
*   **UDP Flood Simulation (`UDP_FLOOD.py`)**: Demonstrates a UDP flood by sending high volumes of UDP packets with random payloads to a target IP and port.
*   **Wireshark Analysis Guides**: Each script provides terminal output guiding how to filter and observe the simulated attack traffic in Wireshark.

## Prerequisites

*   Python 3.x

## Usage

### TCP SYN Flood Simulation

The `SYN_FLOOD.py` script attempts to overwhelm the target port with TCP connection requests.

```bash
python SYN_FLOOD.py --target <IP_ADDRESS> --port <PORT> --count <NUMBER_OF_PACKETS>
```

**Arguments:**
*   `--target`: Target IP address (default: `127.0.0.1`)
*   `--port`: Target port (default: `80`)
*   `--count`: Number of connection attempts to make (default: `10000`)

**Example:**
```bash
python SYN_FLOOD.py --target 127.0.0.1 --port 8080 --count 5000
```

### UDP Flood Simulation

The `UDP_FLOOD.py` script sends random UDP payloads to the specified target.

```bash
python UDP_FLOOD.py --target <IP_ADDRESS> --port <PORT> --count <NUMBER_OF_PACKETS> --size <PAYLOAD_SIZE>
```

**Arguments:**
*   `--target`: Target IP address (default: `127.0.0.1`)
*   `--port`: Target port (0 for random ports, default: `80`)
*   `--count`: Number of packets to send (default: `100000`)
*   `--size`: Payload size in bytes (default: `1024`)

**Example:**
```bash
python UDP_FLOOD.py --target 127.0.0.1 --port 0 --count 50000 --size 512
```

## Security & Ethics

These scripts include a built-in warning when targeting non-localhost (127.0.0.1) addresses. Always ensure you are working in an isolated lab environment or have written consent before performing network stress tests.
