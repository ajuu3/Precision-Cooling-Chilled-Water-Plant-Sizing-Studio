# Engineering Design Basis — Step 1
**Project:** 100 kW Server Room Precision Cooling, Chilled-Water (CHW) Loop & Commissioning Submittal  
**Location Basis:** Dammam, Kingdom of Saudi Arabia (KSA) — Hot-Climate Case Study  
**Standards Referenced:**  
- **ASHRAE:** American Society of Heating, Refrigerating and Air-Conditioning Engineers  
- **ASHRAE TC 9.9:** Technical Committee 9.9 (Thermal Guidelines for Data Processing Environments)  
- **ASHRAE Handbook – Fundamentals:** Climatic Design Data  

---

## 0. Full Forms & Basics Glossary (Quick Reference)
- **HVAC:** Heating, Ventilation, and Air Conditioning
- **DB:** Dry-Bulb Temperature (normal thermometer air temperature)
- **WB:** Wet-Bulb Temperature (temperature with a wet wick; shows moisture/evaporation capacity of air)
- **MCWB / MCDB:** Mean Coincident Wet-Bulb / Mean Coincident Dry-Bulb (average WB happening at peak DB, or vice versa)
- **RH:** Relative Humidity (how full of water vapor the air is, `0%` to `100%`)
- **DP:** Dew Point (temperature where water vapor begins condensing into liquid droplets)
- **WMO:** World Meteorological Organization (weather station ID)
- **CRAH:** Computer Room Air Handler (chilled-water fan-coil unit built specifically for server rooms)
- **AHU:** Air Handling Unit (standard comfort air-conditioning unit used in offices/malls)
- **CHW / CHWS / CHWR:** Chilled Water / Chilled Water Supply / Chilled Water Return
- **IT:** Information Technology (the server racks inside the room)
- **UPS:** Uninterruptible Power Supply (backup battery/power electronics unit)
- **OA:** Outdoor Air (filtered fresh air brought in from outside)
- **ACH:** Air Changes per Hour (how many full room volumes of air are replaced per hour)
- **EC Fan:** Electronically Commutated Fan (high-efficiency variable-speed fan)
- **SHR:** Sensible Heat Ratio (`Sensible Heat ÷ Total Heat`)
- **TR:** Ton of Refrigeration (`1 TR = 3.517 kW` of cooling)
- **CFM:** Cubic Feet per Minute (`1 m³/s = 2118.88 CFM`)
- **N + 1 Redundancy:** Required `N` units running plus `1` extra spare unit so failure of one unit causes zero downtime
- **Sensible Heat:** Heat that changes **temperature only** (servers, lights, walls)
- **Latent Heat:** Hidden heat stored in **water vapor/humidity** (people sweating/breathing, humid outdoor air)

---

## 1. Outdoor Design Conditions (Dammam — King Fahd International Airport, WMO: 404150)
- **0.4% Annual Cooling Design:** `46.0 °C` Dry-Bulb (DB) / `20.9 °C` Mean Coincident Wet-Bulb (MCWB)  
  *(Meaning: Only `0.4%` of hours in a typical year—about 35 hours—are hotter than `46.0 °C`.)*
- **0.4% Evaporation Peak:** `28.8 °C` Wet-Bulb (WB) / `34.3 °C` Mean Coincident Dry-Bulb (MCDB)  
  *(Why this matters: Because Dammam is coastal and hits high humidity peaks alongside Saudi water scarcity, we choose an **Air-Cooled Chiller** instead of a Water-Cooled Cooling Tower.)*

## 2. Indoor Environmental Targets (ASHRAE TC 9.9 Class A1/A2 Recommended)
- **Recommended Server Inlet Envelope:** `18.0 °C – 27.0 °C` Dry-Bulb (DB), `40% – 60%` Relative Humidity (RH) (maximum `15.0 °C` Dew Point)
- **Selected Design Setpoints:**
  - **Cold-Aisle Supply Air Temperature ($T_{\text{sup}}$):** `22.0 °C` Dry-Bulb, `50%` Relative Humidity (RH)
  - **Hot-Aisle Return Air Temperature ($T_{\text{ret}}$):** `34.0 °C` Dry-Bulb ($\Delta T_{\text{air}} = 12.0\text{ K}$ temperature rise across the server racks)

## 3. Room Geometry & Load Inputs
- **Server Room Dimensions:** `10.0 m × 8.0 m × 3.5 m` (Floor Area = `80.0 m²`, Room Volume = `280.0 m³`)
- **Envelope (Walls, Roof, Floor) Conduction Inputs ($\dot{Q} = U \cdot A \cdot \Delta T$):**
  - *West Exterior Wall:* `10.0 m × 3.5 m = 35.0 m²`, heat transfer coefficient $U = 0.45\text{ W/(m²·K)}$, equivalent solar+ambient temperature difference $\Delta T_{\text{equiv}} = 24.0\text{ K}$
  - *Exposed Roof:* `10.0 m × 8.0 m = 80.0 m²`, $U = 0.35\text{ W/(m²·K)}$, $\Delta T_{\text{equiv}} = 26.0\text{ K}$
  - *3 Interior Partition Walls:* `(10.0 × 3.5) + 2 × (8.0 × 3.5) = 91.0 m²`, $U = 1.2\text{ W/(m²·K)}$, $\Delta T = 2.0\text{ K}$ (adjacent air-conditioned corridor)
  - *Floor:* `80.0 m²`, $U = 1.2\text{ W/(m²·K)}$, $\Delta T = 2.0\text{ K}$
- **Information Technology (IT) Equipment Load (100% Sensible Heat):** `100.0 kW` (20 server racks × 5.0 kW/rack)
- **Uninterruptible Power Supply (UPS) Heat Loss (100% Sensible Heat):** `6.0 kW`
- **Lighting Load (100% Sensible Heat):** `12 W/m²` over `80.0 m²`
- **Occupancy (Intermittent Maintenance):** `2 engineers` (`75 W` sensible heat + `55 W` latent heat per person)
- **Positive-Pressurization Outdoor Air (OA):** `0.3` Air Changes per Hour (ACH) to keep dust out
- **Safety / Fan Factors:** Add `5%` Computer Room Air Handler (CRAH) Electronically Commutated (EC) fan motor heat on sensible load, plus `10%` design contingency on total cooling capacity

## 4. Chilled-Water (CHW) Loop Baseline (Used in Step 2)
- **Chilled-Water Supply / Return Temperatures ($T_{\text{CHWS}} / T_{\text{CHWR}}$):** `7.0 °C / 12.0 °C` ($\Delta T_{\text{w}} = 5.0\text{ K}$)  
  *(Optimization note for Step 2: We will also check `10 °C / 16 °C` elevated chilled water, which improves chiller efficiency in hot climates.)*
- **Redundancy Philosophy:** `N + 1` Computer Room Air Handler (CRAH) units & `N + 1` Variable-Speed Chilled-Water (CHW) Pumps

---

## 5. Step 1 Calculation Log (Work-in-Progress)

### Part A — Envelope Conduction Load ($\dot{Q}_{\text{env}}$) [Worked Example]
- West Exterior Wall: `0.45 × 35.0 × 24.0 = 378.0 W = 0.378 kW`
- Roof: `0.35 × 80.0 × 26.0 = 728.0 W = 0.728 kW`
- 3 Interior Walls: `1.2 × 91.0 × 2.0 = 218.4 W = 0.2184 kW`
- Floor: `1.2 × 80.0 × 2.0 = 192.0 W = 0.192 kW`
- **Total Envelope Heat ($\dot{Q}_{\text{env}}$):** **`1.516 kW`** (100% Sensible)

### Part B — Internal Heat Load ($\dot{Q}_{\text{int}}$) [Completed & Verified]
- Information Technology (IT) Racks: `100.0 kW` (Sensible)
- Uninterruptible Power Supply (UPS): `6.0 kW` (Sensible)
- Lighting (`12 W/m² × 80.0 m² = 960 W`): `0.960 kW` (Sensible)
- People Sensible (`2 × 75 W = 150 W`): `0.150 kW` (Sensible)
- People Latent (`2 × 55 W = 110 W`): `0.110 kW` (Latent)
- **Total Internal Sensible:** **`107.11 kW`**
- **Total Internal Latent:** **`0.110 kW`**

### Part C — Outdoor Air (OA) Flow Rate [Completed & Verified]
- Volume Flow per Hour: `0.3 ACH × 280.0 m³ = 84.0 m³/hr`
- Volume Flow per Second ($\dot{V}_{\text{OA}}$): `84.0 ÷ 3600 = 0.02333 m³/s`
- Mass Flow ($\dot{m}_{\text{OA}}$ with $\rho_{\text{air}} = 1.2\text{ kg/m³}$): `0.02333 × 1.2 = 0.0280 kg/s`

### Part D — Outdoor Air (OA) Heat Load & Psychrometrics [Completed & Verified]
- **Humidity Ratio ($\omega$, kg of water vapor per kg of dry air):**
  - Indoor Target (`22.0 °C` DB, `50%` RH): $\omega_{\text{room}} = 0.00821\text{ kg/kg}$
  - Dammam Peak Dry Day (`46.0 °C` DB, `20.9 °C` MCWB): $\omega_{\text{OA,dry}} = 0.00513\text{ kg/kg}$ *(drier than room → no dehumidification load)*
  - Dammam Coastal Humid Peak (`34.3 °C` DB, `28.8 °C` WB): $\omega_{\text{OA,humid}} = 0.02288\text{ kg/kg}$ *(nearly 3× indoor moisture!)*
- **1. Outdoor Air Sensible Load (`46.0 °C` Peak Day):**
  $\dot{Q}_{\text{OA,sens}} = 0.0280 \times 1.005 \times (46.0 - 22.0) = \mathbf{0.675\text{ kW}}$
- **2. Outdoor Air Latent Load (`28.8 °C` Wet-Bulb Humid Peak Day):**
  $\dot{Q}_{\text{OA,lat}} = 0.0280 \times 2501 \times (0.02288 - 0.00821) = \mathbf{1.027\text{ kW}}$
- **3. Outdoor Air Sensible Load (`34.3 °C` Humid Day):**
  $\dot{Q}_{\text{OA,sens,humid}} = 0.0280 \times 1.005 \times (34.3 - 22.0) = \mathbf{0.346\text{ kW}}$

### Part E — Total Cooling Capacity, Sensible Heat Ratio (SHR) & Supply Airflow [Verified]
*(Using conservative worst-case Sensible from the `46 °C` day + worst-case Latent from the `28.8 °C` WB humid day)*
1. **Total Raw Sensible Load:** $\dot{Q}_{\text{env}} + \dot{Q}_{\text{int,sens}} + \dot{Q}_{\text{OA,sens}} = 1.516 + 107.11 + 0.675 =$ **`109.30 kW`**
2. **Add `5%` CRAH Fan Heat:** `109.30 × 1.05 =` **`114.77 kW`**
3. **Total Latent Load:** $\dot{Q}_{\text{int,lat}} + \dot{Q}_{\text{OA,lat}} = 0.110 + 1.027 =$ **`1.137 kW`**
4. **Total Raw Cooling Load:** `114.77 + 1.137 =` **`115.90 kW`**
5. **Sensible Heat Ratio (SHR):** `114.77 ÷ 115.90 =` **`0.990`** *(99% sensible — confirms high-sensible CRAH units are required rather than standard comfort AHUs)*
6. **Add `10%` Design Contingency:** `115.90 × 1.10 =` **`127.49 kW`** (`127.49 ÷ 3.517 =` **`36.25 TR`**)
7. **Required Supply Airflow ($\dot{V}_{\text{sup}}$):**
   $\dot{V}_{\text{sup}} = \dfrac{114.77}{1.2 \times 1.005 \times 12.0} =$ **`7.93 m³/s`** (`7.93 × 2118.88 =` **`16,803 CFM`**)
