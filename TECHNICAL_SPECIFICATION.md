# Victron BLE `discover` and `read` Technical Specification

This document outlines the technical details of the `victron-ble discover` and `victron-ble read` commands, intended to guide a JavaScript implementation of the same functionality.

## 1. Bluetooth LE Scanning

The application uses a Bluetooth LE scanner to find nearby Victron devices. The scanner should be configured to filter for devices that match the following criteria:

*   **Manufacturer ID**: The advertisement data must contain manufacturer-specific data with a company ID of `0x02E1` (Victron Energy B.V.).
*   **Instant Readout Data**: The manufacturer data must start with the byte `0x10`. This indicates that the advertisement contains "Instant Readout" data.

## 2. `discover` Command

The `discover` command continuously scans for Victron devices and prints information about each new device it finds.

### 2.1. Workflow

1.  Start a Bluetooth LE scan, filtering for devices as described in section 1.
2.  For each discovered device, store its address to keep track of seen devices.
3.  If a device is discovered that has not been seen before, print its address and name to the console.

### 2.2. Example Output

```
F8:34:XX:XX:XX:XX BlueSolar Charger MPPT 100/30
F8:34:XX:XX:XX:XY SmartShunt 500A/50mV
```

## 3. `read` Command

The `read` command continuously scans for Victron devices, and for specified devices, it decrypts and parses their "Instant Readout" data, printing the result as a JSON object.

### 3.1. Arguments

The `read` command requires a list of device identifiers, where each identifier is in the format `<device_address>@<advertisement_key>`.

*   `<device_address>`: The Bluetooth LE address of the Victron device.
*   `<advertisement_key>`: A 16-byte (32-character hex string) key used to decrypt the advertisement data.

### 3.2. Workflow

1.  Start a Bluetooth LE scan, filtering for devices as described in section 1.
2.  For each received advertisement, check if the device's address is in the list of devices to read from.
3.  If the device is in the list, proceed with the following steps to decrypt and parse the data.

### 3.3. Data Decryption

The advertisement data is encrypted using AES-128 CTR mode.

1.  **Parse the Advertisement Data**: The raw manufacturer data (excluding the `0x02E1` company ID and the `0x10` prefix) is structured as follows:

| Offset (bytes) | Length (bytes) | Description |
| :--- | :--- | :--- |
| 0-1 | 2 | Model ID (little-endian) |
| 2 | 1 | Readout Type |
| 3-4 | 2 | Initialization Vector (IV) (little-endian) |
| 5+ | variable | Encrypted Data |

2.  **Prepare for Decryption**:
    *   **Key**: The 16-byte advertisement key provided for the device.
    *   **IV**: The 16-byte initialization vector for the CTR mode. The first 2 bytes are the IV from the advertisement data, and the remaining 14 bytes are null bytes.
    *   **Ciphertext**: The encrypted data from the advertisement.

3.  **Check Byte**: The first byte of the encrypted data is a check byte. It must match the first byte of the advertisement key. If it does not, the key is incorrect, and the data cannot be decrypted.

4.  **Decrypt**: Use an AES-128 CTR decryption function with the key, IV, and the ciphertext (excluding the first check byte) to get the decrypted plaintext.

### 3.4. Data Parsing

Once the data is decrypted, it needs to be parsed based on the device type.

1.  **Determine Device Type**: The device type can be determined from the `Model ID` and `Readout Type` fields in the advertisement data.

    *   First, check for specific `Model ID`s that have a fixed device type (e.g., `0xA3A4` is always a `BatterySense`).
    *   If the `Model ID` is not in the override list, use the `Readout Type` to determine the device type. For example, a `Readout Type` of `0x01` indicates a `SolarCharger`.

2.  **Parse Device-Specific Data**: Each device type has a different data format. The decrypted plaintext is a byte array that needs to be parsed field by field. A `BitReader` utility that can read a specific number of bits from the byte array is useful here.

    *   **Example: `SolarCharger` (Readout Type `0x01`)**

| Field | Length (bits) | Type | Scale Factor | Unit |
| :--- | :--- | :--- | :--- | :--- |
| Charge State | 8 | Unsigned Int | 1 | Enum |
| Charger Error | 8 | Unsigned Int | 1 | Enum |
| Battery Voltage | 16 | Signed Int | 0.01 | V |
| Battery Current | 16 | Signed Int | 0.1 | A |
| Yield Today | 16 | Unsigned Int | 10 | Wh |
| Solar Power | 16 | Unsigned Int | 1 | W |
| Load Current | 9 | Unsigned Int | 0.1 | A |

    *   Refer to the Python implementation in `victron_ble/devices/` for the exact data format of each device type.

### 3.5. Device Data Structures

The parsed data should be formatted as a JSON object and printed to the console. The `payload` object will contain the parsed data fields as described below for each device type.

#### 3.5.1. `AcCharger`

| Field | Length (bits) | Type | Scale Factor | Unit |
| :--- | :--- | :--- | :--- | :--- |
| Charge State | 8 | Unsigned Int | 1 | Enum (`OperationMode`) |
| Charger Error | 8 | Unsigned Int | 1 | Enum (`ChargerError`) |
| Output Voltage 1 | 13 | Unsigned Int | 0.01 | V |
| Output Current 1 | 11 | Unsigned Int | 0.1 | A |
| Output Voltage 2 | 13 | Unsigned Int | 0.01 | V |
| Output Current 2 | 11 | Unsigned Int | 0.1 | A |
| Output Voltage 3 | 13 | Unsigned Int | 0.01 | V |
| Output Current 3 | 11 | Unsigned Int | 0.1 | A |
| Temperature | 7 | Unsigned Int | 1 (offset: -40) | °C |
| AC Current | 9 | Unsigned Int | 0.1 | A |

#### 3.5.2. `BatteryMonitor` / `BatterySense`

`BatterySense` shares the same data structure as `BatteryMonitor`.

| Field | Length (bits) | Type | Scale Factor | Unit |
| :--- | :--- | :--- | :--- | :--- |
| Remaining Mins | 16 | Unsigned Int | 1 | min |
| Voltage | 16 | Signed Int | 0.01 | V |
| Alarm Reason | 16 | Unsigned Int | 1 | Enum (`AlarmReason`) |
| Aux Value | 16 | Unsigned Int | varies | V, °C, or none |
| Aux Mode | 2 | Unsigned Int | 1 | Enum (`AuxMode`) |
| Current | 22 | Signed Int | 0.001 | A |
| Consumed Ah | 20 | Unsigned Int | -0.1 | Ah |
| State of Charge | 10 | Unsigned Int | 0.1 | % |

**Note on `Aux Value`**:
- If `Aux Mode` is `STARTER_VOLTAGE`, `Aux Value` is a signed int, scaled by `0.01` to get Volts.
- If `Aux Mode` is `MIDPOINT_VOLTAGE`, `Aux Value` is an unsigned int, scaled by `0.01` to get Volts.
- If `Aux Mode` is `TEMPERATURE`, `Aux Value` is an unsigned int, scaled by `0.01` to get Kelvin.

#### 3.5.3. `DcEnergyMeter`

| Field | Length (bits) | Type | Scale Factor | Unit |
| :--- | :--- | :--- | :--- | :--- |
| Meter Type | 16 | Signed Int | 1 | Enum (`MeterType`) |
| Voltage | 16 | Signed Int | 0.01 | V |
| Alarm Reason | 16 | Unsigned Int | 1 | Enum (`AlarmReason`) |
| Aux Value | 16 | Unsigned Int | varies | V or °C |
| Aux Mode | 2 | Unsigned Int | 1 | Enum (`AuxMode`) |
| Current | 22 | Signed Int | 0.001 | A |

**Note on `Aux Value`**:
- If `Aux Mode` is `STARTER_VOLTAGE`, `Aux Value` is a signed int, scaled by `0.01` to get Volts.
- If `Aux Mode` is `TEMPERATURE`, `Aux Value` is an unsigned int, scaled by `0.01` to get Kelvin.

#### 3.5.4. `DcDcConverter`

| Field | Length (bits) | Type | Scale Factor | Unit |
| :--- | :--- | :--- | :--- | :--- |
| Device State | 8 | Unsigned Int | 1 | Enum (`OperationMode`) |
| Charger Error | 8 | Unsigned Int | 1 | Enum (`ChargerError`) |
| Input Voltage | 16 | Unsigned Int | 0.01 | V |
| Output Voltage | 16 | Signed Int | 0.01 | V |
| Off Reason | 32 | Unsigned Int | 1 | Enum (`OffReason`) |

#### 3.5.5. `Inverter`

| Field | Length (bits) | Type | Scale Factor | Unit |
| :--- | :--- | :--- | :--- | :--- |
| Device State | 8 | Unsigned Int | 1 | Enum (`OperationMode`) |
| Alarm Reason | 16 | Unsigned Int | 1 | Enum (`AlarmReason`) |
| Battery Voltage | 16 | Signed Int | 0.01 | V |
| AC Apparent Power | 16 | Unsigned Int | 1 | VA |
| AC Voltage | 15 | Unsigned Int | 0.01 | V |
| AC Current | 11 | Unsigned Int | 0.1 | A |

#### 3.5.6. `LynxSmartBMS`

| Field | Length (bits) | Type | Scale Factor | Unit |
| :--- | :--- | :--- | :--- | :--- |
| Error Flags | 8 | Unsigned Int | 1 | Raw |
| Remaining Mins | 16 | Unsigned Int | 1 | min |
| Voltage | 16 | Signed Int | 0.01 | V |
| Current | 16 | Signed Int | 0.1 | A |
| IO Status | 16 | Unsigned Int | 1 | Raw |
| Alarm Flags | 18 | Unsigned Int | 1 | Raw |
| State of Charge | 10 | Unsigned Int | 0.1 | % |
| Consumed Ah | 20 | Unsigned Int | 0.1 | Ah |
| Battery Temperature | 7 | Unsigned Int | 1 (offset: -40) | °C |

#### 3.5.7. `OrionXS`

| Field | Length (bits) | Type | Scale Factor | Unit |
| :--- | :--- | :--- | :--- | :--- |
| Device State | 8 | Unsigned Int | 1 | Enum (`OperationMode`) |
| Charger Error | 8 | Unsigned Int | 1 | Enum (`ChargerError`) |
| Output Voltage | 16 | Unsigned Int | 0.01 | V |
| Output Current | 16 | Unsigned Int | 0.1 | A |
| Input Voltage | 16 | Unsigned Int | 0.01 | V |
| Input Current | 16 | Unsigned Int | 0.1 | A |
| Off Reason | 32 | Unsigned Int | 1 | Enum (`OffReason`) |

#### 3.5.8. `SmartBatteryProtect`

| Field | Length (bits) | Type | Scale Factor | Unit |
| :--- | :--- | :--- | :--- | :--- |
| Device State | 8 | Unsigned Int | 1 | Enum (`OperationMode`) |
| Output State | 8 | Unsigned Int | 1 | Enum (`OutputState`) |
| Error Code | 8 | Unsigned Int | 1 | Enum (`ChargerError`) |
| Alarm Reason | 16 | Unsigned Int | 1 | Enum (`AlarmReason`) |
| Warning Reason | 16 | Unsigned Int | 1 | Enum (`AlarmReason`) |
| Input Voltage | 16 | Signed Int | 0.01 | V |
| Output Voltage | 16 | Unsigned Int | 0.01 | V |
| Off Reason | 32 | Unsigned Int | 1 | Enum (`OffReason`) |

#### 3.5.9. `SmartLithium`

| Field | Length (bits) | Type | Scale Factor | Unit |
| :--- | :--- | :--- | :--- | :--- |
| BMS Flags | 32 | Unsigned Int | 1 | Raw |
| Error Flags | 16 | Unsigned Int | 1 | Raw |
| Cell Voltage 1-8 | 7 (x8) | Unsigned Int | special | V |
| Battery Voltage | 12 | Unsigned Int | 0.01 | V |
| Balancer Status | 4 | Unsigned Int | 1 | Enum (`BalancerStatus`) |
| Battery Temperature | 7 | Unsigned Int | 1 (offset: -40) | °C |

**Note on `Cell Voltage`**:
- `0x00` => -infinity (<2.61V)
- `0x7E` => +infinity (>3.85V)
- `0x7F` => Not Available
- Otherwise, `(260 + value) / 100.0` to get Volts.

#### 3.5.10. `SolarCharger`

| Field | Length (bits) | Type | Scale Factor | Unit |
| :--- | :--- | :--- | :--- | :--- |
| Charge State | 8 | Unsigned Int | 1 | Enum (`OperationMode`) |
| Charger Error | 8 | Unsigned Int | 1 | Enum (`ChargerError`) |
| Battery Voltage | 16 | Signed Int | 0.01 | V |
| Battery Current | 16 | Signed Int | 0.1 | A |
| Yield Today | 16 | Unsigned Int | 10 | Wh |
| Solar Power | 16 | Unsigned Int | 1 | W |
| Load Current | 9 | Unsigned Int | 0.1 | A |

#### 3.5.11. `VEBus`

| Field | Length (bits) | Type | Scale Factor | Unit |
| :--- | :--- | :--- | :--- | :--- |
| Device State | 8 | Unsigned Int | 1 | Enum (`OperationMode`) |
| VE.Bus Error | 8 | Unsigned Int | 1 | Raw |
| Battery Current | 16 | Signed Int | 0.1 | A |
| Battery Voltage | 14 | Unsigned Int | 0.01 | V |
| AC In State | 2 | Unsigned Int | 1 | Enum (`ACInState`) |
| AC In Power | 19 | Signed Int | 1 | W |
| AC Out Power | 19 | Signed Int | 1 | W |
| Alarm | 2 | Unsigned Int | 1 | Enum (`AlarmNotification`) |
| Battery Temperature | 7 | Unsigned Int | 1 (offset: -40) | °C |
| State of Charge | 7 | Unsigned Int | 1 | % |

