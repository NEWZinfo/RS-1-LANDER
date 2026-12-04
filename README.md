RS-1 LANDER 
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
RS-1 Lander is an autonomous vertical-landing mini rocket prototype built to land safely on uneven, sloped ground while recycling its own engine waste heat into electricity to power its onboard flight computer.
======================================================================================================================================================================================================================================================================================

WHY I BUILT THIS

Vertical-landing rockets and planetary landers usually need flat concrete pads—if they land on rocks or steep slopes, they tip over. At the same time, electric ducted fans (EDFs) and rocket motors lose a huge amount of energy as heat while draining onboard batteries fast.

I wanted to solve both problems in one compact, low-cost testbed while learning real aerospace hardware engineering from scratch: designing my own flight controller PCB, modeling a 2-axis gimbal and self-leveling landing legs in CAD, and writing C++ stabilization firmware.


HOW IT WORKS

- Custom Flight Controller PCB (hardware/pcb/): Built around an ESP32-S3 microcontroller, an MPU-6050 6-axis IMU, and a TF-Luna LiDAR altimeter. Uses separate power rails so heavy servo motor spikes don't reset the flight processor mid-air.

- 2-Axis Thrust-Vectoring Gimbal (hardware/cad/): A 3D-printed dual-ring gimbal driven by two MG90S metal-gear servos that tilts a 70mm Electric Ducted Fan (EDF) using a real-time PID control loop to keep the rocket balanced upright without fixed fins.

- Smart Terrain-Adapting Landing Legs: Four servo-actuated landing legs with foot-contact limit switches. The moment a foot touches uneven ground, the flight computer reads the IMU tilt angle and adjusts individual leg lengths in milliseconds so the rocket stays level.

- Thermoelectric Waste-Heat Harvester: SP1848-27145 TEG modules mounted between the hot EDF motor casing and an external heatsink convert wasted heat (Seebeck effect) through a DC-DC boost converter to help power the 5V avionics rail.


REPOSITORY STRUCTURE

RS-1-Lander/
  firmware/ - C++ flight control, sensor filter, PID loop, and leg-leveling code
  hardware/
    cad/ - 3D printable STL & STEP files (gimbal, airframe, landing legs)
    pcb/ - KiCad schematic, PCB layout, and Gerber files
  images/ - 3D renders, schematics, and build progress photos
  BOM.csv - Full Bill of Materials with sourcing links and prices
  JOURNAL.md - Chronological engineering logbook and hour tracker
  README.md - Project overview


PARTS SUMMARY

Full links and pricing are listed in BOM.csv.
- Brain & Sensors: ESP32-S3, MPU-6050 IMU, TF-Luna LiDAR
- Propulsion: 70mm 4S/6S EDF, 80A ESC, and LiPo Battery
- Actuation: 6x MG90S Metal-Gear Micro Servos (2 for gimbal, 4 for legs) and 4x Micro Limit Switches
- Waste-Heat Power: 2x SP1848-27145 TEG Modules, Aluminum Heatsinks, and 0.9V-5V Boost Converter
- Frame: Custom 2-layer PCB, 3D-printed structural parts, and Carbon fiber/PVC body tube


BUILD LOG & PROGRESS

I am logging all my CAD iterations, PCB routing notes, physics math, and test runs in JOURNAL.md.


SAFETY NOTES

All motor testing is done on a static test stand or a tethered outdoor rig with a wireless kill-switch that cuts throttle immediately if the rocket tilts past 40 degrees.
