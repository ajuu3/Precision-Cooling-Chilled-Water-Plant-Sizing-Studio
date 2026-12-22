# Chilled-Water (CHW) Loop Hydraulics & Pump Sizing — Step 2
**Project:** 100 kW Server Room Precision Cooling, Chilled-Water (CHW) Loop & Commissioning Submittal  
**Carried Forward from Step 1:**  
- **Total Design Cooling Load ($\dot{Q}_{\text{design}}$):** `127.49 kW` (`36.25 TR` — Tons of Refrigeration)  
- **Total Supply Airflow ($\dot{V}_{\text{sup}}$):** `7.93 m³/s` (`16,803 CFM`, or `~18,480 CFM` with 10% contingency)  
- **Chilled-Water Supply / Return ($T_{\text{CHWS}} / T_{\text{CHWR}}$):** `7.0 °C / 12.0 °C` ($\Delta T_w = 5.0\text{ K}$)  

---

## 0. Full Forms & Basics Glossary (Step 2)
- **CHW / CHWS / CHWR:** Chilled Water / Chilled Water Supply / Chilled Water Return
- **L/s:** Liters per second (`1000 L = 1 m³`)
- **GPM:** US Gallons per Minute (`1 L/s = 15.8503 GPM`)
- **DN:** *Diamètre Nominal* (Nominal Pipe Diameter in millimeters, e.g., `DN 80` $\approx$ 3-inch pipe)
- **NPS:** Nominal Pipe Size (inch system, e.g., `3"`)
- **ID:** Inside Diameter (actual inner bore where water flows)
- **Sch 40:** Schedule 40 (standard wall thickness for carbon steel pipes)
- **Head ($H$):** Pressure expressed as height of a water column in **meters (m)** (`1 bar` $\approx$ `10.2 m` of water head)
- **Darcy–Weisbach Equation:** Standard physics equation for friction pressure loss in pipes
- **NPSH:** Net Positive Suction Head (checks whether water at the pump inlet will boil/cavitate)
- **VFD:** Variable Frequency Drive (electronic speed controller for electric pump/fan motors)
- **CRAH:** Computer Room Air Handler

---

## 1. CRAH Unit Split (`N + 1` Redundancy)
- Rather than relying on one giant unit, we split the room cooling across **`2 Active + 1 Standby` (`2 + 1`) CRAH units** (`3` total units installed).
- Each CRAH unit handles `50%` of the design load during normal operation:
  - Cooling Capacity per Unit: `127.49 kW ÷ 2 ≈ 63.75 kW` (`18.1 TR`)
  - Airflow per Unit (with 10% contingency): `~9,240 CFM` (`4.36 m³/s`)
  - If any 1 CRAH fails or enters maintenance, the standby unit starts automatically (`100%` backup).

---

## 2. Step 2 Calculation Log (Work-in-Progress)

### Part A — Main Header Chilled-Water Flow Rate ($\dot{m}_w$, $\dot{V}_w$) [Completed & Verified]
*(Water constants: specific heat $c_{p,w} = 4.186\text{ kJ/(kg}\cdot\text{K)}$, density $\rho_w = 1000\text{ kg/m³}$, $\Delta T_w = 12.0 - 7.0 = 5.0\text{ K}$)*
1. **Mass Flow Rate ($\dot{m}_w$):**
   $\dot{m}_w = \dfrac{127.49}{4.186 \times 5.0} =$ **`6.091 kg/s`** (`6.091 L/s`)
2. **Hourly Flow ($\text{m³/hr}$):**
   `6.091 × 3.6 =` **`21.93 m³/hr`**
3. **US Gallons per Minute (GPM):**
   `6.091 × 15.8503 =` **`96.54 GPM`**
4. **Branch Flow per Active CRAH Unit (2 active units):**
   $\dot{V}_{\text{branch}} = 6.091 \div 2 =$ **`3.046 L/s`** (`48.27 GPM`)

### Part B — Main Header Pipe Sizing & Velocity Check [Completed & Verified]
*(Practical ASHRAE chilled-water pipe velocity range: **`1.2 m/s – 2.4 m/s`** — too slow wastes money on oversized pipes; too fast causes pipe erosion, noise, and huge pump power!)*

Use $v = \dfrac{\dot{V}_w\text{ (m³/s)}}{A}$, where $\dot{V}_w = 0.006091\text{ m³/s}$ and cross-sectional area $A = \dfrac{\pi \cdot D_{\text{ID}}^2}{4}$:

- **Option 1 — `DN 50` (2" Sch 40 Steel, $D_{\text{ID}} = 0.0525\text{ m}$):** Area $A = 0.002165\text{ m²}$ → $v =$ **`2.81 m/s`** *(Too fast — exceeds `2.4 m/s`, causes noise & high friction)*
- **Option 2 — `DN 65` (2.5" Sch 40 Steel, $D_{\text{ID}} = 0.0627\text{ m}$):** Area $A = 0.003088\text{ m²}$ → $v =$ **`1.97 m/s`** *(Acceptable, but higher friction loss)*
- **Option 3 — `DN 80` (3" Sch 40 Steel, $D_{\text{ID}} = 0.0779\text{ m}$):** Area $A = 0.004766\text{ m²}$ → $v =$ **`1.28 m/s`** *(**Selected** — comfortably inside `1.2 – 2.4 m/s`, quiet, and cuts pumping energy!)*
- **Active CRAH Branch Pipes (carrying `0.003046 m³/s` each):** **`DN 50` (2" Sch 40)** → $v = 0.003046 \div 0.002165 =$ **`1.41 m/s`** *(Ideal)*

### Part C — Loop Friction Head Loss & Commercial Pump Sizing [Completed & Verified]
*(Important closed-loop rule: Static elevation height = **`0 m`** because water going up in the supply pipe is balanced by water coming down in the return pipe! The pump only overcomes friction + equipment pressure drops along the longest **"index circuit"**.)*

**1. Index Circuit Piping & Equipment Head Losses (given `DN 80` Header + `DN 50` Index Branch):**
- **Darcy–Weisbach Pipe Friction Formula:** $h_f = f \cdot \dfrac{L}{D_{\text{ID}}} \cdot \dfrac{v^2}{2g}$ and Fittings Loss: $h_{\text{fit}} = \sum K \cdot \dfrac{v^2}{2g}$ (where $g = 9.81\text{ m/s²}$)
  - `DN 80` Main Header (`L = 60 m`, $D_{\text{ID}} = 0.0779\text{ m}$, $f = 0.0215$, $\sum K = 13.0$, $v = 1.28\text{ m/s}$):
    - Straight pipe friction $h_{f,\text{header}} =$ **`1.38 m`**
    - Fittings loss $h_{\text{fit,header}} =$ **`1.09 m`**
  - `DN 50` Index CRAH Branch (`L = 16 m`, $D_{\text{ID}} = 0.0525\text{ m}$, $f = 0.0234$, $\sum K = 4.4$, $v = 1.41\text{ m/s}$):
    - Straight pipe friction $h_{f,\text{branch}} =$ **`0.72 m`**
    - Fittings loss $h_{\text{fit,branch}} =$ **`0.44 m`**
- **Equipment Pressure Drops (Vendor Datasheets, converted via `1 bar = 100 kPa ≈ 10.2 m` head):**
  - Air-Cooled Chiller Evaporator (`45 kPa`): `4.60 m`
  - CRAH Cooling Coil (`35 kPa`): `3.60 m`
  - 2-Way Modulating Control Valve + Balancing Valve (`40 kPa`): `4.10 m`

**2. Total Pump Duty Head ($H_{\text{total}}$) & Motor Power:**
- **Raw Total Head ($H_{\text{raw}}$):** `1.38 + 1.09 + 0.72 + 0.44 + 4.60 + 3.60 + 4.10 =` **`15.93 m`**
- **Design Pump Head (+15% safety margin):** `15.93 × 1.15 =` **`18.32 m`**
- **Hydraulic Power ($P_{\text{hyd}}$):** `(1000 × 9.81 × 0.006091 × 18.32) ÷ 1000 =` **`1.095 kW`**
- **Pump Shaft Power ($P_{\text{shaft}}$ at $\eta_{\text{pump}} = 68\%$ Best Efficiency Point):** `1.095 ÷ 0.68 =` **`1.61 kW`** → **Selected Standard IEC Motor Size:** **`2.2 kW`** *(since `1.61 kW > 1.5 kW`, stepping up to `2.2 kW` avoids motor overload!)*

**3. Commercial Pump Selection Reference:**
- **Selected Model:** **KSB Etanorm 50-32-160 (2-Pole / ~2900 RPM, EN 733 End-Suction Centrifugal Pump, `2.2 kW` motor)** in **`1 + 1` (`N + 1`) Variable Frequency Drive (VFD)** configuration (`21.93 m³/hr` @ `18.32 m` head). *(Why not Grundfos TP 50-180? Its curve drops to ~10–12 m at 22 m³/hr, falling short of our loop head!)*
