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

### Via HACS (Home Assistant Community Store) as a Custom Repository
1. Make sure [HACS](https://hacs.xyz/) is installed.
2. Head over to the HACS Integrations page.
3. Tap on the three dots in the upper right corner and pick "Custom repositories".
4. Plug in the URL `https://github.com/flip555/seplos_bms_ha` and opt for `Integration` in the category dropdown.
5. Hit "Add".
6. You'll now find `Seplos BMS HA` in the Integrations list within HACS. Simply install it.

### Manual Installation
1. Either clone this repo or grab the zip.
2. Transfer the `seplos_bms_ha` folder from the repository into the `custom_components` directory within your Home Assistant configuration.
3. Give Home Assistant a quick restart.

---

### Configuration

After successfully installing the integration, it's time to set it up.

1. Navigate to **Configuration** > **Integrations** in your Home Assistant UI.
2. Click on the **"+"** button to add a new integration.
3. Search for "Seplos BMS" and select it.
4. You will be prompted to select a connection source: "RS485-USB".

   - For **RS485-USB**:
     1. Enter the USB port details. A common format is `/dev/ttyUSBX`, where `X` is a digit. However, this integration also supports a more elaborate format like `/dev/serial/by-id/usb-FTDI_FT232R_USB_UART_A9VNHRLH-if00-port0`.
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
