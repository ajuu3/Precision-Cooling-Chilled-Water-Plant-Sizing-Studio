# 100 kW Server Room Precision Cooling, Chilled-Water (CHW) Loop & Commissioning Project Report

An industry-grade HVAC / MEP engineering design and commissioning package for a **100 kW server room** located in **Dammam, Saudi Arabia** (ASHRAE 0.4% design conditions: `46.0 °C DB / 20.9 °C MCWB`; coastal peak: `28.8 °C WB / 34.3 °C MCDB`).

## Key Engineering Results
- **Cooling Capacity (ASHRAE TC 9.9):** `127.49 kW` (`36.25 TR`) | **Sensible Heat Ratio (SHR):** `0.990` | **Supply Airflow:** `16,803 CFM` (`2 + 1` CRAH Units)
- **Chilled-Water Duty (`7 °C / 12 °C`):** `6.091 L/s` (`21.93 m³/hr` / `96.54 GPM`)
- **Piping & Hydraulics (Darcy–Weisbach):** `DN 80` main header (`1.28 m/s`), `DN 50` CRAH branches (`1.41 m/s`), `15.93 m` raw head → **`18.32 m` design head**
- **Pump Selection:** `1 + 1` (`N + 1`) **KSB Etanorm 50-32-160** (2-Pole, `2.2 kW` IEC motor + VFD)
- **Controls & Commissioning:** P&ID schematic (`DPT-01`, `FS-01`, `TCV`, `BV`, `NRV`), BMS Sequence of Operations, and 6-Stage Site Acceptance Test (SAT) Checklist

## Files in This Repository
- [`04_Engineering_Project_Report.pdf`](04_Engineering_Project_Report.pdf) — Complete 4-page Engineering Design & Commissioning Project Report
- [`DataCenter_Cooling_Sizing_Calculator.html`](DataCenter_Cooling_Sizing_Calculator.html) — Interactive browser-based thermal load, pipe velocity, Darcy–Weisbach head loss, and IEC motor sizing calculator
- [`03_PID_Reference_Diagram.pdf`](03_PID_Reference_Diagram.pdf) / [`03_PID_Reference_Diagram.png`](03_PID_Reference_Diagram.png) — A3 P&ID schematic with symbol/text legend and title block
- [`01_Design_Basis.md`](01_Design_Basis.md) — Step 1 climatic basis, psychrometrics, and thermal load log
- [`02_CHW_Hydraulics_and_Pumps.md`](02_CHW_Hydraulics_and_Pumps.md) — Step 2 chilled-water flow, pipe comparison, and pump sizing log
- [`03_PID_Controls_and_Commissioning.md`](03_PID_Controls_and_Commissioning.md) — Step 3 AutoCAD P&ID guide, BMS Sequence of Operations, and SAT checklist
