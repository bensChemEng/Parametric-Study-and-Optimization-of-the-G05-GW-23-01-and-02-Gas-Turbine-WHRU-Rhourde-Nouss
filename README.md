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
- [Optimization](#optimization-levels-1-and-2)
  - [Formulation](#formulation)
  - [Duty-retention factor](#duty-retention-factor)
  - [Results: oil flow rate](#1---oil-flow-rate)
  - [Results: gas flow rate](#2---gas-flow-rate)
  - [Results: gas inlet temperature](#3---gas-inlet-temperature)
  - [Duty-retention sweep](#duty-retention-sweep)
    - [Oil flow rate](#oil-flow-rate-sweep)
    - [Gas flow rate](#gas-flow-rate-sweep)
    - [Gas inlet temperature](#gas-inlet-temperature-sweep)
    - [Comparison of the three parameters](#comparison-of-the-three-parameters)
    - [Effect of the oil outlet temperature limit](#effect-of-the-oil-outlet-temperature-limit)
    - [Conclusions of the sweep](#conclusions-of-the-sweep)
  - [Level 2: the three parameters together](#level-2-the-three-parameters-together)
  - [Optimization conclusions](#optimization-conclusions)
  - [Conclusions](#optimization-conclusions)
- [Tools](#tools)
- [Skills](#skills)
- [Notes](#notes)

## Overview

The waste heat recovery units (WHRU) G05-GW-23-01 and 02 recover heat from the exhaust of the gas turbines that drive the booster gas compressors at the Rhourde-Nouss natural gas central processing facility. In each WHRU the hot flue gas heats the heating-oil loop that supplies the regenerator column reboilers of the acid gas removal unit (AGRU).

This project is an Excel model of the WHRU that evaluates, for the installed exchanger (fixed geometry), how the operating parameters affect:

- the **exergy destruction** rate, Ė_Destruction (kW),
- the **exergy efficiency**, η_ex (%),
- the **overall exergy efficiency**, ψ (%), which also charges the exergy lost with the stack gas,
- the **thermal efficiency**, η_Th (%).

Five one-at-a-time parametric studies were run around a common base case: exhaust gas flow rate, heating oil flow rate, exhaust gas inlet temperature, reference (ambient) temperature T0, and oil-side pressure drop ΔP. For every case the heat transfer problem was solved with the ε-NTU method, and the exergy balance and efficiencies were evaluated from the resulting temperatures and pressures. The same model was then used for a constrained optimization of the three operating parameters that the plant can act on (oil flow rate, gas flow rate and gas inlet temperature), first one at a time and then together, with the exchanger geometry fixed.

**Base case results** (T0 = 25 °C)

| Quantity | Value |
|---|---|
| Heat duty Q | 12436 kW |
| UA (overall, both tube groups) | 82.5 kW/K |
| Effectiveness ε / NTU | 0.918 / 2.61 |
| Gas outlet temperature | 176.05 °C |
| Oil outlet temperature | 166.73 °C |
| Exergy destruction Ė_destruction | 2825.3 kW |
| Exergy efficiency η_ex | 56.90 % |
| Overall exergy efficiency ψ | 49.96 % |
| Thermal efficiency η_Th | 72.28 % |

**Main findings**

- Exergy destruction is driven by the transferred duty and by the gas-to-oil temperature gap: it rises by about 45.5% over the gas flow range and by about 44.0% over the gas inlet temperature range.
- Thermal efficiency equals ε × (T_g,in − T_o,in)/(T_g,in − T0). It falls by 4.1 points when the gas flow rises from −20% to +20% (the gas heat-capacity rate grows faster than UA) and rises by only 1.6 points over the oil flow range.
- The reference temperature T0 has the strongest effect on both efficiencies (η_ex falls by 11.0 points and η_Th rises by 5.3 points between 5 and 45 °C), but it is a change of reference state and not a change of the unit's behavior.
- Lower oil flow (lower ΔP) improves η_ex and ψ, at the cost of a lower duty and a higher oil outlet temperature.
- Optimization (Level 1): with the duty allowed to drop by at most 2%, only the oil flow rate gives a meaningful gain (η_ex 56.90 → 58.05 %, ψ 49.96 → 50.30 %, Ė_destruction −111 kW), obtained by cutting the oil flow from 202.8 to 146.7 kg/s. In every case the duty constraint is the binding one, so the result is a trade-off between duty and exergy efficiency, not a free improvement.
- Duty-retention sweep: letting the duty fall by 0.5% to 5% (φ = 0.995 to 0.95) shows that the oil-flow gain grows with diminishing returns and saturates at +0.37 points of ψ when the oil outlet reaches 177 °C, whereas the gains from the gas flow and the gas inlet temperature grow linearly (about +0.05 points of ψ per 1% of duty given up) and stay below that value up to 5%.
- Optimization (Level 2): optimizing the oil flow, the gas flow and the gas inlet temperature together at φ = 0.98 (oil outlet limit 177 °C) raises ψ by +0.50 points, against +0.34 for the oil flow alone. Maximizing η_ex or minimizing Ė_destruction gives another solution (more gas flow, gas inlet temperature at its lower bound) that lowers ψ below the base case, so ψ is the reliable objective.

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
| Reference pressure P0 | 101.325 kPa |

**Fluid properties.** The exhaust gas is a turbine-exhaust mixture (mainly N2, O2, CO2, H2O and unburned Hydrocarbons traces) with its specific heat obtained from the NIST Shomate equations for each component, mass-averaged: c_p,gas = 1.1175 kJ/(kg·K), R_mix = 0.2932 kJ/(kg·K). The heating oil has has its own heat capacity c_p,oil in kJ/(kg·K) and ρ_oil in kg/m³ retrieved from Therminol® 55 properties tables. Properties are constant in all studies.

### Heat transfer model (ε-NTU)

For every case the following chain is recalculated (the gas stream is the minimum heat-capacity-rate stream):

$$C_g = \dot m_g \cdot c_{p,g},\qquad C_o = \dot m_o \cdot c_{p,o},\qquad C_r = \frac{C_{min}}{C_{max}}$$

The exchanger has two tube-bank groups with different finned surfaces. Each group is a series of resistances (in K/kW) on its own surface basis, and the groups work in parallel, so their conductances add:

$$R_{group} = R_{gas} + R_{wall} + R_{fouling} + R_{oil},\qquad UA = \sum_{groups} \frac{1}{R_{group}},\qquad NTU = \frac{UA}{C_{min}}$$

$$R_{gas} = \frac{1}{\eta_o \cdot h_o \cdot A_o},\quad R_{oil} = \frac{1}{h_i \cdot A_i},\quad R_{fouling} = \frac{R_{f,i}}{A_i},\quad R_{wall} = \frac{\ln(D_o/D_i)}{2\pi \cdot k \cdot L}$$

Here η_o is the fin-corrected surface efficiency of the gas side and A_o is the finned outside area; all resistances are referred to the same group.

$$Q = \varepsilon \cdot C_{min} \cdot \left(T_{g,in} - T_{o,in}\right),\qquad T_{g,out} = T_{g,in} - \frac{Q}{C_g},\qquad T_{o,out} = T_{o,in} + \frac{Q}{C_o}$$

Here ε is the counterflow effectiveness obtained from NTU and C_r. The film resistances depend on the flow rate of their own stream: the gas-side resistance scales with ṁ_g^−0.65 and the oil-side film coefficient with ṁ_o^0.8 (turbulent flow). UA, NTU and ε were therefore recalculated whenever a flow rate changed. The oil-side film temperature at the hot end of the first tube group is also evaluated as a limit check.

### Performance indicators

**Thermal efficiency**: the duty recovered by the oil divided by the maximum heat the gas could release if it were cooled down to the reference temperature.

$$\eta_{Th} = \frac{Q}{\dot m_g \cdot c_{p,g} \cdot \left(T_{g,in} - T_0\right)} = \varepsilon \cdot \frac{T_{g,in} - T_{o,in}}{T_{g,in} - T_0}$$

For a given oil inlet temperature this efficiency cannot exceed $(T_{g,in} - T_{o,in})/(T_{g,in} - T_0)$, which is about 78.7% at the base case.

**Exergy destruction and exergy efficiency**: stream exergies are thermo-mechanical, with constant specific heats. The exergy gained by the oil is taken net of the hydraulic (pumping) work, ṁ_oil·ΔP/ρ_oil, which is about 20.5 kW at the base case.

$$\Delta\dot{E}x_{oil,net} = \dot m_o \cdot c_{p,o}\left[(T_{o,out}-T_{o,in}) - T_0\ln\frac{T_{o,out}}{T_{o,in}}\right] - \frac{\dot m_o \cdot \Delta P}{\rho_{oil}}$$

$$\Delta\dot{E}x_{gas} = \dot m_g\left\lbrace c_{p,g}\left[(T_{g,in}-T_{g,out}) - T_0\ln\frac{T_{g,in}}{T_{g,out}}\right] + R_{mix} \cdot T_0\ln\frac{P_{g,in}}{P_0}\right\rbrace $$

$$\dot E_{Destruc} = \Delta\dot{E}x_{gas} - \Delta\dot{E}x_{oil,net},\qquad \eta_{ex} = \frac{\Delta\dot{E}x_{oil,net}}{\Delta\dot{E}x_{gas}}$$

The gas inlet pressure is P0 plus a gas-side pressure drop that scales with ṁ_g² and with the absolute gas temperature; the gas leaves at P0.

**Overall exergy efficiency ψ**: η_ex relates the useful exergy to the exergy the gas gives up, so it ignores the exergy that leaves with the stack gas. ψ relates the same useful exergy to all the exergy that enters the unit with the exhaust gas:

$$\psi = \frac{\Delta\dot{E}x_{oil,net}}{\dot{E}x_{gas,in}} = \eta_{ex} \cdot \frac{\Delta\dot{E}x_{gas}}{\dot{E}x_{gas,in}} = 1 - \frac{\dot E_{destruc} + \dot{E}x_{stack}}{\dot{E}x_{gas,in}}$$

Ėx_gas,in is the flow exergy of the exhaust gas at the WHRU inlet relative to (T0, P0) and Ėx_stack = Ėx_gas,in − ΔĖx_gas is the exergy of the gas leaving the unit. At the base case the 7466 kW entering with the gas split into 50.0% useful exergy gained by the oil, 37.8% destroyed and 12.2% lost with the stack gas. A change that only makes the gas leave hotter can raise η_ex without raising ψ, so ψ is the preferred objective for the optimization.

### Oil pressure drop and oil flow

The exchanger geometry is fixed, so the oil flow follows from the oil-side pressure drop through a power law referenced to the base case:

$$\dot m_{oil} = \dot m_{ref}\left(\frac{\Delta P}{\Delta P_{ref}}\right)^{1/n},\qquad \dot m_{ref} = 202.78\ \text{kg/s},\ \Delta P_{ref} = 80\ \text{kPa},\ n = 2$$

The exponent n = 2 corresponds to fully turbulent flow.

### Study design

| # | Parameter | Range | Base case | Points | Step |
|---|---|---|---|---|---|
| 1 | Exhaust gas flow rate | 22.6 to 33.9 kg/s (−20% to +20%) | 28.25 kg/s | 21 | 0.565 kg/s |
| 2 | Heating oil flow rate | 162.2 to 243.3 kg/s (−20% to +20%) | 202.78 kg/s | 21 | about 4.06 kg/s |
| 3 | Exhaust gas inlet temperature | 520 to 620 °C (−50 K to +50 K) | 570 °C | 21 | 5 K |
| 4 | Reference temperature T0 | 5 to 45 °C (278.15 to 318.15 K) | 25 °C | 21 | 2 K |
| 5 | Oil-side pressure drop ΔP | 35 to 135 kPa (134.1 to 263.4 kg/s) | 80 kPa | 21 | 5 kPa |

What was recalculated in each study:

1. **Gas flow rate**: gas heat capacity rate, gas-side film resistance, UA, NTU, ε, Q, both outlet temperatures, gas inlet pressure, then exergies and efficiencies.
2. **Oil flow rate**: oil-side film resistance, UA, NTU, ε, Q, both outlet temperatures, oil pressure drop, then exergies and efficiencies.
3. **Gas inlet temperature**: Q and both outlet temperatures (UA, NTU and ε do not change because properties are constant), then exergies and efficiencies.
4. **Reference temperature T0**: only the exergy terms and the efficiency definitions. The heat transfer calculation (UA, ε, Q, outlet temperatures) does not depend on T0, so it was solved once.
5. **Oil pressure drop**: the oil flow from the power law above, then the same chain as in study 2.

### Consistency checks

- η_Th must stay below the thermodynamic ceiling (T_g,in − T_o,in)/(T_g,in − T0) in every case, and equal ε times that ceiling.
- Ė_destruction = ΔĖx_gas − ΔĖx_oil,net, and the gas and oil exergy changes were checked for the expected scaling with duty and temperatures.
- Trends were compared with closed-form expectations: Ė_destruc linear in T0 (slope Ṡ_gen = 9.41 kW/K, plus the constant pumping term of 20.5 kW), and η_Th ∝ 1/(T_g,in − T0) at fixed Q.

## Key Results

In every figure the left curve in red shows the exergy destruction Ė_Destruction profile against the changed operating parameter. Also, the cure on the right shows the Exergy efficiency η_ex (Red) and the Thermal Efficiency η_Th (Blue) profile against the changed operating parameter. The tables also give the duty Q and the overall exergy efficiency ψ.

### 1 - Gas flow rate variation

The exhaust gas flow was varied by −20% to +20% around 28.25 kg/s.

<p align="center">
  <img src="images/1_gas_flow_variation.png.png" alt="1 - Gas flow rate variation" width="900">
  <br>
  <em>Figure 1: Exergy Efficiency (η<sub>ex</sub>), Thermal Efficiency (η<sub>Th</sub>) and Exergy Destruction (Ė<sub>destruction</sub>) vs. Exhaust Gas Flow Rate Variation.</em>
</p>

| Point | Gas flow (kg/s) | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|
| Beginning (−20%) | 22.6 | 10228 | 2296.4 | 56.86 | 50.78 | 74.31 |
| Base case | 28.25 | 12436 | 2825.3 | 56.90 | 49.96 | 72.28 |
| End (+20%) | 33.9 | 14491 | 3342.3 | 56.82 | 48.97 | 70.19 |

- **Exergy destruction** increases almost linearly (+45.5% from the lowest to the highest flow). The duty grows by about 42% across a similar temperature gap, so more irreversibility is generated. The slope flattens slightly (from 53.5 to 51.2 kW per step) as the effectiveness falls.
- **Exergy efficiency** is almost insensitive to the gas flow (56.86 to 56.82 %, with a flat maximum of 56.90 % around the base case): over the range the oil outlet temperature rises by 8.8 K and the gas outlet temperature by 22.5 K, and ΔĖx_oil,net and ΔĖx_gas grow in proportion.
- **Overall exergy efficiency** decreases by 1.81 points, because the gas leaves hotter and the exergy lost with the stack gas almost doubles (from 637 to 1242 kW).
- **Thermal efficiency** decreases by 4.12 points. The effectiveness falls from 0.944 to 0.892 because UA grows (75.5 to 88.4 kW/K) more slowly than the gas heat capacity rate.

### 2 - Oil flow rate variation

The heating oil flow was varied by −20% to +20% around 202.78 kg/s, with the oil-side film resistance recalculated at each flow.

<p align="center">
  <img src="images/2_oil_flow_variation.png.png" alt="2 - Oil flow rate variation" width="900">
  <br>
  <em>Figure 2: Exergy Efficiency (η<sub>ex</sub>), Thermal Efficiency (η<sub>Th</sub>) and Exergy Destruction (Ė<sub>destruction</sub>) vs. Heating Oil Flow Rate Variation.</em>
</p>

| Point | Oil flow (kg/s) | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|
| Beginning (−20%) | 162.2 | 12274 | 2750.4 | 57.69 | 50.22 | 71.34 |
| Base case | 202.78 | 12436 | 2825.3 | 56.90 | 49.96 | 72.28 |
| End (+20%) | 243.3 | 12545 | 2885.3 | 56.23 | 49.64 | 72.91 |

- **Exergy destruction** increases by 4.9% and the curve flattens at high flow (from 8.6 to 5.6 kW per step). A larger oil flow reduces the oil temperature rise (31.7 K to 21.6 K), so the duty is received at a lower mean oil temperature and the gas-to-oil temperature gap grows.
- **Exergy efficiency** decreases (1.46 points) for the same reason, and the pumping power rises from 10.5 to 35.5 kW.
- **Overall exergy efficiency** decreases by 0.58 points: the net exergy gained by the oil falls, while the stack exergy falls too (from 966 to 874 kW) because the gas leaves cooler.
- **Thermal efficiency** increases by 1.58 points. A higher oil flow improves the oil-side film coefficient, so UA grows from 78.7 to 85.3 kW/K and the effectiveness from 0.906 to 0.926; the gain is limited because the gas is the minimum-capacity stream.

Lowering the oil flow improves the exergy efficiency, but it raises the oil outlet temperature (up to 172.7 °C at −20%) and the oil film temperature (268 °C at −20% against 251 °C at the base case), which are limited by the thermal stability of the oil and by the reboiler design temperature.

### 3 - Gas inlet temperature variation

The exhaust gas inlet temperature was varied by −50 K to +50 K around 570 °C.

<p align="center">
  <img src="images/3_gas_inlet_temperature_variation.png.png" alt="3 - Gas inlet temperature variation" width="900">
  <br>
  <em>Figure 3: Exergy Efficiency (η<sub>ex</sub>), Thermal Efficiency (η<sub>Th</sub>) and Exergy Destruction (Ė<sub>destruction</sub>) vs. Exhaust Gas Inlet Temperature Variation.</em>
</p>

| Point | Gas inlet T | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|
| Beginning (−50 K) | 520 °C (793 K) | 10987 | 2326.3 | 58.40 | 50.56 | 70.31 |
| Base case | 570 °C (843 K) | 12436 | 2825.3 | 56.90 | 49.96 | 72.28 |
| End (+50 K) | 620 °C (893 K) | 13886 | 3350.1 | 55.63 | 49.39 | 73.93 |

- **Exergy destruction** increases by about 44% over the range, and the slope grows with temperature (48.6 to 53.5 kW per step). A hotter gas transfers more heat and widens the temperature gap between the gas and the oil, so more entropy is generated.
- **Exergy efficiency** decreases by about 2.8 points for the same reason: the heat is delivered across a larger temperature difference. ψ decreases by 1.17 points.
- **Thermal efficiency** increases (3.62 points) with a decreasing slope. The effectiveness is constant (0.918), because UA, C_r and NTU do not depend on the gas temperature, so η_Th follows the ceiling (T_g,in − T_o,in)/(T_g,in − T0), which increases from 76.6% to 80.5%.

### 4 - Reference temperature T0 variation

The reference temperature was varied from 5 to 45 °C around 25 °C. Only the reference state changes; the heat transfer calculation is the same in every case.

<p align="center">
  <img src="images/4_reference_temperature_T0_variation.png.png" alt="4 - Reference temperature T0 variation" width="900">
  <br>
  <em>Figure 4: Exergy Efficiency (η<sub>ex</sub>), Thermal Efficiency (η<sub>Th</sub>) and Exergy Destruction (Ė<sub>destruction</sub>) vs. Reference Temperature T<sub>0</sub> Variation.</em>
</p>

| Point | T0 | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|
| Beginning | 5 °C (278.15 K) | 12436 | 2637.2 | 62.05 | 52.97 | 69.73 |
| Base case | 25 °C (298.15 K) | 12436 | 2825.3 | 56.90 | 49.96 | 72.28 |
| End | 45 °C (318.15 K) | 12436 | 3013.5 | 51.09 | 46.06 | 75.04 |

- **Thermal efficiency** increases (5.31 points) because the duty is unchanged while the maximum heat the gas could release when cooled down to T0 becomes smaller. This is a change of reference, not a real improvement of the unit.
- **Exergy destruction** increases linearly with T0 (about 9.4 kW per K), since it equals T0 times the entropy generation rate (9.41 kW/K), plus a constant term equal to the pumping power (20.5 kW).
- **Exergy efficiency** decreases (about 0.27 points per K) because a warmer environment reduces the exergy of the heat delivered to the oil (141 to 167 °C) more than that of the hot gas. ψ decreases by 6.92 points over the range.

The reported exergy efficiency should therefore always be quoted together with the reference temperature used (25 °C here).

### 5 - Oil pressure drop variation

The oil-side pressure drop was varied from 35 to 135 kPa. The corresponding oil flow follows from the power law with n = 2, and the heat transfer chain was recalculated at each point.

<p align="center">
  <img src="images/5_oil_pressure_drop_variation.png.png" alt="5 - Oil pressure drop variation" width="900">
  <br>
  <em>Figure 5: Exergy Efficiency (η<sub>ex</sub>), Thermal Efficiency (η<sub>Th</sub>) and Exergy Destruction (Ė<sub>destruction</sub>) vs. Oil Pressure Drop (ΔP) Variation.</em>
</p>

| Point | ΔP (kPa) | Oil flow (kg/s) | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|---|
| Beginning | 35 | 134.1 | 12104 | 2681.0 | 58.37 | 50.36 | 70.35 |
| Base case | 80 | 202.78 | 12436 | 2825.3 | 56.90 | 49.96 | 72.28 |
| End | 135 | 263.4 | 12586 | 2912.3 | 55.91 | 49.46 | 73.16 |

- **Exergy destruction** increases by about 8.6% (+231 kW) and the curve flattens at high ΔP (from 25.1 to 6.5 kW per step). The higher flow lowers the oil temperature rise and therefore the mean temperature at which the oil receives the heat. The pressure-drop term adds a small contribution (about 6 kW at 35 kPa to about 45 kW at 135 kPa).
- **Exergy efficiency** decreases by 2.47 points for the same reasons, with diminishing changes at higher ΔP; ψ decreases by 0.90 points.
- **Thermal efficiency** increases by 2.81 points, because the effectiveness rises from 0.894 to 0.929 as the oil-side film coefficient improves, with diminishing returns. The oil outlet temperature falls from 178.9 to 161.0 °C.

A higher ΔP therefore brings little thermal benefit (4.0% more duty over the whole range) and costs exergy efficiency and pumping power. The lowest ΔP that keeps the oil outlet and film temperatures within their limits is the natural candidate for the optimization step.

### Sensitivity summary

Change from the beginning to the end of each variation range:

| # | Parameter (range) | Δ Q | Δ Ė_destruction | Δ η_ex | Δ ψ | Δ η_Th |
|---|---|---|---|---|---|---|
| 1 | Gas flow (22.6 to 33.9 kg/s) | +41.7% | +45.5% | −0.03 points | −1.81 points | −4.12 points |
| 2 | Oil flow (162.2 to 243.3 kg/s) | +2.2% | +4.9% | −1.46 points | −0.58 points | +1.58 points |
| 3 | Gas inlet T (520 to 620 °C) | +26.4% | +44.0% | −2.77 points | −1.17 points | +3.62 points |
| 4 | T0 (5 to 45 °C) | 0% | +14.3% | −10.97 points | −6.92 points | +5.31 points |
| 5 | Oil ΔP (35 to 135 kPa) | +4.0% | +8.6% | −2.47 points | −0.90 points | +2.81 points |

## Optimization (Levels 1 and 2)

### Formulation

The installed geometry is fixed, so the decision variables are operating parameters only. In Level 1 each of the three parameters that the plant can act on is optimized alone, with the other inputs at the base-case value and T0 = 25 °C. Level 2 optimizes the three parameters together. The model is solved with the Excel Solver (GRG Nonlinear method) and each parameter is optimized for three objectives, one at a time:

1. maximize the exergy efficiency η_ex,
2. minimize the exergy destruction Ė_destruction,
3. maximize the overall exergy efficiency ψ.

| Decision variable | Base case | Bounds |
|---|---|---|
| Oil flow rate ṁ_oil | 202.78 kg/s (ΔP = 80 kPa) | 134.1 to 263.4 kg/s (ΔP = 35 to 135 kPa) |
| Gas flow rate ṁ_gas | 28.25 kg/s | 22.6 to 33.9 kg/s (±20%) |
| Gas inlet temperature T_g,in | 570 °C | 520 to 620 °C (±50 K) |

Because no reboiler duty data is available, the service the unit must keep providing is expressed relative to the base-case duty. Every case is subject to the same constraints:

| Constraint | Limit |
|---|---|
| Duty retention | Q ≥ φ × Q_base, with φ = 0.98 in the reference case (at most 2% below the base-case duty) and φ swept from 1.00 to 0.95 |
| Oil outlet temperature, lower | T_o,out ≥ T_o,out,base − 2 K |
| Oil outlet temperature, upper | T_o,out ≤ 177 °C (temperature required at the reboilers) |
| Oil film temperature | ≤ 320 °C (model limit at the hot end of the first tube group) |
| Oil-side Reynolds number | Re ≥ 10 000 (fully turbulent flow) |
| Gas outlet temperature | T_g,out ≥ 120 °C |

### Duty-retention factor

**Definition.** The duty-retention factor φ is the fraction of the base-case heat duty that the optimized unit must still deliver to the oil:

$$Q \ge \varphi \cdot Q_{base},\qquad Q_{base} = 12436\ \text{kW}$$

Q_base is the duty at the base-case operating point. φ is not a decision variable and not a result: it is a parameter that the engineer chooses before running the optimization. φ = 1 means "keep the full base-case duty" and φ = 0.98 means "the duty may fall by up to 2%". The tables below use φ = 0.98 as the reference case, and the [duty-retention sweep](#duty-retention-sweep) varies it from 1.00 to 0.95.

**Why it is needed.** The three objectives (η_ex, Ė_destruction and ψ) measure how well the exergy is used. None of them says whether the reboilers still receive the heat they need, and no reboiler duty is available. φ stands in for that requirement: "recover at least φ of what the unit recovers today". Without it the optimizer would simply run each parameter to its bound, because in studies 1 to 3 every move that improves the exergy indicators also lowers the recovered duty.

**How it works in the optimization.**

1. The constraint Q ≥ φ·Q_base defines the feasible region. Each parameter may only move away from its base value until the duty reaches φ·Q_base.
2. Since the objectives keep improving as the duty is given up, the optimum lies on the boundary Q = φ·Q_base (the constraint is "active"), unless another limit is reached first: the 177 °C oil outlet limit or a variable bound.
3. φ therefore sets how far along the trade-off between duty and exergy efficiency the optimum is placed. It does not change the model, only the point that is selected. In the Solver sensitivity report, the Lagrange multiplier of this constraint is the marginal gain per kW of duty given up (near φ = 0.98 for the oil flow, about 0.08 points of ψ per 100 kW).

**Duty that may be given up for each value of φ** (Q_base = 12436 kW):

| φ | Minimum duty φ·Q_base (kW) | Duty that may be given up (kW) | Share of Q_base |
|---|---|---|---|
| 1.000 | 12436 | 0 | 0.0% |
| 0.995 | 12374 | 62 | 0.5% |
| 0.990 | 12312 | 124 | 1.0% |
| 0.985 | 12250 | 187 | 1.5% |
| 0.980 | 12188 | 249 | 2.0% |
| 0.975 | 12125 | 311 | 2.5% |
| 0.970 | 12063 | 373 | 3.0% |
| 0.950 | 11814 | 622 | 5.0% |

**Link with the fired heater (an inference, not plant data).** The model contains only the WHRU, so φ constrains the WHRU duty and not the reboiler duty D. If the reboilers need a fixed duty D and the downstream fired heater tops up the oil from the WHRU outlet to the required supply temperature, the fired heater supplies D − Q, and lowering φ shifts exactly (1 − φ)·Q_base of duty to it. As an order of magnitude, take the oil leaving the fired heater at 177 °C and returning to the WHRU at 141 °C with the base oil flow: the oil circuit then carries D = ṁ_oil · c_p,oil · (177 − 141) ≈ 17.4 MW, of which the WHRU provides about 71% and the fired heater about 29% (4963 kW).

| φ | WHRU duty φ·Q_base (kW) | WHRU share of D | Fired heater duty D − Q (kW) | Fired heater compared with base |
|---|---|---|---|---|
| 1.000 | 12436 | 71.5% | 4963 | 0 |
| 0.995 | 12374 | 71.1% | 5025 | +62 kW (+1.3%) |
| 0.990 | 12312 | 70.8% | 5088 | +124 kW (+2.5%) |
| 0.985 | 12250 | 70.4% | 5150 | +187 kW (+3.8%) |
| 0.980 | 12188 | 70.0% | 5212 | +249 kW (+5.0%) |
| 0.975 | 12125 | 69.7% | 5274 | +311 kW (+6.3%) |
| 0.970 | 12063 | 69.3% | 5336 | +373 kW (+7.5%) |
| 0.950 | 11814 | 67.9% | 5585 | +622 kW (+12.5%) |

- φ is not the WHRU share of D. At φ = 1 that share is about 71%, not 100%; φ is the fraction of the WHRU's own base duty that is kept.
- The split holds only if D stays fixed. At the oil flow of the φ = 0.98 optimum (146.7 kg/s), the same D would imply an oil return temperature of about 127 °C instead of 141 °C, which the model does not capture because the oil inlet temperature is fixed.
- The temperatures 177 °C and 141 °C are the ones used in this model. The actual reboiler duty must replace this estimate before the table is used for decisions.

**How it affects the results.**

- **At φ = 1 nothing is gained.** The base case is the optimum, because Q increases and ψ decreases monotonically with each of the three parameters.
- **Lowering φ always improves the exergy indicators, but the gain differs by parameter.** For the oil flow it grows with diminishing returns and stops when the oil outlet temperature reaches 177 °C (φ ≈ 0.977); below that value φ has no effect. For the gas flow and the gas inlet temperature it grows linearly with the duty given up.
- **The optimum values move with φ.** For example, the oil flow optimum falls from 202.8 kg/s at φ = 1 to 146.7 kg/s at φ = 0.98, and the gas inlet temperature optimum from 570 °C to 561.4 °C.
- **The ranking of the parameters could change at larger duty losses.** Over the range studied (down to φ = 0.95) the oil flow is the most effective lever. The gas flow and the gas inlet temperature keep gaining linearly and would only catch up beyond about a 7% duty loss (linear extrapolation).
- **Its effect competes with the oil outlet limit.** The limit used (177 °C here) can matter as much as φ, see [the effect of the oil outlet temperature limit](#effect-of-the-oil-outlet-temperature-limit).

**What φ is not.** It is not an efficiency and it is not the thermal efficiency η_Th, which is the duty divided by the heat the gas could release down to T0. It is also not a statement that the reboilers are satisfied. A 2% change is likely of the same order as the uncertainty of a model-based duty estimate, so differences of that size should not be read as precise predictions. If the reboiler duty becomes available, the φ constraint is replaced by the actual duty requirement and the objective by the cost of the fuel and pumping power.

### 1 - Oil flow rate

Decision variable: ṁ_oil. All three objectives lead to the same optimum.

| Quantity | Base case | Optimized case |
|---|---|---|
| Oil flow rate (kg/s) | 202.78 | 146.69 |
| Oil pressure drop (kPa) | 80.0 | 41.9 |
| η_ex, maximized (%) | 56.90 | 58.05 |
| Ė_destruction, minimized (kW) | 2825.3 | 2714.5 |
| ψ, maximized (%) | 49.96 | 50.30 |
| Duty Q (kW) | 12436 | 12188 |
| Gas outlet temperature (°C) | 176.05 | 183.93 |
| Oil outlet temperature (°C) | 166.73 | 175.86 |

The oil flow drops by 28%, the pumping power from 20.5 to 7.8 kW and the oil leaves 9.1 K hotter, still 1.1 K below the 177 °C limit.

### 2 - Gas flow rate

Decision variable: ṁ_gas. All three objectives lead to the same optimum.

| Quantity | Base case | Optimized case |
|---|---|---|
| Gas flow rate (kg/s) | 28.25 | 27.59 |
| η_ex, maximized (%) | 56.90 | 56.90 |
| Ė_destruction, minimized (kW) | 2825.3 | 2764.5 |
| ψ, maximized (%) | 49.96 | 50.06 |
| Duty Q (kW) | 12436 | 12188 |
| Gas outlet temperature (°C) | 176.05 | 174.74 |
| Oil outlet temperature (°C) | 166.73 | 166.22 |

η_ex is practically independent of the gas flow (56.86 to 56.82 % over the whole range), so for this objective the optimizer only moves to the duty limit; the gain is not significant.

### 3 - Gas inlet temperature

Decision variable: T_g,in. All three objectives lead to the same optimum.

| Quantity | Base case | Optimized case |
|---|---|---|
| Gas inlet temperature (°C) | 570 | 561.42 |
| η_ex, maximized (%) | 56.90 | 57.14 |
| Ė_destruction, minimized (kW) | 2825.3 | 2737.8 |
| ψ, maximized (%) | 49.96 | 50.06 |
| Duty Q (kW) | 12436 | 12188 |
| Gas outlet temperature (°C) | 176.05 | 175.35 |
| Oil outlet temperature (°C) | 166.73 | 166.22 |

### Where the inlet exergy goes

Exergy balance of the gas entering the unit (kW and share of Ėx_gas,in), base case and optimized cases:

| Case | Ėx_gas,in (kW) | Useful, ΔĖx_oil,net | Destroyed, Ė_destruction | Lost with stack gas |
|---|---|---|---|---|
| Base case | 7466 | 3730 (50.0%) | 2825 (37.8%) | 911 (12.2%) |
| Oil flow optimum | 7466 | 3756 (50.3%) | 2715 (36.4%) | 996 (13.3%) |
| Gas flow optimum | 7290 | 3650 (50.1%) | 2764 (37.9%) | 876 (12.0%) |
| Gas inlet T optimum | 7291 | 3650 (50.1%) | 2738 (37.6%) | 903 (12.4%) |

### Duty-retention sweep

Each of the three parameters was re-optimized for φ = 1.00, 0.995, 0.99, 0.985, 0.98, 0.975, 0.97 and 0.95, keeping every other constraint unchanged (including T_o,out ≤ 177 °C). The three objectives (maximize η_ex, minimize Ė_destruction, maximize ψ) lead to the same optimum for each parameter and each φ, with one exception for the gas flow at φ = 0.95 (see the note below). Where the active limit is "Duty", the optimum has Q = φ·Q_base. The row φ = 0.98 is the reference case of the previous tables.

#### Oil flow rate sweep

| φ | ṁ_oil* (kg/s) | ΔP* (kPa) | Q (kW) | T_gas,out (°C) | T_oil,out (°C) | η_ex (%) | Ė_destruction (kW) | ψ (%) | Active limit |
|---|---|---|---|---|---|---|---|---|---|
| 1.000 | 202.78 | 80.0 | 12436 | 176.05 | 166.73 | 56.90 | 2825.3 | 49.96 | – (base case) |
| 0.995 | 185.10 | 66.7 | 12374 | 178.02 | 169.05 | 57.22 | 2795.3 | 50.08 | Duty |
| 0.990 | 170.25 | 56.4 | 12312 | 179.99 | 171.34 | 57.51 | 2767.1 | 50.17 | Duty |
| 0.985 | 157.60 | 48.3 | 12250 | 181.96 | 173.61 | 57.79 | 2740.3 | 50.25 | Duty |
| 0.980 | 146.69 | 41.9 | 12188 | 183.93 | 175.86 | 58.05 | 2714.5 | 50.30 | Duty |
| 0.975 | 141.66 | 39.0 | 12156 | 184.94 | 177.00 | 58.17 | 2701.7 | 50.33 | T_o,out = 177 °C |
| 0.970 | 141.66 | 39.0 | 12156 | 184.94 | 177.00 | 58.17 | 2701.7 | 50.33 | T_o,out = 177 °C |
| 0.950 | 141.66 | 39.0 | 12156 | 184.94 | 177.00 | 58.17 | 2701.7 | 50.33 | T_o,out = 177 °C |

<p align="center">
  <img src="images/6_phi_sweep_oil_flow.png" alt="6 - Duty-retention sweep, oil flow rate" width="900">
  <br>
  <em>Figure 6: Exergy Efficiency (η<sub>ex</sub>), Exergy Destruction (Ė<sub>destruction</sub>) and Overall Exergy Efficiency (ψ) at the Oil Flow Rate Optimum vs. the Duty-Retention Factor φ.</em>
</p>

From φ = 0.975 down, the oil outlet temperature reaches the 177 °C limit at 141.66 kg/s (the limit takes over from the duty at φ = 0.977), so the optimum no longer changes.

#### Gas flow rate sweep

| φ | ṁ_gas* (kg/s) | Q (kW) | T_gas,out (°C) | T_oil,out (°C) | η_ex (%) | Ė_destruction (kW) | ψ (%) | Active limit |
|---|---|---|---|---|---|---|---|---|
| 1.000 | 28.25 | 12436 | 176.05 | 166.73 | 56.90 | 2825.3 | 49.96 | – (base case) |
| 0.995 | 28.09 | 12374 | 175.72 | 166.60 | 56.90 | 2810.1 | 49.99 | Duty |
| 0.990 | 27.92 | 12312 | 175.39 | 166.47 | 56.90 | 2794.9 | 50.01 | Duty |
| 0.985 | 27.76 | 12250 | 175.07 | 166.34 | 56.90 | 2779.7 | 50.04 | Duty |
| 0.980 | 27.59 | 12188 | 174.74 | 166.22 | 56.90 | 2764.5 | 50.06 | Duty |
| 0.975 | 27.43 | 12125 | 174.41 | 166.09 | 56.90 | 2749.3 | 50.09 | Duty |
| 0.970 | 27.27 | 12063 | 174.09 | 165.96 | 56.90 | 2734.2 | 50.12 | Duty |
| 0.950 | 26.62 | 11814 | 172.80 | 165.44 | 56.90 | 2673.8 | 50.22 | Duty |

<p align="center">
  <img src="images/7_phi_sweep_gas_flow.png" alt="7 - Duty-retention sweep, gas flow rate" width="900">
  <br>
  <em>Figure 7: Exergy Efficiency (η<sub>ex</sub>), Exergy Destruction (Ė<sub>destruction</sub>) and Overall Exergy Efficiency (ψ) at the Gas Flow Rate Optimum vs. the Duty-Retention Factor φ.</em>
</p>

η_ex is flat against the gas flow (56.90% in every row). For this reason, at φ = 0.95 the maximum of η_ex alone sits at 27.16 kg/s instead of 26.62 kg/s, a difference in η_ex of less than 0.01 point.

#### Gas inlet temperature sweep

| φ | T_g,in* (°C) | Q (kW) | T_gas,out (°C) | T_oil,out (°C) | η_ex (%) | Ė_destruction (kW) | ψ (%) | Active limit |
|---|---|---|---|---|---|---|---|---|
| 1.000 | 570.00 | 12436 | 176.05 | 166.73 | 56.90 | 2825.3 | 49.96 | – (base case) |
| 0.995 | 567.86 | 12374 | 175.88 | 166.60 | 56.96 | 2803.4 | 49.98 | Duty |
| 0.990 | 565.71 | 12312 | 175.70 | 166.47 | 57.02 | 2781.4 | 50.01 | Duty |
| 0.985 | 563.57 | 12250 | 175.53 | 166.34 | 57.08 | 2759.6 | 50.04 | Duty |
| 0.980 | 561.42 | 12188 | 175.35 | 166.22 | 57.14 | 2737.8 | 50.06 | Duty |
| 0.975 | 559.27 | 12125 | 175.17 | 166.09 | 57.20 | 2716.0 | 50.09 | Duty |
| 0.970 | 557.13 | 12063 | 175.00 | 165.96 | 57.26 | 2694.3 | 50.11 | Duty |
| 0.950 | 548.55 | 11814 | 174.30 | 165.44 | 57.51 | 2607.9 | 50.21 | Duty |

<p align="center">
  <img src="images/8_phi_sweep_gas_inlet_temperature.png" alt="8 - Duty-retention sweep, gas inlet temperature" width="900">
  <br>
  <em>Figure 8: Exergy Efficiency (η<sub>ex</sub>), Exergy Destruction (Ė<sub>destruction</sub>) and Overall Exergy Efficiency (ψ) at the Gas Inlet Temperature Optimum vs. the Duty-Retention Factor φ.</em>
</p>

#### Comparison of the three parameters

Change with respect to the base case at the optimum of each parameter (base case: η_ex = 56.90%, Ė_destruction = 2825.3 kW, ψ = 49.96%):

| φ | Δψ oil flow (points) | Δψ gas flow (points) | Δψ gas inlet T (points) | ΔĖ oil flow (kW) | ΔĖ gas flow (kW) | ΔĖ gas inlet T (kW) | Δη_ex oil flow (points) | Δη_ex gas flow (points) | Δη_ex gas inlet T (points) |
|---|---|---|---|---|---|---|---|---|---|
| 0.995 | +0.12 | +0.03 | +0.02 | −30 | −15 | −22 | +0.32 | 0.00 | +0.06 |
| 0.990 | +0.21 | +0.05 | +0.05 | −58 | −30 | −44 | +0.61 | 0.00 | +0.12 |
| 0.985 | +0.29 | +0.08 | +0.08 | −85 | −46 | −66 | +0.89 | 0.00 | +0.18 |
| 0.980 | +0.34 | +0.10 | +0.10 | −111 | −61 | −88 | +1.15 | 0.00 | +0.24 |
| 0.975 | +0.37 | +0.13 | +0.13 | −124 | −76 | −109 | +1.27 | 0.00 | +0.30 |
| 0.970 | +0.37 | +0.16 | +0.15 | −124 | −91 | −131 | +1.27 | 0.00 | +0.36 |
| 0.950 | +0.37 | +0.26 | +0.25 | −124 | −152 | −217 | +1.27 | 0.00 | +0.61 |

#### Effect of the oil outlet temperature limit

The oil flow optimum depends on the upper limit imposed on the oil outlet temperature (the temperature accepted by the reboilers) as much as on φ. The table gives the lowest oil flow allowed by each limit, which is where the optimum ends up once φ is low enough:

| Oil outlet limit | Lowest allowed ṁ_oil (kg/s) | ΔP (kPa) | Duty reached (% of Q_base) | η_ex (%) | Ė_destruction (kW) | ψ (%) | T_gas,out (°C) |
|---|---|---|---|---|---|---|---|
| ≤ 177 °C | 141.66 | 39.0 | 97.74% | 58.17 | 2701.7 | 50.33 | 184.94 |
| ≤ 170 °C | 178.65 | 62.1 | 99.29% | 57.35 | 2783.4 | 50.12 | 178.84 |

With a 177 °C limit the duty becomes the active constraint down to φ = 0.977 and the gain is +0.37 points of ψ. With a 170 °C limit the oil temperature takes over already at φ = 0.993 and the gain is only +0.16 points. Below those values of φ the result no longer depends on φ.

#### Conclusions of the sweep

- **φ selects a point on a trade-off curve; it is not a result.** Every row below φ = 1 gives up duty (62 to 622 kW) in exchange for a small gain in exergy efficiency: the largest ψ gain, +0.37 points, corresponds to about 28 kW of exergy for 280 kW of heat given up.
- **The oil flow has diminishing returns.** The first 1% of duty given up gives +0.21 points of ψ and the second 1% only +0.13 points. The gain stops at +0.37 points when the oil outlet reaches 177 °C, at 141.66 kg/s (ΔP = 39.0 kPa).
- **The gas flow and the gas inlet temperature give linear but small gains**, about +0.05 points of ψ per 1% of duty. At φ = 0.95 they reach +0.26 and +0.25 points, which is about 70% of the oil flow maximum; extrapolating the linear trend, they would only reach it after giving up about 7% of the duty.
- **The oil flow is the most effective lever up to a 5% duty loss.** Lowering it saves pumping power (20.5 to 7.0 kW at 141.66 kg/s) and delivers the heat to a hotter oil, whereas the gas flow and the gas inlet temperature only reduce the exergy that is supplied.
- **Ė_destruction and η_ex can overstate the gain.** At φ = 0.95 the gas inlet temperature gives the largest reduction of Ė_destruction (−217 kW) but a ψ gain of only +0.25 points, because Ė_destruction falls when less exergy enters the unit. Its η_ex gain (+0.61 points) is also about 2.4 times its ψ gain. ψ is the most conservative of the three indicators.
- **The oil outlet limit matters as much as φ** (see the previous table): 177 °C allows +0.37 points of ψ and 170 °C only +0.16 points.
- **The reboiler side is not modeled.** If the reboiler demand is fixed, every kW of duty given up here must be supplied by the downstream fired heater, so the results are a trade-off to be judged with the reboiler duty and the fuel cost, not a recommendation to reduce the recovered heat.

### Level 2: the three parameters together

In Level 2 the oil flow rate, the gas flow rate and the gas inlet temperature are the decision variables at the same time. The bounds are those of the Level 1 table, the constraints are the same (duty Q ≥ φ · Q_base with φ = 0.98, oil outlet temperature ≤ 177 °C) and so are the three objectives. The run with a 170 °C oil outlet limit is given at the end of this section as a sensitivity.

**Results (φ = 0.98, oil outlet limit 177 °C)**

| Quantity | Base case | Max η_ex and min Ė_destruction (same optimum) | Max ψ |
|---|---|---|---|
| Oil flow rate ṁ_oil (kg/s) | 202.78 | 142.04 | 142.04 |
| Oil pressure drop (kPa) | 80.0 | 39.3 | 39.3 |
| Gas flow rate ṁ_gas (kg/s) | 28.25 | 33.05 | 24.90 |
| Gas inlet temperature T_g,in (°C) | 570 | 520.0 | 619.0 |
| η_ex (%) | 56.90 | 59.49 | 56.92 |
| Ė_destruction (kW) | 2825.3 | 2565.1 | 2851.0 |
| ψ (%) | 49.96 | 49.72 | 50.46 |
| Duty Q (kW) | 12436 | 12188 | 12188 |
| Gas outlet temperature (°C) | 176.05 | 190.01 | 180.88 |
| Oil outlet temperature (°C) | 166.73 | 177.00 | 177.00 |
| Pumping power (kW) | 20.5 | 7.1 | 7.1 |
| Exergy lost with the stack gas (kW) | 911 | 1244 | 848 |
| Active limits | – | duty, oil outlet 177 °C, T_g,in lower bound | duty, oil outlet 177 °C |

**How the solution is built.** The duty constraint and the oil outlet limit are active together and both fix the oil flow: ṁ_oil = φ · Q_base / (c_p,oil · (T_o,out,max − T_o,in)) = 142.04 kg/s. In Level 1, where only the oil flow was free, the duty limit stopped the reduction at 146.69 kg/s, with the oil leaving at 175.86 °C. Here the gas flow and the gas inlet temperature hold the duty at φ · Q_base, so the oil flow can fall further, until the oil outlet reaches 177 °C (pumping power 7.1 kW against 7.8 kW in Level 1). Once ṁ_oil is fixed, the gas flow and the gas inlet temperature are tied by the duty requirement Q = φ · Q_base, so the optimizer only chooses a point on a one-dimensional trade-off curve between the two:

| ṁ_gas (kg/s) | T_g,in (°C) | η_ex (%) | Ė_destruction (kW) | ψ (%) | Exergy lost with stack gas (kW) |
|---|---|---|---|---|---|
| 24.90 | 619.0 | 56.92 | 2851.0 | 50.46 | 848 |
| 26.00 | 601.8 | 57.35 | 2801.7 | 50.44 | 900 |
| 27.50 | 580.7 | 57.88 | 2740.8 | 50.37 | 971 |
| 29.00 | 561.9 | 58.37 | 2686.2 | 50.25 | 1043 |
| 31.00 | 539.8 | 58.96 | 2622.0 | 50.02 | 1142 |
| 33.05 | 520.0 | 59.49 | 2565.1 | 49.72 | 1244 |

Along this curve η_ex rises and Ė_destruction falls as the gas flow increases and the gas inlet temperature drops, until T_g,in reaches its lower bound of 520 °C. ψ goes through a flat maximum at 24.9 kg/s and 619 °C and then decreases, because the larger and colder gas flow still leaves the unit with more exergy (1244 kW lost with the stack gas at the η_ex optimum, 848 kW at the ψ optimum, 911 kW in the base case). The ψ maximum lies only about 1 K below the 620 °C upper bound of the gas inlet temperature, and ψ at that bound is the same to within 0.001 point. Near the maximum ψ is very flat: an increase of 1 kg/s in the gas flow lowers ψ by only 0.013 point, so the exact gas flow and gas inlet temperature of the ψ optimum are poorly defined, whereas the oil flow is not.

**Effect of the oil outlet temperature limit on the Level 2 optimum**

| Oil outlet limit | Objective | ṁ_oil (kg/s) | ṁ_gas (kg/s) | T_g,in (°C) | η_ex (%) | ψ (%) | Ė_destruction (kW) | T_gas,out (°C) | Pumping power (kW) |
|---|---|---|---|---|---|---|---|---|---|
| 177 °C | η_ex and Ė_destruction | 142.04 | 33.05 | 520.0 | 59.49 | 49.72 | 2565.1 | 190.01 | 7.1 |
| 177 °C | ψ | 142.04 | 24.90 | 619.0 | 56.92 | 50.46 | 2851.0 | 180.88 | 7.1 |
| 170 °C | η_ex and Ė_destruction | 176.32 | 32.31 | 520.0 | 58.78 | 49.89 | 2589.7 | 182.46 | 13.5 |
| 170 °C | ψ | 176.32 | 26.61 | 586.8 | 56.94 | 50.23 | 2793.0 | 177.00 | 13.5 |

With the 170 °C limit the oil flow is fixed at 176.32 kg/s instead of 142.04 kg/s (the same relation with a 170 °C limit), which raises the pumping power from 7.1 to 13.5 kW. The ψ optimum is then at 26.61 kg/s and 586.8 °C, away from the bounds, and the gain in ψ is smaller (+0.27 against +0.50 points).

**Conclusions of Level 2**

- **The objectives no longer agree.** In Level 1 they led to the same optimum. Here η_ex and Ė_destruction pick the corner of the trade-off curve (gas flow +17%, gas inlet temperature at its −50 K bound), while ψ picks the maximum near the other end (gas flow −11.9%, gas inlet temperature +49.0 K).
- **The η_ex and Ė_destruction optimum is not an improvement.** η_ex rises by 2.59 points and Ė_destruction falls by 260 kW (9.2%), but ψ (49.72%) is below the base case (49.96%) and the exergy lost with the stack gas rises by 333 kW. For the same duty, a colder and larger gas flow gives up less exergy inside the unit, which flatters η_ex and Ė_destruction, but it sends more exergy to the stack.
- **ψ is the reliable objective.** Its optimum gives +0.50 points of ψ at the 177 °C limit (+0.27 points at 170 °C) and lowers the exergy lost with the stack gas by 63 kW. Its Ė_destruction (2851.0 kW) is 26 kW above the base case, which shows that minimizing Ė_destruction is not equivalent to maximizing ψ.
- **Optimizing the three parameters together adds little to the oil flow alone.** At the same φ and the same limit, the oil flow alone gives +0.34 points of ψ at 177 °C, so Level 2 adds about +0.16 points. At 170 °C the oil flow alone gives +0.16 points and Level 2 gives +0.27 points, an addition of about +0.11 points.
- **The solution requires gas conditions that the turbine may not provide.** The gas flow and the gas inlet temperature are set by the turbine operating point and are not independent; whether the optimal combinations can be obtained (part load, bypass or mixing) was not checked.
- **The result depends on φ and on the oil outlet limit**, like Level 1, and the reboiler side is not modeled.

### Optimization conclusions

- **The duty constraint decides the optimum, not the objective.** In all three runs the constraint Q ≥ 0.98 Q_base is active, so the three objectives return the same value of each parameter, and the optima have the same duty (12188 kW). The other constraints are not active. The oil outlet temperature is the closest (1.1 K below 177 °C at the oil flow optimum).
- **Keeping the full duty leaves nothing to optimize.** Q and Ė_destruction increase, and ψ decreases, monotonically with the oil flow, the gas flow and the gas inlet temperature (studies 1 to 3; η_ex also decreases, except for the gas flow where it is flat), so with Q ≥ Q_base the base case is the optimum for each of them. Any exergy gain therefore costs duty: the results are a trade-off between duty and exergy efficiency.
- **Oil flow is the only parameter with a meaningful gain.** Reducing it from 202.78 to 146.69 kg/s (ΔP from 80 to 41.9 kPa) increases η_ex by 1.15 points and ψ by 0.34 points, and lowers Ė_destruction by 111 kW (3.9%). The price is 249 kW less recovered duty and a 9.1 K hotter oil outlet.
- **ψ gives a more conservative reading than η_ex.** The η_ex gain (1.15 points) is about 3.3 times the ψ gain (0.34 points), because the gas leaves 7.9 K hotter and the exergy lost with the stack gas rises from 911 to 996 kW. η_ex does not see that loss.
- **Gas flow and gas inlet temperature give no actionable gain.** They give ψ about +0.1 point each, and η_ex is unchanged for the gas flow. They are set by the turbine operating point, so changing them means part-load operation or a gas bypass, and a bypass moves exergy outside the unit boundary where ψ is evaluated.
- **Level 2 confirms that ψ is the reliable objective.** Optimized together, the three parameters add only about +0.16 points of ψ to the oil flow alone (at the 177 °C limit), and the η_ex and Ė_destruction optimum lowers ψ below the base case.
- **The reboiler side is not modeled.** The oil inlet temperature is kept at 141 °C and no reboiler duty was available. A lower oil flow is acceptable only if the reboiler circuit can operate with the reduced circulation, and the 249 kW of duty given up by the WHRU must then be supplied by the downstream fired heater. The pumping power saved (12.8 kW) is much smaller than that.

The duty-retention sweep and Level 2 above show how these conclusions depend on φ and on the oil outlet limit. The scenario runs over T0 will be added later.

## Tools

- **Microsoft Excel**: heat transfer and exergy model, parametric tables and calculations.
- **Excel Solver (GRG Nonlinear)**: constrained optimization with the sensitivity report.
- **Veusz**: scientific plots of Ė_destruction, η_ex and η_Th for each parametric study, and of the optimization objectives against the duty-retention factor.

## Skills

- Heat exchanger modeling (ε-NTU and LMTD methods, series and parallel thermal resistances on a finned-surface basis, film coefficient scaling with flow)
- Exergy and second-law analysis of heat recovery equipment
- Constrained nonlinear optimization (Excel Solver, GRG Nonlinear) and interpretation of its sensitivity report
- Parametric and sensitivity studies with consistent base cases
- Thermodynamic property handling for flue gas (NIST Shomate) and heating oil
- Excel modeling and verification of results against closed-form expectations
- Scientific data visualization with Veusz
- Technical documentation of engineering results

## Notes

- Inputs are sanitized; no confidential plant or vendor data is included.
- This repository is only a preview of some results from the model developed in Excel (no workbook is attached).
- Numbering of the studies follows the full list of parametric studies of the model; further studies are not part of this preview.
- The installed geometry is fixed, so only operating parameters are considered.
- In the T0 study, T0 is treated as a reference-state change only; the gas inlet temperature and flow are kept fixed.
- Gas and oil properties are constant in all studies. The oil flow in the ΔP study follows the power law with n = 2, the gas-side film resistance scales with ṁ_g^−0.65 and the oil-side film coefficient with ṁ_o^0.8; these exponents are model assumptions.
- The duty-retention factor φ is a modeling choice made because no reboiler duty data is available; the optima depend directly on it. The reference case uses φ = 0.98 and the sweep covers φ = 1.00 to 0.95 (see the [definition](#duty-retention-factor)).
- The oil outlet temperature limit (177 °C) also conditions the optimum, in Level 1 and in Level 2; the sweep and the Level 2 section give the effect of a 170 °C limit.
- Exergy efficiencies depend on the reference temperature and are quoted at T0 = 25 °C unless stated otherwise.
- All values are model results and not plant measurements.
