# Seplos BMS Integration for Home Assistant Wiki

## Table of Contents

- [Introduction](#introduction)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

---

### Introduction

Welcome to the Seplos BMS integration for Home Assistant. This integration provides support for interfacing with the Seplos Battery Management System (BMS) via RS485-USB or other connection methods.

---

### Installation

The Seplos BMS integration can be installed using HACS or by manually adding it to your Home Assistant configuration.

#### Using HACS (Home Assistant Community Store):

1. Ensure that you have HACS installed. If not, follow the [HACS installation guide](https://hacs.xyz/docs/installation/installation).
2. Search for "Seplos BMS" in the Integrations section.
3. Click on it and then press the "INSTALL" button.
4. Restart Home Assistant after installation.

#### Manual Installation:

1. Clone or download this repository.
   ```bash
   git clone https://github.com/flip555/seplos_bms_ha.git

2. Copy the seplos_bms_ha directory from the cloned repository to your custom_components directory in your Home Assistant 
   configuration directory.
3. Restart Home Assistant.

---

### Configuration

markdown
After successfully installing the integration, it's time to set it up.

1. Navigate to **Configuration** > **Integrations** in your Home Assistant UI.
2. Click on the **"+"** button to add a new integration.
3. Search for "Seplos BMS" and select it.
4. You will be prompted to select a connection source: either "ESPHome device" or "RS485-USB".

   - For **ESPHome device**: Simply select it and proceed. (Further details or steps related to ESPHome setup can be mentioned if needed.)

   - For **RS485-USB**:
     1. Enter the USB port details. A common format is `/dev/ttyUSBX`, where `X` is a digit. However, this integration supports a more elaborate format like `/dev/serial/by-id/usb-FTDI_FT232R_USB_UART_A9VNHRLH-if00-port0`.
     2. Ensure the USB device is connected to the Home Assistant server and the user Home Assistant runs as has appropriate permissions to access it.
     3. Click on "Submit".

5. Once the integration is successfully set up, you should see the Seplos BMS entities in the Home Assistant UI.


---

### Usage

Information on how to use the integration once it's set up. For instance, what entities or services are available? How can users read telemetry data, alarm data, etc.?

---

### Troubleshooting

Common issues and their resolutions. For example:
- Invalid USB Port: Ensure the port starts with "/dev/ttyUSB" and ends with a single digit.
- Other issues that users might encounter.

---

### Contributing

Information on how users can contribute to the project. Direct them to the GitHub issues for bug reports and feature requests. Mention any coding or documentation standards you want to be followed.
