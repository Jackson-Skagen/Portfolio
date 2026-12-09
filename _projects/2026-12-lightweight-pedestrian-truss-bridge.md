---
layout: project
title: Lightweight Pedestrian Truss Bridge
description: A 12 m pedestrian bridge concept sized for a 30 kN pedestrian load, with member self-weight included in the final truss checks.
technologies: [ENGRD 2020, Statics]
---

## Design objective

Use as little material as possible while supporting the specified pedestrian load. The concept uses two identical, planar, pin-jointed trusses across a 2.0 m bridge width. Each truss has a 12.0 m span, a 2.5 m peak height, a pin at A, and a roller at B. The design limits are a minimum factor of safety of **2.0** and a maximum vertical deflection of **25 mm**.

| Final result | Value |
| --- | ---: |
| Mass of the two longitudinal trusses | 32.12 kg |
| Maximum vertical deflection | 25.00 mm at joint C |
| Minimum factor of safety | 2.099, Euler buckling of DE and EF |

The mass is for the modeled truss members only, not the deck, connections, or transverse bracing. The results apply to the idealized course model, not a construction design.

## Truss geometry and loading

<figure>
  <a href="{{ '/assets/images/truss-bridge/truss-elevation.svg' | relative_url }}"><img src="{{ '/assets/images/truss-bridge/truss-elevation.svg' | relative_url }}" alt="Dimensioned truss elevation: 12 m span, 2.5 m peak height, pin at A and roller at B, with compression and tension members distinguished." width="800" height="407"></a>
  <figcaption>Final elevation redrawn from the handwritten geometry. Select the drawing to open it full size.</figcaption>
</figure>

The 30 kN pedestrian load is split equally between the two trusses. On one truss, the equivalent joint loads are 3.75 kN at A, 7.50 kN at C, and 3.75 kN at B. Each member's self-weight was modeled as two equal vertical loads, one at each end. Whole-truss equilibrium gives equal vertical reactions: **7.500 kN** per support before self-weight and **7.579 kN** after. The horizontal reaction is zero.

## Member forces and section selection

Member forces were obtained by enforcing horizontal and vertical equilibrium at the joints, then using symmetry for the right half. The material model uses **7075-T6 aluminum**, with density 2,800 kg/m³, elastic modulus 71 GPa, and yield strength 483 MPa. Square tubes put material away from the center, increasing their resistance to column buckling. The tension members use a common solid rod diameter.

<div style="overflow-x:auto" role="region" aria-label="Member forces and factors of safety" tabindex="0" markdown="1">

| Members | Final cross section | Pedestrian load only (kN) | With self-weight (kN) | Yield FoS | Euler FoS |
| --- | --- | ---: | ---: | ---: | ---: |
| AD, BF | 50 × 50 × 0.85 mm square tube | 6.760 C | 6.886 C | 11.721 | 2.107 |
| DE, EF | 100 × 100 × 1.00 mm square tube | 9.487 C | 9.600 C | 19.924 | 2.099 |
| AC, BC | Ø8.59335 mm solid rod | 5.625 T | 5.730 T | 4.889 | n/a |
| CD, CF | Ø8.59335 mm solid rod | 3.457 T | 3.460 T | 8.097 | n/a |
| CE | Ø8.59335 mm solid rod | 6.000 T | 6.018 T | 4.655 | n/a |

</div>

C = compression; T = tension. The yielding check uses the axial force magnitude divided by area. The compression members also use the pin-ended Euler load, P<sub>cr</sub> = π²EI/L², divided by the compressive force. Buckling, rather than yielding, governs the compression sections.

## Deflection, mass, and design iterations

1. **Start with pedestrian load only.** At the selected outside widths, Euler buckling gave starting wall thicknesses of about 0.789 mm for AD/BF and 0.940 mm for DE/EF.
2. **Allow for truss self-weight.** Increase those walls to 0.85 mm and 1.00 mm, respectively. Recalculate the applied joint loads and member forces using the final sections.
3. **Size the tension rods for stiffness.** Apply a virtual downward load at C and sum the contributions NnL/(EA), where N is the real member force and n is the member force per unit virtual load. A common rod area of 57.9983 mm² (Ø8.59335 mm) puts the calculated deflection at the 25 mm limit. A separate stiffness calculation for the same model checked all joints: C moved 25.00 mm downward, E 21.35 mm, and D and F 12.59 mm each.
4. **Sum the member masses.** Using m = ρΣ(AL) across all nine members gives 16.06 kg per truss and 32.12 kg for both.

The thin tube walls and zero nominal deflection margin are limitations of the analytical sizing. A follow-on design should use available stock, check local wall buckling and joints, and account for deck, bracing and other loads before choosing sections. The reported diameter is the calculated minimum for this particular section grouping and model, not a claim of a global weight optimum.

<details class="written-work" id="handwritten-work">
  <summary>View all handwritten work (5 pages)</summary>
  <figure>
    <figcaption>Page 1 of 5: Initial sketch, free-body diagrams, and joint equilibrium at A and D. <a href="{{ '/assets/images/truss-bridge/work-1.webp' | relative_url }}" aria-label="Open handwritten page 1 full size">Open full size</a></figcaption>
    <img src="{{ '/assets/images/truss-bridge/work-1.webp' | relative_url }}" alt="Handwritten page 1: Initial sketch, free-body diagrams, and joint equilibrium at A and D." width="1818" height="2350" loading="lazy" decoding="async">
  </figure>
  <figure>
    <figcaption>Page 2 of 5: Joint C, baseline member forces, and compression sizing. <a href="{{ '/assets/images/truss-bridge/work-2.webp' | relative_url }}" aria-label="Open handwritten page 2 full size">Open full size</a></figcaption>
    <img src="{{ '/assets/images/truss-bridge/work-2.webp' | relative_url }}" alt="Handwritten page 2: Joint C, baseline member forces, and compression sizing." width="1818" height="2350" loading="lazy" decoding="async">
  </figure>
  <figure>
    <figcaption>Page 3 of 5: Compression tube sections and member self-weight. <a href="{{ '/assets/images/truss-bridge/work-3.webp' | relative_url }}" aria-label="Open handwritten page 3 full size">Open full size</a></figcaption>
    <img src="{{ '/assets/images/truss-bridge/work-3.webp' | relative_url }}" alt="Handwritten page 3: Compression tube sections and member self-weight." width="1818" height="2350" loading="lazy" decoding="async">
  </figure>
  <figure>
    <figcaption>Page 4 of 5: Revised member forces and virtual-work deflection calculation. <a href="{{ '/assets/images/truss-bridge/work-4.webp' | relative_url }}" aria-label="Open handwritten page 4 full size">Open full size</a></figcaption>
    <img src="{{ '/assets/images/truss-bridge/work-4.webp' | relative_url }}" alt="Handwritten page 4: Revised member forces and virtual-work deflection calculation." width="1818" height="2350" loading="lazy" decoding="async">
  </figure>
  <figure>
    <figcaption>Page 5 of 5: Final dimensions, mass, and factors of safety. <a href="{{ '/assets/images/truss-bridge/work-5.webp' | relative_url }}" aria-label="Open handwritten page 5 full size">Open full size</a></figcaption>
    <img src="{{ '/assets/images/truss-bridge/work-5.webp' | relative_url }}" alt="Handwritten page 5: Final dimensions, mass, and factors of safety." width="1818" height="2350" loading="lazy" decoding="async">
  </figure>
</details>

## AI disclosure

ChatGPT assisted during problem solving with explanations of Euler buckling, unit-load deflection, and minimum section sizing. Example prompts included “Does adding the weight make buckling worse?” and “Show full work for the version finding minimum thickness.” The work progressed from initial compression sizing to the self-weight update and minimum tension-rod area shown in the handwritten pages.

For this website, the request was “Can you add this based on the attached instructions to another page on my github”. ChatGPT organized the five-page calculation record, redrew its geometry, formatted the results, and published this page. The write-up was checked against the handwritten dimensions and force table. A separate linear truss stiffness calculation using the listed joints, sections, and lumped self-weight reproduced the final forces, reactions, mass, and center deflection to the displayed precision.
