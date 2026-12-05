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
- [Optimization](#optimization-level-1-one-parameter-at-a-time)
  - [Formulation](#formulation)
  - [Results: oil flow rate](#1---oil-flow-rate)
  - [Results: gas flow rate](#2---gas-flow-rate)
  - [Results: gas inlet temperature](#3---gas-inlet-temperature)
  - [Conclusions](#optimization-conclusions)
- [Tools](#tools)
- [Skills](#skills)
- [Notes](#notes)

## Overview

The waste heat recovery units (WHRU) G05-GW-23-01 and 02 recover heat from the exhaust of the gas turbines that drive the booster gas compressors at the Rhourde-Nouss central processing facility. In each WHRU the hot flue gas heats the heating-oil loop that supplies the regenerator column reboilers of the acid gas removal unit (AGRU).

This project is an Excel model of the WHRU that evaluates, for the installed exchanger (fixed geometry), how the operating parameters affect:

- the **exergy destruction** rate, Ė_destruction (kW),
- the **exergy efficiency**, η_ex (%),
- the **overall exergy efficiency**, ψ (%), which also charges the exergy lost with the stack gas,
- the **thermal efficiency**, η_Th (%).

Five one-at-a-time parametric studies were run around a common base case: exhaust gas flow rate, heating oil flow rate, exhaust gas inlet temperature, reference (ambient) temperature T0, and oil-side pressure drop ΔP. For every case the heat transfer problem was solved with the ε-NTU method, and the exergy balance and efficiencies were evaluated from the resulting temperatures and pressures. The same model was then used for a constrained optimization of the three operating parameters that the plant can act on (oil flow rate, gas flow rate and gas inlet temperature), one at a time, with the exchanger geometry fixed.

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

**Fluid properties.** The exhaust gas is a turbine-exhaust mixture (mainly N2, O2, CO2, H2O and Ar) with its specific heat obtained from the NIST Shomate equations for each component, mass-averaged: c_p,gas = 1.1175 kJ/(kg·K), R_mix = 0.2932 kJ/(kg·K). The heating oil has c_p,oil = 2.3835 kJ/(kg·K) and ρ_oil = 790 kg/m³. Properties are constant in all studies.

### Heat transfer model (ε-NTU)

For every case the following chain is recalculated (the gas stream is the minimum heat-capacity-rate stream):

$$C_g = \dot m_g\,c_{p,g},\qquad C_o = \dot m_o\,c_{p,o},\qquad C_r = \frac{C_{min}}{C_{max}}$$

The exchanger has two tube-bank groups with different finned surfaces. Each group is a series of resistances (in K/kW) on its own surface basis, and the groups work in parallel, so their conductances add:

$$R_{group} = R_{gas} + R_{wall} + R_{fouling} + R_{oil},\qquad UA = \sum_{groups} \frac{1}{R_{group}},\qquad NTU = \frac{UA}{C_{min}}$$

$$R_{gas} = \frac{1}{\eta_o\,h_o\,A_o},\quad R_{oil} = \frac{1}{h_i\,A_i},\quad R_{fouling} = \frac{R_{f,i}}{A_i},\quad R_{wall} = \frac{\ln(D_o/D_i)}{2\pi\,k\,L}$$

Here η_o is the fin-corrected surface efficiency of the gas side and A_o is the finned outside area; all resistances are referred to the same group.

$$Q = \varepsilon\,C_{min}\,\left(T_{g,in} - T_{o,in}\right),\qquad T_{g,out} = T_{g,in} - \frac{Q}{C_g},\qquad T_{o,out} = T_{o,in} + \frac{Q}{C_o}$$

Here ε is the counterflow effectiveness obtained from NTU and C_r. The film resistances depend on the flow rate of their own stream: the gas-side resistance scales with ṁ_g^−0.65 and the oil-side film coefficient with ṁ_o^0.8 (turbulent flow). UA, NTU and ε were therefore recalculated whenever a flow rate changed. The oil-side film temperature at the hot end of the first tube group is also evaluated as a limit check.

### Performance indicators

**Thermal efficiency**: the duty recovered by the oil divided by the maximum heat the gas could release if it were cooled down to the reference temperature.

$$\eta_{Th} = \frac{Q}{\dot m_g\,c_{p,g}\,\left(T_{g,in} - T_0\right)} = \varepsilon\,\frac{T_{g,in} - T_{o,in}}{T_{g,in} - T_0}$$

For a given oil inlet temperature this efficiency cannot exceed $(T_{g,in} - T_{o,in})/(T_{g,in} - T_0)$, which is about 78.7% at the base case.

**Exergy destruction and exergy efficiency**: stream exergies are thermo-mechanical, with constant specific heats. The exergy gained by the oil is taken net of the hydraulic (pumping) work, ṁ_oil·ΔP/ρ_oil, which is about 20.5 kW at the base case.

$$\Delta\dot{E}x_{oil,net} = \dot m_o\,c_{p,o}\left[(T_{o,out}-T_{o,in}) - T_0\ln\frac{T_{o,out}}{T_{o,in}}\right] - \frac{\dot m_o\,\Delta P}{\rho_{oil}}$$

$$
\Delta\dot{E}_{x,\mathrm{gas}} =
\dot{m}_g \left\{
c_{p,g}\left[
\left(T_{g,\mathrm{in}} - T_{g,\mathrm{out}}\right)
- T_0 \ln\frac{T_{g,\mathrm{in}}}{T_{g,\mathrm{out}}}
\right]
+ R_{\mathrm{mix}}\, T_0 \ln\frac{P_{g,\mathrm{in}}}{P_0}
\right\}
$$

$$\dot E_{destruc} = \Delta\dot{E}x_{gas} - \Delta\dot{E}x_{oil,net},\qquad \eta_{ex} = \frac{\Delta\dot{E}x_{oil,net}}{\Delta\dot{E}x_{gas}}$$

The gas inlet pressure is P0 plus a gas-side pressure drop that scales with ṁ_g² and with the absolute gas temperature; the gas leaves at P0.

**Overall exergy efficiency ψ**: η_ex relates the useful exergy to the exergy the gas gives up, so it ignores the exergy that leaves with the stack gas. ψ relates the same useful exergy to all the exergy that enters the unit with the exhaust gas:

$$\psi = \frac{\Delta\dot{E}x_{oil,net}}{\dot{E}x_{gas,in}} = \eta_{ex}\,\frac{\Delta\dot{E}x_{gas}}{\dot{E}x_{gas,in}} = 1 - \frac{\dot E_{destruc} + \dot{E}x_{stack}}{\dot{E}x_{gas,in}}$$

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

In every figure the red curve is Ė_destruction (left axis), the blue curve is η_ex and the green curve is η_Th (right axis). The tables also give the duty Q and the overall exergy efficiency ψ.

### 1 - Gas flow rate variation

The exhaust gas flow was varied by −20% to +20% around 28.25 kg/s.

<p align="center">
  <img src="images/1_gas_flow_variation.png.png" alt="1 - Gas flow rate variation" width="500">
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
  <img src="images/2_oil_flow_variation.png.png" alt="2 - Oil flow rate variation" width="500">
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
  <img src="images/3_gas_inlet_temperature_variation.png.png" alt="3 - Gas inlet temperature variation" width="500">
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
  <img src="images/4_reference_temperature_T0_variation.png.png" alt="4 - Reference temperature T0 variation" width="500">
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
  <img src="images/5_oil_pressure_drop_variation.png.png" alt="5 - Oil pressure drop variation" width="500">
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

## Optimization (Level 1: one parameter at a time)

### Formulation

The installed geometry is fixed, so the decision variables are operating parameters only. In Level 1 each of the three parameters that the plant can act on is optimized alone, with the other inputs at the base-case value and T0 = 25 °C. The model is solved with the Excel Solver (GRG Nonlinear method) and each parameter is optimized for three objectives, one at a time:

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
| Duty retention | Q ≥ 0.98 × Q_base (at most 2% below the base-case duty) |
| Oil outlet temperature, lower | T_o,out ≥ T_o,out,base − 2 K |
| Oil outlet temperature, upper | T_o,out ≤ 177 °C (temperature required at the reboilers) |
| Oil film temperature | ≤ 320 °C (model limit at the hot end of the first tube group) |
| Oil-side Reynolds number | Re ≥ 10 000 (fully turbulent flow) |
| Gas outlet temperature | T_g,out ≥ 120 °C |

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

### Optimization conclusions

- **The duty constraint decides the optimum, not the objective.** In all three runs the constraint Q ≥ 0.98 Q_base is active, so the three objectives return the same value of each parameter, and the optima have the same duty (12188 kW). The other constraints are not active. The oil outlet temperature is the closest (1.1 K below 177 °C at the oil flow optimum).
- **Keeping the full duty leaves nothing to optimize.** Q and Ė_destruction increase, and ψ decreases, monotonically with the oil flow, the gas flow and the gas inlet temperature (studies 1 to 3; η_ex also decreases, except for the gas flow where it is flat), so with Q ≥ Q_base the base case is the optimum for each of them. Any exergy gain therefore costs duty: the results are a trade-off between duty and exergy efficiency.
- **Oil flow is the only parameter with a meaningful gain.** Reducing it from 202.78 to 146.69 kg/s (ΔP from 80 to 41.9 kPa) increases η_ex by 1.15 points and ψ by 0.34 points, and lowers Ė_destruction by 111 kW (3.9%). The price is 249 kW less recovered duty and a 9.1 K hotter oil outlet.
- **ψ gives a more conservative reading than η_ex.** The η_ex gain (1.15 points) is about 3.3 times the ψ gain (0.34 points), because the gas leaves 7.9 K hotter and the exergy lost with the stack gas rises from 911 to 996 kW. η_ex does not see that loss.
- **Gas flow and gas inlet temperature give no actionable gain.** They give ψ about +0.1 point each, and η_ex is unchanged for the gas flow. They are set by the turbine operating point, so changing them means part-load operation or a gas bypass, and a bypass moves exergy outside the unit boundary where ψ is evaluated.
- **The reboiler side is not modeled.** The oil inlet temperature is kept at 141 °C and no reboiler duty was available. A lower oil flow is acceptable only if the reboiler circuit can operate with the reduced circulation, and the 249 kW of duty given up by the WHRU must then be supplied by the downstream fired heater. The pumping power saved (12.8 kW) is much smaller than that.

Level 2 (the three parameters optimized together) and the scenario runs over T0 and the duty-retention level will be added later.

## Tools

- **Microsoft Excel**: heat transfer and exergy model, parametric tables and calculations.
- **Excel Solver (GRG Nonlinear)**: constrained optimization with the sensitivity report.
- **Veusz**: scientific plots of Ė_destruction, η_ex and η_Th for each parametric study.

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
- The installed geometry is fixed, so only operating parameters are considered. Level 2 of the optimization is not included yet.
- In the T0 study, T0 is treated as a reference-state change only; the gas inlet temperature and flow are kept fixed.
- Gas and oil properties are constant in all studies. The oil flow in the ΔP study follows the power law with n = 2, the gas-side film resistance scales with ṁ_g^−0.65 and the oil-side film coefficient with ṁ_o^0.8; these exponents are model assumptions.
- The duty-retention level (98%) is a modeling choice made because no reboiler duty data is available; the optima depend directly on it.
- Exergy efficiencies depend on the reference temperature and are quoted at T0 = 25 °C unless stated otherwise.
- All values are model results and not plant measurements.
