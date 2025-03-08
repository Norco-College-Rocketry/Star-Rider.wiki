# IDs
| ID | P&ID Label | Comment |
| --- | --- | --- |
| 0x30 | PT1-T | Oxidizer PT |
| 0x31 | PT2-T | Fuel PT |
| 0x32 | PT-S | Fill Supply PT |
| 0x33 | PT1-E | Chamber PT |
| 0x34 | PT2-E | Injector PT |
| 0x60 | FV4-E | Emergency dump valve |
| 0x61 | FV1-E | Main oxidizer valve |
| 0x62 | FV2-E | Main fuel valve |
| 0x63 | FV3-E | Vent valve |
| 0x64 | FV-S | Fill supply valve |
| 0x70 | TT-T | Vent TT |
| 0x71 | TT-E | Chamber TT |
| 0x400 |  | Proxy Box
| 0x401 | | Sensor controller 1
| 0x402 | | Sensor controller 2
| 0x403 | | Sensor controller 3
| 0x404 | | Sensor controller 4
| 0x405 | | Servo controller 1
| 0x406 | | Servo controller 2
| 0x407 | | Servo controller 3
| 0x408 | | Sensor controller 4
| 0x409 | | Sensor controller 5

# Telemetry Packets (`0x10`)
All telemetry packets are marked with the `0x10` packet type.

| Packet Type | Values |
| --- | --- |
| `0x10` | voltage, temperature, pressure, etc (float) |

# Command Packets (`0x20`-`0x2F`)

## LED (`0x21`)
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