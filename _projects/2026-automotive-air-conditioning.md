---
layout: project
title: Automotive Air-Conditioning Refrigerant Comparison
description: Comparing R-134a and R-1234yf at the same automotive cooling capacity.
technologies:
  - Thermodynamics
  - Vapor-compression refrigeration
featured: true
image: /assets/images/ac-cycle.png
imagealt: Hand-drawn refrigeration cycle showing components, states, and energy transfers.
---

## Project overview

For this MAE 2210 project, I evaluated how switching a car air-conditioning system from R-134a to R-1234yf would affect compressor sizing, power consumption, and refrigerant flow. Both cycles were evaluated at 6.50 kW of cooling, a 5°C evaporator temperature, a 50°C condenser temperature, and a compressor isentropic efficiency of 0.75.

The analysis assumes steady operation, negligible pressure losses, saturated vapor entering the compressor, saturated liquid leaving the condenser, and isenthalpic expansion. I used the R-134a baseline supplied in the handout and the supplied R-1234yf saturation tables.

![Automotive air-conditioning cycle]({{ '/assets/images/ac-cycle.png' | relative_url }})

*Figure 1. Automotive vapor-compression cycle and specified operating conditions.*

## A. Operating pressures

The compressor pressure ratio is r<sub>p</sub> = P<sub>2</sub>/P<sub>1</sub>, using absolute pressures.

**Property table lookups.** The R-1234yf Temperature Table gives saturation pressures of 3.73075 bar absolute at 5°C and 13.023 bar absolute at 50°C. Both temperatures are tabulated directly.

- Evaporator pressure: P<sub>1</sub> = P<sub>4</sub> = 3.73075 bar absolute.
- Condenser pressure: P<sub>2</sub> = P<sub>2s</sub> = P<sub>3</sub> = 13.023 bar absolute.
- Compressor pressure ratio: 13.023 / 3.73075 = **3.49**, compared with **3.64** for R-134a.

## B. Refrigerant states

**Property table lookups.** The subscripts f and g denote saturated liquid and saturated vapor, respectively.

| Temperature | h<sub>f</sub> (kJ/kg) | h<sub>g</sub> (kJ/kg) | s<sub>f</sub> (kJ/(kg·K)) | s<sub>g</sub> (kJ/(kg·K)) | v<sub>g</sub> (m³/kg) |
|---|---:|---:|---:|---:|---:|
| 5°C | 206.51 | 366.52 | — | 1.5987 | 0.048235 |
| 50°C | 269.85 | 391.98 | 1.2312 | 1.6092 | — |

**States 1 and 3.** At the compressor inlet, the 5°C saturated-vapor row gives h<sub>1</sub> = 366.52 kJ/kg, s<sub>1</sub> = 1.5987 kJ/(kg·K), and v<sub>1</sub> = 0.048235 m³/kg. At the condenser outlet, the 50°C saturated-liquid enthalpy is h<sub>3</sub> = 269.85 kJ/kg.

The saturated-mixture relations used below are

> h = h<sub>f</sub> + x(h<sub>g</sub> − h<sub>f</sub>)  
> s = s<sub>f</sub> + x(s<sub>g</sub> − s<sub>f</sub>)

Rearranging gives the quality equations

> x<sub>4</sub> = (h<sub>4</sub> − h<sub>f</sub>)/(h<sub>g</sub> − h<sub>f</sub>)  
> x<sub>2s</sub> = (s<sub>1</sub> − s<sub>f</sub>)/(s<sub>g</sub> − s<sub>f</sub>)

**State 4.** Throttling gives h<sub>4</sub> = h<sub>3</sub> = 269.85 kJ/kg. This lies between the saturated-liquid and saturated-vapor enthalpies at 5°C, so the outlet is a saturated mixture. Interpolation gives

> x<sub>4</sub> = (269.85 − 206.51) / (366.52 − 206.51) = **0.39585**.

**State 2s.** Isentropic compression gives s<sub>2s</sub> = s<sub>1</sub> = 1.5987 kJ/(kg·K). At the condenser pressure, 1.2312 < 1.5987 < 1.6092 kJ/(kg·K), so the ideal outlet is inside the saturation dome. Interpolating first for vapor quality and then for enthalpy gives

> x<sub>2s</sub> = (1.5987 − 1.2312) / (1.6092 − 1.2312) = **0.97222**.  
> h<sub>2s</sub> = 269.85 + 0.97222(391.98 − 269.85) = **388.5875 kJ/kg**.

**State 2.** Rearranging the compressor efficiency equation gives

> h<sub>2</sub> = h<sub>1</sub> + (h<sub>2s</sub> − h<sub>1</sub>) / η<sub>c</sub>  
> h<sub>2</sub> = 366.52 + (388.5875 − 366.52) / 0.75 = **395.9433 kJ/kg**.

The actual outlet is superheated because its enthalpy exceeds the saturated-vapor value of 391.98 kJ/kg at the condenser pressure.

| State | P (bar abs) | Temperature or phase | h (kJ/kg) | Other properties |
|---|---:|---|---:|---|
| 1 | 3.73075 | 5°C, saturated vapor | 366.52 | s = 1.5987 kJ/(kg·K), v = 0.048235 m³/kg |
| 2s | 13.023 | 50°C, saturated mixture | 388.59 | s = 1.5987 kJ/(kg·K), x = 0.97222 |
| 2 | 13.023 | Superheated vapor | 395.94 | — |
| 3 | 13.023 | 50°C, saturated liquid | 269.85 | — |
| 4 | 3.73075 | 5°C, saturated mixture | 269.85 | x = 0.39585 |

## C. System performance

The general equations are shown before the numerical substitutions. Enthalpy in kJ/kg multiplied by mass flow in kg/s gives power in kW.

| Quantity | Equation | Substitution | Result |
|---|---|---|---:|
| Refrigeration effect | q<sub>e</sub> = h<sub>1</sub> − h<sub>4</sub> | 366.52 − 269.85 kJ/kg | 96.67 kJ/kg |
| Mass flow | ṁ = Q̇<sub>e</sub>/q<sub>e</sub> | 6.50 kJ/s ÷ 96.67 kJ/kg | 0.06724 kg/s |
| Compressor power | Ẇ<sub>c</sub> = ṁ(h<sub>2</sub> − h<sub>1</sub>) | 0.0672391(395.9433 − 366.52) | 1.9784 kW |
| Cooling COP | COP = Q̇<sub>e</sub>/Ẇ<sub>c</sub> | 6.50/1.9784 | 3.2855 |
| Condenser heat rejection | Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ<sub>c</sub> | 6.50 + 1.9784 kW | 8.4784 kW |
| Inlet volume flow | V̇<sub>1</sub> = ṁv<sub>1</sub> | 0.0672391 kg/s × 0.048235 m³/kg | 0.0032433 m³/s |

Multiplying the inlet volume flow by 3600 s/h gives **11.676 m³/h**.

As an independent energy check,

> Q̇<sub>c</sub> = ṁ(h<sub>2</sub> − h<sub>3</sub>)  
> Q̇<sub>c</sub> = 0.0672391(395.9433 − 269.85) = **8.4784 kW**

This agrees with Q̇<sub>e</sub> + Ẇ<sub>c</sub>.

## D. Comparison and engineering discussion

For any compared quantity Y,

> Percent change = [Y(R-1234yf) − Y(R-134a)]/Y(R-134a) × 100%

The compressor inlet volume flow is

> V̇ = η<sub>v</sub>V<sub>d</sub>N

At fixed speed and volumetric efficiency,

> V<sub>d,yf</sub>/V<sub>d,134a</sub> = V̇<sub>yf</sub>/V̇<sub>134a</sub>  
> Displacement ratio = 11.6758/10.19 = **1.1458**

The required compressor displacement therefore increases by **14.58%**.

Percent changes use the supplied R-134a baseline and unrounded R-1234yf results. For example, the mass-flow change is (0.0672391 − 0.05031) / 0.05031 × 100% = 33.65%. The inlet volume-flow change is (11.6758 − 10.19) / 10.19 × 100% = 14.58%.

| Quantity | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 | 0% |
| Evaporator pressure (bar abs) | 3.626 | 3.73075 | +0.10475 bar (+2.89%) |
| Condenser pressure (bar abs) | 13.189 | 13.023 | −0.166 bar (−1.26%) |
| Compressor pressure ratio | 3.64 | 3.49 | −4.10% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.18% |
| Refrigerant mass flow (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | See note below |
| Compressor power (kW) | 1.79 | 1.9784 | +10.52% |
| Cooling COP | 3.63 | 3.2855 | −9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.4784 | +2.27% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.676 | +14.58% |
| Required compressor displacement relative to baseline | 1.0000 | 1.1458 | +14.58% |

The discharge enthalpies are listed for completeness. Compressor work is compared using the enthalpy rise within each cycle because the property tables can use different reference points.

R-1234yf absorbs less heat per kilogram in the evaporator, so the required mass flow increases by 33.65% at the same cooling capacity. The compressor inlet volume flow also increases. At fixed speed and volumetric efficiency, the displacement ratio equals the inlet volume-flow ratio, 11.6758 / 10.19 = 1.1458. The compressor therefore needs about 14.6% more displacement per revolution. Compressor power rises by about 0.19 kW, lowering the cooling COP and increasing condenser heat rejection.

The expansion valve must pass more refrigerant even though the pressure drop across it decreases from 9.563 to 9.29225 bar. The valve sizing or calibration should be checked for the new refrigerant and operating conditions. Selecting a valve opening would require valve-specific flow data.