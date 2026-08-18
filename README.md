# magnus-squilla-sounding-rocket
[![LASC 2026](https://img.shields.io/badge/Competition-LASC%202026-blue.svg)](https://lasc.space/)
[![Category](https://img.shields.io/badge/Category-1km%20SRAD%20Solid%20Propulsion-orange.svg)]()

Technical design and flight report for **Magnus Squilla** (Mission #77), developed by **Orbit NITT** (National Institute of Technology, Tiruchirappalli) for the 2026 Latin American Space Challenge.

📄 **[Download / View Full Technical Report (PDF)](./Mission%2077%20-%20Magnus%20Squilla%20-%20Mission%20Report.pdf)**

---

## Mission Overview
- **Mission Name:** Magnus Squilla (2.732 m length, 138 mm diameter, 18.66 kg wet mass)
- **Target Apogee:** 1,000 m AGL (1 km SRAD Solid Propulsion Category)
- **Propulsion:** Custom SRAD L-Class Solid Rocket Motor (*RAFAE v2*, KNSB propellant, 3100 Ns total impulse)
- **Payload:** *Sanctus Bovis* CanSat (Descent dynamics & oscillation analysis)
- **Avionics & GNC:** Teensy 4.1 flight controller, 5-state Extended Kalman Filter (EKF), LoRa telemetry
- **Recovery:** Single-event semi-ellipsoidal parachute deployed via CO2 gas piston mechanism

---

## Subsystems Summary
* **Aerostructures:** G10 fiberglass airframe, Al 6061-T6 swept fins (Flutter FoS > 2.9)
* **Propulsion:** 4-grain BATES KNSB motor, AISI 6150 steel CD nozzle, Al 6061-T6 casing
* **Avionics:** Real-time sensor fusion (BMP388, MPU6050, NEO-6M), interrupt-driven architecture
* **Recovery:** Pressure-actuated mechanical CO2 puncher, nylon shock absorption harness
```[cite: 1]
