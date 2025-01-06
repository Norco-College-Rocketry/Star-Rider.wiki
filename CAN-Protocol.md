# Telemetry Packets
All telemetry packets are marked with the `0x10` packet type. The Telemetry Type indicates the nature of the telemetry data (e.g. pressure, voltage, etc.).


## Voltage
| P&ID Controller Label | Packet Type | Telemetry Type | Values |
| --- | --- | --- | --- |
| ex. `03` | `0x10` | `0x01` | voltage (float, V) |

## Pressure
| P&ID Controller Label | Packet Type | Telemetry Type | Values |
| --- | --- | --- | --- |
| ex. `01` | `0x10` | `0x02` | pressure (float, psi) |

# Command Packets

## Valve
| P&ID Controller Label | Command Type | Position |
| --- | --- | --- |
| ex. `01` | `0x02` | `0` or `1` (close or open, respectively) |