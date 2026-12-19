# Escape-Defense
Autonomous quadcopter for flight analysis

Build an autonomous quadcopter on ArduPilot that flies a waypoint mission at a constant height above ground, with a custom Python companion script that monitors flight telemetry, enforces a safety rule I designed, and logs every flight for analysis. 

Safety measure: abort and return to homebase if battery cannot last for the remaining route.
