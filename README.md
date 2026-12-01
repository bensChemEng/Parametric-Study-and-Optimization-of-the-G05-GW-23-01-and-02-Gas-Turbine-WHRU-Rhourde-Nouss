[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

# Parametric Study and Optimization of the G05-GW-23-01 and 02 Gas-Turbine Waste Heat Recovery Units (WHRU) from Booster Gas Compressors (Excel), Rhourde-Nouss

**Rhourde-Nouss's Natural Gas Central Processing Facility, Southeastern Algeria**

<p align="center">
  <img src="images/figure1_whru_schematic.png" alt="Schematic view of the G05-GW-23-01 and 02 Waste Heat Recovery Units" width="900">
  <br>
  <em>Figure 1: G05-GW-23-01 and 02 Waste Heat Recovery Units from Booster Gas Compressors, schematic view (not to scale).</em>
</p>



> This repository is only a preview of some results from the model developed in Excel (no workbook is attached).

## Contents

- [Overview](#overview)
- [Methods](#methods)
- [Key Results](#key-results)
  - [1 - Gas flow rate](#1---gas-flow-rate-variation)
  - [2 - Oil flow rate](#2---oil-flow-rate-variation)
  - [3 - Gas inlet temperature](#3---gas-inlet-temperature-variation)
  - [4 - Reference temperature T0](#4---reference-temperature-t0-variation)
  - [5 - Oil pressure drop](#5---oil-pressure-drop-variation)
  - [Sensitivity summary](#sensitivity-summary)
- [Tools](#tools)
- [Skills](#skills)
- [Notes](#notes)

## Overview

The waste heat recovery units (WHRU) G05-GW-23-01 and 02 recover heat from the exhaust of the gas turbines that drive the booster gas compressors at the Rhourde-Nouss central processing facility. In each WHRU the hot flue gas heats the heating-oil loop that supplies the regenerator column reboilers of the acid gas removal unit (AGRU).

This project is an Excel model of the WHRU that evaluates, for the installed exchanger (fixed geometry), how the operating parameters affect:

- the **exergy destruction** rate, Ė_destruction (kW),
- the **exergy efficiency**, η_ex (%),
- the **thermal efficiency**, η_Th (%).

Five one-at-a-time parametric studies were run around a common base case: exhaust gas flow rate, heating oil flow rate, exhaust gas inlet temperature, reference (ambient) temperature T0, and oil-side pressure drop ΔP. For every case the heat transfer problem was solved with the ε-NTU method, and the exergy balance and efficiencies were evaluated from the resulting temperatures and pressures. The exergy-based optimization of the operating parameters, which builds on these results, will be added later.

**Main findings**

- Exergy destruction is driven by the transferred duty and by the gas-to-oil temperature gap: it rises by about 44% over the gas flow range and by about 46% over the gas inlet temperature range.
- Thermal efficiency is almost insensitive to the oil flow rate and to the oil ΔP (+0.2 points over the whole range). The gas is the minimum-capacity stream and the effectiveness is already close to 0.98.
- The reference temperature T0 has the strongest effect on both efficiencies (η_ex falls by 10.8 points and η_Th rises by 5.7 points between 5 and 45 °C), but it is a change of reference state and not a change of the unit's behavior.
- Lower oil flow (lower ΔP) slightly improves the exergy efficiency, at the cost of a higher oil outlet temperature.

## Methods

### Base case

All studies vary a single parameter and keep every other input at the base-case value below.

| Input | Base value |
|---|---|
| Exhaust gas flow rate | 28.25 kg/s |
| Exhaust gas inlet temperature | 570 °C (843.15 K) |
| Heating oil flow rate | 202.78 kg/s |
| Heating oil inlet temperature | 141 °C |
| Oil-side pressure drop | 80 kPa |
| Reference (ambient) temperature T0 | 25 °C (298.15 K) |

### Heat transfer model (ε-NTU)

For every case the following chain is recalculated (the gas stream is the minimum heat-capacity-rate stream):

$$C_g = \dot m_g\,c_{p,g},\qquad C_o = \dot m_o\,c_{p,o},\qquad C_r = \frac{C_{min}}{C_{max}}$$

$$\frac{1}{UA} = R_{gas} + R_{wall} + R_{fouling} + R_{oil},\qquad NTU = \frac{UA}{C_{min}}$$

$$Q = \varepsilon\,C_{min}\,\left(T_{g,in} - T_{o,in}\right),\qquad T_{g,out} = T_{g,in} - \frac{Q}{C_g},\qquad T_{o,out} = T_{o,in} + \frac{Q}{C_o}$$

Here ε is the effectiveness obtained from NTU and C_r. The film resistances depend on the flow rate of their own stream, so the gas-side and oil-side coefficients, the overall coefficient and the NTU parameters were recalculated whenever a flow rate changed.

### Performance indicators

**Thermal efficiency**: the duty recovered by the oil divided by the maximum heat the gas could release if it were cooled down to the reference temperature.

$$\eta_{Th} = \frac{Q}{\dot m_g\,c_{p,g}\,\left(T_{g,in} - T_0\right)}$$

For a given oil inlet temperature this efficiency cannot exceed $(T_{g,in} - T_{o,in})/(T_{g,in} - T_0)$, which is about 78.7% at the base case.

**Exergy destruction and exergy efficiency**: stream exergies are thermo-mechanical, with constant specific heats.

$$\dot E_{destruc} = \Delta\dot{E}x_{gas} - \Delta\dot{E}x_{oil} \;(= T_0\,\dot S_{gen}),\qquad \eta_{ex} = \frac{\Delta\dot{E}x_{oil}}{\Delta\dot{E}x_{gas}}$$

$$ex_{gas} = c_{p,g}\left[(T-T_0) - T_0\ln\frac{T}{T_0}\right] + R_{mix}\,T_0\ln\frac{P}{P_0}$$

$$ex_{oil} = c_{p,o}\left[(T-T_0) - T_0\ln\frac{T}{T_0}\right] + \frac{P-P_0}{\rho_{oil}}$$

### Oil pressure drop and oil flow

The exchanger geometry is fixed, so the oil flow follows from the oil-side pressure drop through a power law referenced to the base case:

$$\dot m_{oil} = \dot m_{ref}\left(\frac{\Delta P}{\Delta P_{ref}}\right)^{1/n},\qquad \dot m_{ref} = 202.78\ \text{kg/s},\ \Delta P_{ref} = 80\ \text{kPa},\ n = 2$$

The exponent n = 2 corresponds to fully turbulent flow. The pressure-drop term of the oil exergy, ṁ_oil·ΔP/ρ_oil, is about 20 kW at the base case.

### Study design

| # | Parameter | Range | Base case | Points | Step |
|---|---|---|---|---|---|
| 1 | Exhaust gas flow rate | 22.6 to 33.9 kg/s (−20% to +20%) | 28.25 kg/s | 21 | 0.565 kg/s |
| 2 | Heating oil flow rate | 162.2 to 243.3 kg/s (−20% to +20%) | 202.78 kg/s | 21 | about 4.06 kg/s |
| 3 | Exhaust gas inlet temperature | 520 to 620 °C (−50 K to +50 K) | 570 °C | 21 | 5 K |
| 4 | Reference temperature T0 | 5 to 45 °C (278.15 to 318.15 K) | 25 °C | 21 | 2 K |
| 5 | Oil-side pressure drop ΔP | 35 to 135 kPa (134.1 to 263.4 kg/s) | 80 kPa | 21 | 5 kPa |

What was recalculated in each study:

1. **Gas flow rate**: gas heat capacity rate, gas-side film coefficient and UA, NTU, ε, Q, both outlet temperatures, then exergies and efficiencies.
2. **Oil flow rate**: oil-side internal film coefficient, overall coefficient, NTU parameters, both outlet temperatures, then exergies, energies and efficiencies.
3. **Gas inlet temperature**: the full NTU calculation (Q and both outlet temperatures), then exergies and efficiencies. Gas properties were kept constant over the range.
4. **Reference temperature T0**: only the exergy terms and the efficiency definitions. The heat transfer calculation (UA, ε, Q, outlet temperatures) does not depend on T0, so it was solved once.
5. **Oil pressure drop**: the oil flow from the power law above, then the same chain as in study 2, with the pressure term evaluated at the varied ΔP.

### Consistency checks

- η_Th must stay below the thermodynamic ceiling (T_g,in − T_o,in)/(T_g,in − T0) in every case.
- Ė_destruction = ΔĖx_gas − ΔĖx_oil, and the gas and oil exergy changes were checked for the expected scaling with duty and temperatures.
- Trends were compared with closed-form expectations: η_Th ∝ 1/(T_g,in − T0) at fixed Q, and Ė_destruc linear in T0 with a small constant pressure term.

## Key Results

In every figure the red curve is Ė_destruction (left axis), the blue curve is η_ex and the green curve is η_Th (right axis).

### 1 - Gas flow rate variation

The exhaust gas flow was varied by −20% to +20% around 28.25 kg/s.

<p align="center">
  <img src="images/1_gas_flow_variation.png.png" alt="1 - Gas flow rate variation" width="500">
  <br>
  <em>Figure 1: Exergy Efficiency (η<sub>ex</sub>), Thermal Efficiency (η<sub>Th</sub>) and Exergy Destruction (Ė<sub>destruction</sub>) vs. Exhaust Gas Flow Rate Variation.</em>
</p>

| Point | Gas flow (kg/s) | Ė_destruction (kW) | η_ex (%) | η_Th (%) |
|---|---|---|---|---|
| Beginning (−20%) | 22.6 | 2147.2 | 59.00 | 77.67 |
| Base case | 28.25 | 2630.6 | 59.67 | 77.18 |
| End (+20%) | 33.9 | 3095.0 | 60.30 | 76.64 |

- **Exergy destruction** increases almost linearly (+44% from the lowest to the highest flow). A larger heat duty (about +48%) is exchanged across a similar temperature gap, so more irreversibility is generated. The slope flattens slightly (from 49 to 46 kW per step) as the effectiveness falls.
- **Exergy efficiency** rises slightly (+1.3 points). With the oil flow fixed, the larger duty heats the oil through a wider range, so the oil receives the heat at a higher mean temperature.
- **Thermal efficiency** decreases slightly (−1.0 point). The effectiveness falls from about 0.987 to 0.974 because UA grows more slowly than the gas heat capacity rate.

### 2 - Oil flow rate variation

The heating oil flow was varied by −20% to +20% around 202.78 kg/s, with the oil-side film coefficient recalculated at each flow.

<p align="center">
  <img src="images/2_oil_flow_variation.png.png" alt="2 - Oil flow rate variation" width="500">
  <br>
  <em>Figure 2: Exergy Efficiency (η<sub>ex</sub>), Thermal Efficiency (η<sub>Th</sub>) and Exergy Destruction (Ė<sub>destruction</sub>) vs. Heating Oil Flow Rate Variation.</em>
</p>

| Point | Oil flow (kg/s) | Ė_destruction (kW) | η_ex (%) | η_Th (%) |
|---|---|---|---|---|
| Beginning (−20%) | 162.2 | 2563.4 | 60.67 | 77.06 |
| Base case | 202.78 | 2630.6 | 59.67 | 77.18 |
| End (+20%) | 243.3 | 2676.4 | 58.99 | 77.26 |

- **Exergy destruction** increases slightly (+4.4%) and the curve flattens at high flow. A larger oil flow reduces the oil temperature rise, so the same duty is received at a lower mean oil temperature and the gas-to-oil temperature gap grows.
- **Exergy efficiency** decreases (−1.7 points) for the same reason, with diminishing changes at higher flow.
- **Thermal efficiency** is almost insensitive to the oil flow (+0.2 points). The gas is the minimum-capacity stream and the effectiveness is already close to its limit (about 0.979 to 0.981).

Lowering the oil flow improves the exergy efficiency, but it raises the oil outlet and film temperatures, which are limited by the thermal stability of the oil.

### 3 - Gas inlet temperature variation

The exhaust gas inlet temperature was varied by −50 K to +50 K around 570 °C.

<p align="center">
  <img src="images/3_gas_inlet_temperature_variation.png.png" alt="3 - Gas inlet temperature variation" width="500">
  <br>
  <em>Figure 3: Exergy Efficiency (η<sub>ex</sub>), Thermal Efficiency (η<sub>Th</sub>) and Exergy Destruction (Ė<sub>destruction</sub>) vs. Exhaust Gas Inlet Temperature Variation.</em>
</p>

| Point | Gas inlet T | Ė_destruction (kW) | η_ex (%) | η_Th (%) |
|---|---|---|---|---|
| Beginning (−50 K) | 520 °C (793 K) | 2173.3 | 60.92 | 75.09 |
| Base case | 570 °C (843 K) | 2655.3 | 59.30 | 77.20 |
| End (+50 K) | 620 °C (893 K) | 3162.4 | 57.95 | 78.95 |

- **Exergy destruction** increases by about 46% over the range, and the slope grows with temperature. A hotter gas transfers more heat and widens the temperature gap between the gas and the oil, so more entropy is generated.
- **Exergy efficiency** decreases by about 3 points for the same reason: the heat is delivered across a larger temperature difference.
- **Thermal efficiency** increases (+3.9 points) with a decreasing slope. The effectiveness stays almost constant (about 0.98), so the recovered duty grows with the gas-to-oil inlet temperature difference, which increases faster in relative terms than the reference heat release (T_g,in − T0).

### 4 - Reference temperature T0 variation

The reference temperature was varied from 5 to 45 °C around 25 °C. Only the reference state changes; the heat transfer calculation is the same in every case.

<p align="center">
  <img src="images/4_reference_temperature_T0_variation.png.png" alt="4 - Reference temperature T0 variation" width="500">
  <br>
  <em>Figure 4: Exergy Efficiency (η<sub>ex</sub>), Thermal Efficiency (η<sub>Th</sub>) and Exergy Destruction (Ė<sub>destruction</sub>) vs. Reference Temperature T<sub>0</sub> Variation.</em>
</p>

| Point | T0 | Ė_destruction (kW) | η_ex (%) | η_Th (%) |
|---|---|---|---|---|
| Beginning | 5 °C (278.15 K) | 2478.5 | 64.34 | 74.45 |
| Base case | 25 °C (298.15 K) | 2655.3 | 59.30 | 77.18 |
| End | 45 °C (318.15 K) | 2832.1 | 53.56 | 80.12 |

- **Thermal efficiency** increases (+5.7 points) because the duty is unchanged while the maximum heat the gas could release when cooled down to T0 becomes smaller. This is a change of reference, not a real improvement of the unit.
- **Exergy destruction** increases linearly with T0 (about 8.8 kW per K), since it equals T0 times the entropy generation rate, plus a small constant pressure term of about 20 kW.
- **Exergy efficiency** decreases (about 0.27 points per K) because a warmer environment reduces the exergy of the heat delivered to the oil (about 150 °C) more than that of the hot gas.

The reported exergy efficiency should therefore always be quoted together with the reference temperature used (25 °C here).

### 5 - Oil pressure drop variation

The oil-side pressure drop was varied from 35 to 135 kPa. The corresponding oil flow follows from the power law with n = 2, and the heat transfer chain was recalculated at each point.

<p align="center">
  <img src="images/5_oil_pressure_drop_variation.png.png" alt="7 - Oil pressure drop variation" width="500">
  <br>
  <em>Figure 5: Exergy Efficiency (η<sub>ex</sub>), Thermal Efficiency (η<sub>Th</sub>) and Exergy Destruction (Ė<sub>destruction</sub>) vs. Oil Pressure Drop (ΔP) Variation.</em>
</p>

| Point | ΔP (kPa) | Oil flow (kg/s) | Ė_destruction (kW) | η_ex (%) | η_Th (%) |
|---|---|---|---|---|---|
| Beginning | 35 | 134.1 | 2480.6 | 61.93 | 77.02 |
| Base case | 80 | 202.78 | 2630.6 | 59.67 | 77.18 |
| End | 135 | 263.4 | 2720.9 | 58.31 | 77.25 |

- **Exergy destruction** increases by about 10% (+240 kW) and the curve flattens at high ΔP. The higher flow lowers the oil temperature rise and therefore the mean temperature at which the oil receives the heat. The pressure-drop term adds a small contribution (about 6 kW at 35 kPa to about 45 kW at 135 kPa).
- **Exergy efficiency** decreases by 3.6 points for the same reasons, with diminishing changes at higher ΔP.
- **Thermal efficiency** is almost constant (+0.2 points), because the gas is the minimum-capacity stream and the effectiveness is already about 0.98.

A higher ΔP therefore brings almost no thermal benefit and costs exergy efficiency and pumping power. The lowest ΔP that keeps the oil outlet and film temperatures within the oil limits is the natural candidate for the optimization step.

### Sensitivity summary

Change from the beginning to the end of each variation range:

| # | Parameter (range) | Δ Ė_destruction | Δ η_ex | Δ η_Th |
|---|---|---|---|---|
| 1 | Gas flow (22.6 to 33.9 kg/s) | +44.1% | +1.3 points | −1.0 point |
| 2 | Oil flow (162.2 to 243.3 kg/s) | +4.4% | −1.7 points | +0.2 points |
| 3 | Gas inlet T (520 to 620 °C) | +45.5% | −3.0 points | +3.9 points |
| 4 | T0 (5 to 45 °C) | +14.3% | −10.8 points | +5.7 points |
| 5 | Oil ΔP (35 to 135 kPa) | +9.7% | −3.6 points | +0.2 points |

## Tools

- **Microsoft Excel**: heat transfer and exergy model, parametric tables and calculations.
- **Veusz**: scientific plots of Ė_destruction, η_ex and η_Th for each parametric study.

## Skills

- Heat exchanger modeling (ε-NTU and LMTD methods, series thermal resistances, film coefficient scaling with flow)
- Exergy and second-law analysis of heat recovery equipment
- Parametric and sensitivity studies with consistent base cases
- Thermodynamic property handling for flue gas and heating oil
- Excel modeling and verification of results against closed-form expectations
- Scientific data visualization with Veusz
- Technical documentation of engineering results

## Notes

- Inputs are sanitized; no confidential plant or vendor data is included.
- This repository is only a preview of some results from the model developed in Excel (no workbook is attached).
- Numbering of the studies follows the full list of parametric studies of the model; studies 5 and 6 are not part of this preview.
- The exergy-based optimization of the operating parameters is not included yet and will be added later. The installed geometry is fixed, so only operating parameters are considered.
- In the T0 study, T0 is treated as a reference-state change only; the gas inlet temperature and flow are kept fixed.
- Gas properties were kept constant in the gas inlet temperature study, and the oil flow in the ΔP study follows the power law with n = 2.
- Exergy efficiencies depend on the reference temperature and are quoted at T0 = 25 °C unless stated otherwise.
- All values are model results and not plant measurements.
