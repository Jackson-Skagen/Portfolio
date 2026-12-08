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

<details class="written-work" id="handwritten-work">
  <summary>View all handwritten work (3 pages)</summary>
  <figure>
    <figcaption>Page 1 of 3: Operating pressures, refrigerant states, and cycle calculations. <a href="{{ '/assets/images/handwritten-work-1.webp' | relative_url }}" aria-label="Open page 1 full size">Open full size</a></figcaption>
    <img src="{{ '/assets/images/handwritten-work-1.webp' | relative_url }}" alt="Handwritten work, page 1: operating pressures, refrigerant states, and cycle calculations." width="1314" height="1700" loading="lazy" decoding="async">
  </figure>
  <figure>
    <figcaption>Page 2 of 3: Performance changes and conversion discussion. <a href="{{ '/assets/images/handwritten-work-2.webp' | relative_url }}" aria-label="Open page 2 full size">Open full size</a></figcaption>
    <img src="{{ '/assets/images/handwritten-work-2.webp' | relative_url }}" alt="Handwritten work, page 2: performance changes and conversion discussion." width="1314" height="1700" loading="lazy" decoding="async">
  </figure>
  <figure>
    <figcaption>Page 3 of 3: State table, performance comparison, and engineering discussion. <a href="{{ '/assets/images/handwritten-work-3.webp' | relative_url }}" aria-label="Open page 3 full size">Open full size</a></figcaption>
    <img src="{{ '/assets/images/handwritten-work-3.webp' | relative_url }}" alt="Handwritten work, page 3: state table, performance comparison, and engineering discussion." width="1314" height="1700" loading="lazy" decoding="async">
  </figure>
</details>

## What changes in the system?

At the same evaporator temperature, R-1234yf absorbs less heat per kilogram. It therefore needs about 33% more mass flow for the same cooling capacity. Its lower specific volume limits the increase in compressor inlet volume flow to about 13%. Compressor power rises and cooling COP falls from 3.63 to 3.30.

The expansion valve has to pass a higher mass flow across a smaller pressure drop. It may need a different opening size to meet that operating point.
