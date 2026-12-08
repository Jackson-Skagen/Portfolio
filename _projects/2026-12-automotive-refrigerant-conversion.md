---
layout: project
title: Automotive A/C Refrigerant Conversion
description: MAE 2210 thermodynamics case study comparing R-134a and R-1234yf at the same cooling capacity.
technologies: [MAE 2210, Thermodynamics]
---

## Objective

Compare R-1234yf with R-134a at the same 6.50 kW of cooling, with the evaporator at 5 °C and the condenser at 50 °C.

## R-1234yf state data

| State | Location | Pressure (bar abs) | Enthalpy (kJ/kg) |
| --- | --- | ---: | ---: |
| 1 | Compressor inlet | 3.73 | 366.52 |
| 2s | Isentropic discharge reference | 13.02 | 388.56 |
| 2 | Actual compressor discharge | 13.02 | 395.91 |
| 3 | Condenser outlet | 13.02 | 269.85 |
| 4 | Expansion valve outlet | 3.73 | 269.85 |

At state 1, the specific volume was 0.0482 m³/kg and the specific entropy was 1.5987 kJ/(kg·K). At state 4, the calculated vapor quality was approximately 0.396.

## Selected calculations

- **Refrigeration effect:** 366.52 − 269.85 = 96.67 kJ/kg.
- **Refrigerant mass flow:** 6.50 kW ÷ 96.67 kJ/kg ≈ 0.067 kg/s.
- **Compressor power:** 0.067 kg/s × (395.91 − 366.52) kJ/kg ≈ 1.969 kW.
- **Cooling COP:** 6.50 kW ÷ 1.969 kW ≈ 3.30.

## Performance comparison

| Quantity | R-134a | R-1234yf |
| --- | ---: | ---: |
| Cooling capacity (kW) | 6.50 | 6.50 |
| Evaporator pressure (bar abs) | 3.626 | 3.73 |
| Condenser pressure (bar abs) | 13.189 | 13.02 |
| Compressor pressure ratio | 3.64 | 3.491 |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 |
| Refrigerant mass flow (kg/s) | 0.05031 | 0.067 |
| Compressor power (kW) | 1.79 | 1.969 |
| Cooling COP | 3.63 | 3.30 |
| Condenser heat rejection (kW) | 8.29 | 8.469 |
| Compressor inlet volume flow (m³/s) | 0.00283 | 0.0032 |

<details class="written-work">
  <summary>View my handwritten comparison table</summary>
  <img src="{{ '/assets/images/handwritten-performance-comparison.webp' | relative_url }}" alt="Handwritten R-134a and R-1234yf performance comparison from my submitted work." loading="lazy">
</details>

## What changes in the system?

At the same evaporator temperature, R-1234yf absorbs less heat per kilogram. It therefore needs about 33% more mass flow for the same cooling capacity. Its lower specific volume limits the increase in compressor inlet volume flow to about 13%. Compressor power rises and cooling COP falls from 3.63 to 3.30.

The expansion valve has to pass a higher mass flow across a smaller pressure drop. It may need a different opening size to meet that operating point.
