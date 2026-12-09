---
layout: project
title: Automobile Air-Conditioning System
description: R-134a Baseline and Conversion to R-1234yf
technologies:
  - 2026
  - MAE 2210
featured: true
image: /assets/images/thermo-cycle.png
imagealt: Vapor-compression refrigeration cycle diagram
---

## Project resources

- [Download the R-1234yf property tables (XLSX)]({{ '/assets/images/R1234yf_Property_Tables_MAE2210_Textbook_Format.xlsx' | relative_url }})

## Objective

Redesign an automobile vapor-compression air-conditioning system to use R-1234yf instead of R-134a while maintaining the same 6.50 kW evaporator cooling capacity and the same evaporator temperature. The analysis establishes the complete R-134a baseline, then determines the operating conditions and performance of the R-1234yf replacement.

The purpose is to quantify how refrigerant property differences affect pressure ratios, mass flow, compressor power, COP, condenser heat rejection, and compressor displacement while the required cooling service remains unchanged.

## System description and assumptions

The system is a conventional vapor-compression refrigeration cycle consisting of a compressor, condenser, expansion valve, and evaporator. The refrigerant follows the sequence:

**compressor inlet (1) → compressor outlet (2) → condenser outlet (3) → expansion-valve outlet (4) → evaporator inlet (1)**

For both refrigerants, the analysis assumes:

- Steady-state operation
- Negligible pressure losses in the evaporator, condenser, and connecting lines
- Saturated vapor entering the compressor with zero suction superheat
- Saturated liquid leaving the condenser with zero liquid subcooling
- Isenthalpic expansion: `h4 = h3`
- Compressor isentropic efficiency of 75%
- Negligible changes in kinetic and potential energy

## Fixed design requirements

| Parameter | Specified value |
|---|---:|
| Evaporator cooling capacity | 6.50 kW |
| Evaporator saturation temperature | 5 °C |
| Condenser saturation temperature | 50 °C |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Compressor isentropic efficiency | 75% |
| Expansion valve | Isenthalpic |

Holding both saturation temperatures fixed isolates the effects of changing refrigerant from ambient and heat-exchanger effects.

## Project report

<div class="project-report">
  <img src="{{ '/assets/images/MAE%202210%20Portfolio_project%20draft-8.jpg' | relative_url }}" alt="Part A: Determine the R-1234yf operating pressures">
  <img src="{{ '/assets/images/MAE%202210%20Portfolio_project%20draft-9.jpg' | relative_url }}" alt="Part B: Determine the four thermodynamic states">
  <img src="{{ '/assets/images/MAE%202210%20Portfolio_project%20draft-10.jpg' | relative_url }}" alt="Part C: Calculate R-1234yf system performance">
  <img src="{{ '/assets/images/MAE%202210%20Portfolio_project%20draft-11.jpg' | relative_url }}" alt="Part D: Evaluate the conversion">
</div>

## Conclusion

The conversion from R-134a to R-1234yf maintains the required cooling capacity of 6.50 kW while keeping the evaporator and condenser temperatures at 5°C and 50°C, respectively.

However, the conversion requires a 33.65% increase in refrigerant mass flow rate and a 14.58% increase in compressor displacement. Compressor power and condenser heat rejection increase by 10.52% and 2.27%, respectively, while the cooling COP decreases by 9.49%.

Changing the refrigerant affects how the entire air-conditioning system operates, even when the cooling capacity and operating temperatures remain the same. The compressor, expansion valve, and condenser may need to be adjusted to meet the operating requirements of R-1234yf.
