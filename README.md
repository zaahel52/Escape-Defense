# Escape-Defense
Autonomous quadcopter for flight analysis

Build an autonomous quadcopter on ArduPilot that flies a waypoint mission at a constant height above ground, with a custom Python companion script that monitors flight telemetry, enforces a safety rule I designed, and logs every flight for analysis. 

## Safety measure:
Abort and return to homebase if battery cannot last for the remaining route.

ArduPilot's built-in battery failsafes trigger on fixed thresholds. 
This script is predictive: it estimates the energy needed to finish the route and fly home. 
It also compares it to what is left in the battery.

## Safety Design (draft):
1. Inputs: current position, remaining waypoints, ground speed, current draw, remaining battery.
2. Estimate energy needed for remaining route plus return leg to home.
3. Compare to remaining battery, with a safety margin (value TBD from flight data).
4. If remaining energy is insufficient, command return-to-home and log the reason.

## Status:
Planning. Parts to be ordered Dec 29. Build and first flights in January.

## Roadmap:
- [x] Define project goal and safety rule
- [ ] Choose and order hardware
- [ ] Assemble and bench test
- [ ] Simulate companion script (SITL)
- [ ] First manual flights
- [ ] First autonomous waypoint mission
- [ ] Safety script tested in flight
- [ ] Flight logging and analysis
- [ ] Write-up and demo video

## Tools:
ArduPilot, Python, pymavlink

## Hardware
TBD

