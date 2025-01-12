# Telemetry Packets (`0x10`)
All telemetry packets are marked with the `0x10` packet type. The Telemetry Type indicates the nature of the telemetry data (e.g. pressure, voltage, etc.).

## Voltage (`0x01`)
| Packet Type | P&ID Controller Label | P&ID Transmitter Label | Telemetry Type | Values |
| --- | --- | --- | --- | --- |
| `0x10` | ex. `03` | ex. `02` | `0x01` | voltage (float, V) |

## Pressure (`0x02`)
| Packet Type | P&ID Controller Label | P&ID Transmitter Label | Telemetry Type | Values |
| --- | --- | --- | --- | --- |
| `0x10` | ex. `01` | ex. `02` | `0x02` | pressure (float, psi) |

## Temperature (`0x03`)
| Packet Type | P&ID Controller Label | P&ID Transmitter Label | Telemetry Type | Values |
| --- | --- | --- | --- | --- |
| `0x10` | ex. `01` | ex. `02` | `0x03` | temperature (float, C) |

## Weight (`0x04`)
| Packet Type | P&ID Controller Label | P&ID Transmitter Label | Telemetry Type | Values |
| --- | --- | --- | --- | --- |
| `0x10` | ex. `01` | ex. `02` | `0x04` | weight (float, kg) |

# Command Packets (`0x20`)

## LED (`0x01`)
| Packet Type | Command Type | P&ID Controller Label | LED State |
| --- | --- | --- | --- |
| `0x20` | `0x01` | ex. `01` | `0` (on), `1` (off), or `2` (toggle) |

## Valve (`0x02`)
| Packet Type | Command Type | P&ID Controller Label | Position |
| --- | --- | --- | --- |
| `0x20` | `0x02` | ex. `01` | `0` or `1` (close or open, respectively) |

## PT Calibration (`0x03`)
Commands sensor controller to use one of a set of hard-coded calibration values for a given PT.
| Packet Type | Command Type | P&ID Controller Label | PT Label |
| --- | --- | --- | --- |
| `0x20` | `0x03` | ex. `01` | `1`, `2`, `3`, `4`, or `5` |

## Controller Mode (`0x04`)
Changes the sensor controller conversion mode to voltage, pressure, pressure with calibration equation, and temperature.
| Packet Type | Command Type | P&ID Controller Label | Mode |
| --- | --- | --- | --- |
| `0x20` | `0x04` | ex. `01` | `0` (Voltage), `1` (Pressure), `2` (Calibrated Pressure), `3` (Temperature) |