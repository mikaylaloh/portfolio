---
layout: project
title: Automobile Air-Conditioning System
description: R-134a Baseline and Conversion to R-1234yf
technologies:
  - 2026
  - MAE 2210
featured: true
image: /assets/images/thermo-project.svg
imagealt: Diagram-style thumbnail for an automobile air-conditioning analysis
---

## Project resources

- [Download the R-1234yf property tables (XLSX)]({{ '/assets/images/R1234yf_Property_Tables_MAE2210_Textbook_Format.xlsx' | relative_url }})
- [Download the project assignment (PDF)]({{ '/assets/images/MAE 2210 Portfolio_project draft.pdf' | relative_url }})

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

<div class="project-pdf">
  <iframe src="{{ '/assets/images/MAE 2210 Portfolio_project draft.pdf' | relative_url }}" title="MAE 2210 R-134a to R-1234yf project report"></iframe>
</div>

[Download the complete project PDF]({{ '/assets/images/MAE 2210 Portfolio_project draft.pdf' | relative_url }})
