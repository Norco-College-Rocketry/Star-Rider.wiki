# Telemetry Packets (`0x10`)
All telemetry packets are marked with the `0x10` packet type. The Telemetry Type indicates the nature of the telemetry data (e.g. pressure, voltage, etc.).

## Voltage (`0x01`)
| Packet Type | P&ID Controller Label  | Telemetry Type | Values |
| --- | --- | --- | --- |
| `0x10` | ex. `03` | `0x01` | voltage (float, V) |

## Pressure (`0x02`)
| Packet Type | P&ID Controller Label | Telemetry Type | Values |
| --- | --- | --- | --- |
| `0x10` | ex. `01` | `0x02` | pressure (float, psi) |

# Command Packets (`0x20`)

## Valve (`0x02`)
| Packet Type | Command Type | P&ID Controller Label | Position |
| --- | --- | --- | --- |
| `0x20` | `0x02` | ex. `01` | `0` or `1` (close or open, respectively) |