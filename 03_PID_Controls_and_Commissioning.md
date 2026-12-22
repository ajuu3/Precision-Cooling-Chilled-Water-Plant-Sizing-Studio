# Piping & Instrumentation Diagram (P&ID), Controls & Commissioning — Step 3
**Project:** 100 kW Server Room Precision Cooling, Chilled-Water (CHW) Loop & Commissioning Submittal  
**Carried Forward from Steps 1 & 2:**  
- **Cooling Capacity:** `127.49 kW` (`36.25 TR`) | **Airflow:** `16,803 CFM` across `2 + 1` CRAH Units  
- **Water Duty:** `6.091 L/s` (`21.93 m³/hr` / `96.54 GPM`) @ `18.32 m` head across `1 + 1` **KSB Etanorm 50-32-160 (`2.2 kW` + VFD)** Pumps  
- **Piping:** `DN 80` Main Header, `DN 50` CRAH Branches  

---

## 0. Full Forms & Basics Glossary (Step 3)
- **P&ID:** Piping and Instrumentation Diagram (schematic showing every pipe, valve, machine, and sensor tag)
- **ISA:** International Society of Automation (standard tag letters: `T` = Temperature, `P` = Pressure, `DP` = Differential Pressure, `F` = Flow, `H` = Humidity; `T` at end = Transmitter, `S` = Switch, `G` = Gauge, `CV` = Control Valve)
- **BMS:** Building Management System (central computer brain controlling HVAC, pumps, and alarms)
- **SOO:** Sequence of Operations (step-by-step "if-then" rules programmed into the BMS)
- **VFD:** Variable Frequency Drive (varies motor RPM speed to save electricity)
- **TCV:** Temperature Control Valve (2-way motorized valve modulating chilled water flow into a CRAH coil)
- **DRV / BV:** Double Regulating Valve / Balancing Valve (manual valve set during commissioning to balance flow between branches)
- **NRV:** Non-Return Valve / Check Valve (one-way valve preventing backward water flow)
- **FS:** Flow Switch (safety sensor proving water is actually moving before starting the chiller)
- **DPT:** Differential Pressure Transmitter (measures pressure difference between Supply and Return headers)
- **FAT / SAT:** Factory Acceptance Test / Site Acceptance Test
- **TAB:** Testing, Adjusting, and Balancing (measuring and tuning real water/air flow rates on site)
- **LOTO:** Lockout / Tagout (electrical safety lock procedure before servicing equipment)

---

## 1. AutoCAD P&ID Blueprint (Draw This on One Clean A3 Sheet)

Organize your AutoCAD drawing from **Left (Outdoor Chiller Plant)** to **Right (Server Room CRAHs)**:

1. **Outdoor Air-Cooled Chiller (`CH-01`, ~`130 kW / 37 TR`):**
   - Chilled Water Return (`CHWR`, `12 °C`) enters → Y-Strainer (`STR-01`) + Isolation Butterfly Valve → Chiller Evaporator → **Flow Switch (`FS-01`)** on outlet → Chilled Water Supply (`CHWS`, `7 °C`).
   - Add Temperature Transmitters (`TT-01` supply, `TT-02` return) and Pressure Gauges (`PG-01`, `PG-02`).

2. **Chilled-Water Pumping Station (`1 + 1` Parallel Pumps):**
   - Two parallel **KSB Etanorm 50-32-160 (`2.2 kW`)** pumps (`P-01` Lead, `P-02` Standby), each with Variable Frequency Drive (`VFD-P1`, `VFD-P2`).
   - Order along *each* pump line: Suction Isolation Valve → Y-Strainer → Flexible Connector → Pump → Flexible Connector → **Non-Return Valve (`NRV-01/02`)** → Discharge Isolation Valve + Pressure Gauges.
   - Add **Pressurized Expansion Tank**, **Automatic Air Vent (`AAV`)**, **Pressure Relief Valve (`PRV`)**, and **Makeup Water Line** on the pump suction side.

3. **Distribution Headers (`DN 80` Supply & Return):**
   - Supply header (`7 °C`) and Return header (`12 °C`) running into the server room.
   - Install **Differential Pressure Transmitter (`DPT-01`)** bridged between Supply and Return headers near the farthest `2/3` point of the loop (also add a small **Bypass Valve** at the end for minimum chiller flow protection when all 2-way valves close!).

4. **Server Room Cooling (`2 + 1` CRAH Units on `DN 50` Branches):**
   - Three parallel branches (`CRAH-01`, `CRAH-02`, `CRAH-03`).
   - On *each* branch: Supply Isolation Valve → CRAH Cooling Coil → **2-Way Modulating Control Valve (`TCV-01/02/03`)** → **Double Regulating Balancing Valve (`BV-01/02/03`)** → Return Isolation Valve.
   - Air-side sensors per CRAH/aisle: Supply Air Temp (`TT-A1/A2/A3` @ `22 °C`), Return Air Temp (`TT-R1/R2/R3` @ `34 °C`), and Room Humidity Transmitter (`HT-01` @ `40–60% RH`).

5. **Legend & Title Block (Bottom Right):**
   - Symbol legend (`VFD`, `TT`, `DPT`, `FS`, `TCV`, `NRV`, `BV`), pipe sizes (`DN 80` / `DN 50`), and duty summary (`127.49 kW`, `6.091 L/s`, `18.32 m`).

---

## 2. BMS Sequence of Operations (SOO) [Completed & Verified]

1. **Part-Load Variable Flow Logic (at 3:00 AM when IT load drops from `100 kW` to `50 kW`):**
   - Cold-aisle sensor `TT-A1` drops below `22.0 °C` → `TCV-01` (`2-way valve`) begins to **`close`** (restricts `7 °C` cold water so room doesn't overcool) → header pressure difference measured by `DPT-01` **`rises`** (like pinching a garden hose) → Pump `VFD-P1` **`slows down`** to bring `DPT-01` back to setpoint and save energy!
2. **Chiller Startup & Freeze-Protection Interlock:**
   - **Startup:** If the chiller compressor starts with zero water flow, stagnant water inside the evaporator freezes within seconds and cracks/bursts the evaporator tubes. `FS-01` ("Flow Proven") protects the chiller.
   - **Post-run (`2–3 minutes`):** After the compressor stops, residual sub-zero cold remains in the evaporator heat exchanger; keeping `P-01` running flushes that cold out so standing water doesn't freeze.
3. **`N + 1` Failover & Lead/Lag Rotation:**
   - **Failover triggers:** Loss of `FS-01` flow signal, `VFD-P1` overload/fault alarm, or `DPT-01` low differential pressure despite pump run command auto-trips `P-01` and starts Standby `P-02` (similarly, CRAH fan fault or high `TT-A1` triggers `CRAH-03`).
   - **7-day Lead/Lag rotation:** Equalizes operating hours/wear across both pumps and prevents mechanical seals/bearings on the standby pump from seizing due to sitting idle for months.
4. **High-Humidity / High-Temp Alarm Action:**
   - **If `TT-A1 > 27.0 °C` (ASHRAE TC 9.9 upper recommended limit):** BMS triggers a critical High-Temp alarm, drives active CRAH `TCV` valves `100%` open, ramps EC fans to `100%`, and auto-starts Standby `CRAH-03`.
   - **If `HT-01 > 60% RH`:** BMS triggers a High-Humidity alarm (condensation/corrosion risk on server boards), restricts humid Outdoor Air intake, and activates CRAH dehumidification control.

---

## 3. Site Acceptance Test (SAT) Pre-Commissioning & Commissioning Checklist
*(Standard 6-Stage Field Procedure for Your Submittal Report)*

| Stage | Test / Activity | Pass Criteria (What the Commissioning Engineer Checks) |
| :--- | :--- | :--- |
| **1. Mechanical Flushing & Cleaning** | Dynamic flush of `DN 80 / DN 50` pipes (bypassing chiller & CRAH coils first!) | Strainers clean; zero welding slag/debris before opening coil isolation valves |
| **2. Hydrostatic Pressure Test** | Pressurize piping with water (`1.5×` max working pressure, e.g., `~6 bar` minimum) | Zero pressure drop and zero leaks across flanges/welds over `2–4 hours` |
| **3. Electrical Cold Checks & Bump Test** | Insulation resistance (Megger), LOTO verification, brief 1-second **pump bump test** | Motor rotation direction matches pump casing arrow; VFD & breaker trips verified |
| **4. Instrument Loop & Calibration Check** | Verify `TT-01/02`, `DPT-01`, `FS-01`, `HT-01`, `TCV-01..03` from field to BMS screen | Field gauge matches BMS reading within tolerance (`±0.2 °C`); fail-safe positions verified |
| **5. Water & Air Balancing (TAB)** | Set Balancing Valves (`BV-01..03`) and EC fan speeds using ultrasonic flow meter / balometer | Each active CRAH receives `~3.05 L/s` (`±5%`) and `~9,240 CFM` |
| **6. Live Load-Bank Burn-In & Failover Test** | Run `100 kW` portable resistive load banks inside room; force-fail `P-01` and `CRAH-01` | Supply air holds `22 °C ± 1 °C`; CHWS/CHWR holds `7 °C / 12 °C`; standby starts within `< 15–30 s` |
