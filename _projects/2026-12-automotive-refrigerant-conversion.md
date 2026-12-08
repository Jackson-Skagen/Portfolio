---
layout: project
title: Automotive A/C Refrigerant Conversion
description: Compared R-134a and R-1234yf at the same cooling capacity to estimate the impact on compressor sizing and power.
technologies: [Thermodynamics, Refrigeration, Engineering analysis]
image: /assets/images/refrigeration.svg
imagealt: Schematic of a four-component vapor-compression refrigeration cycle.
featured: true
---

## Design question

Can an automotive air-conditioning system switch from R-134a to R-1234yf while still delivering 6.50 kW of cooling? This MAE 2210 study held the evaporator and condenser saturation temperatures at 5 °C and 50 °C so that the effects of the refrigerant change could be compared directly.

## Method

Built a state table from the refrigerant property data, checked the phases at the compressor and expansion-valve states, and applied the specified 75% compressor isentropic efficiency. Steady-flow energy balances gave the refrigerant mass flow, compressor power, and cooling coefficient of performance (COP).

## Results

| Metric | R-134a baseline | R-1234yf estimate |
| --- | ---: | ---: |
| Cooling capacity | 6.50 kW | 6.50 kW |
| Refrigerant mass flow | 0.0503 kg/s | 0.067 kg/s |
| Compressor power | 1.79 kW | 1.97 kW |
| Cooling COP | 3.63 | 3.30 |

At the same cooling capacity, the model predicts about one-third more refrigerant mass flow and about 10% more compressor power. The compressor displacement depends on inlet **volumetric** flow, not mass flow alone. The change in mass flow and operating pressures also means the expansion valve would need to be checked for the new operating point. This was a cycle analysis, not a hardware validation.
