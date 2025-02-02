# IDs
| ID | P&ID Label | Comment |
| --- | --- | --- |
| 0x030 | PT-02 | Oxidizer PT |
| 0x031 | PT-01 | Fuel PT |
| 0x032 |  | Fill PT |
| 0x033 |  | Chamber PT |
| 0x034 |  | Injector PT |
| 0x035 |  | Vent TT |
| 0x036 |  | Chamber TT |
| 0x060 | FV-04 | Emergency dump valve |
| 0x061 | FV-03 | Main oxidizer valve |
| 0x062 | FV-01 | Main fuel valve |
| 0x063 | FV-02 | Vent valve |
| 0x400 |  | Proxy Box
| 0x401 | | Sensor controller 1
| 0x402 | | Sensor controller 2
| 0x403 | | Sensor controller 3
| 0x404 | | Sensor controller 4

# Telemetry Packets (`0x10`)
All telemetry packets are marked with the `0x10` packet type.

| Packet Type | Values |
| --- | --- |
| `0x10` | voltage, temperature, pressure, etc (float) |

# Command Packets (`0x20`-`0x2F`)

## LED (`0x01`)
| Packet Type | CAN ID | LED State |
| --- | --- | --- |
| `0x21` | uint16 | `0` (on), `1` (off), or `2` (toggle) |

## Valve (`0x22`)
| Packet Type | CAN ID | Position |
| --- | --- | --- |
| `0x22` | uint16 | `0` or `1` (close or open, respectively) |

## PT Calibration (`0x23`)
Commands sensor controller to use one of a set of hard-coded calibration values for a given PT label (as written on the body of the sensor).
| Packet Type | CAN ID | PT Label |
| --- | --- | --- |
| `0x23` | uint16 | `1`, `2`, `3`, `4`, or `5` |

## Controller Mode (`0x24`)
Changes the sensor controller conversion mode to voltage, pressure, pressure with calibration equation, and temperature.
| Packet Type | CAN ID | Mode |
| --- | --- | --- |
| `0x24` | uint16 | `0` (Voltage), `1` (Pressure), `2` (Calibrated Pressure), `3` (Temperature) |