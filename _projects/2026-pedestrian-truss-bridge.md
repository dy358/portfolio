---
layout: project
title: Lightweight Pedestrian Truss Bridge
description: Design and analysis of a 12 m pedestrian bridge using two steel Pratt trusses.
technologies:
  - Statics
  - Truss analysis
featured: true
---

## Executive summary

This ENGRD 2020 project evaluates a lightweight pedestrian bridge spanning 12 m. The proposed design uses two identical, six-panel steel Pratt trusses. The final design has a combined truss-member mass of **377.1 kg**, a minimum calculated factor of safety of **6.26**, and a maximum downward deck-joint deflection of **3.265 mm**. It meets the assignment’s safety and deflection limits in the planar truss model and uses **42.2% less member mass** than the initial uniform-tube design.

## Design requirements

| Parameter | Requirement | Final design |
|---|---:|---:|
| Bridge span | 12.0 m | 12.0 m |
| Truss height | 2.0–3.0 m | 2.5 m |
| Bridge width | 2.0 m | 2.0 m |
| Total pedestrian load | 30 kN, uniformly distributed | 15.0 kN per side truss |
| Minimum factor of safety | 2.0 | 6.26 |
| Maximum vertical deflection | 25 mm | 3.265 mm |
| Supports | Pin and roller | Pin at B0, roller at B6 |
| Structural configuration | Planar, pin-jointed truss | Two identical longitudinal Pratt trusses |

## Geometry and design concept

Each longitudinal truss has six 2.0 m panels and a height of 2.5 m. The two trusses are spaced 2.0 m apart. For each side, the bottom joints are B0 through B6 and the top joints are T0 through T6, numbered from left to right. The bottom joints are at y = 0 and the top joints are directly above them at y = 2.5 m. The x-coordinates are 0, 2, 4, 6, 8, 10, and 12 m.

Adjacent joints are connected along both chords, and each bottom joint is connected vertically to its corresponding top joint. The diagonals are T0–B1, T1–B2, T2–B3, B3–T4, B4–T5, and B5–T6. Each diagonal is √(2.0² + 2.5²) = 3.2016 m long. This layout puts the longer diagonals in tension under the modeled loading and allows the compression members to be sized separately.

<!-- dimensioned geometry drawing:
![Dimensioned side view of the six-panel Pratt truss]({{ '/assets/images/truss-geometry.png' | relative_url }})
-->

## Loading and support reactions

The 30 kN pedestrian load is shared equally by the two trusses. For one truss, the equivalent line load is 15.0 kN ÷ 12.0 m = 1.25 kN/m. The deck load is transferred to the bottom joints by tributary length.

| Joints | Tributary length per joint | Downward pedestrian load per joint |
|---|---:|---:|
| B0 and B6 | 1.0 m | 1.25 kN |
| B1 through B5 | 2.0 m | 2.50 kN |

The seven joint loads sum to 2(1.25) + 5(2.50) = 15.00 kN per side. Member self-weight is included by applying half of each member’s weight to each of its two end joints. For the final design, one truss has a member mass of 188.55 kg, giving a self-weight of 188.55(9.81) ÷ 1000 = 1.8497 kN.

The symmetric loading puts the combined resultant at midspan. Moment and force equilibrium give

> ΣM<sub>B0</sub> = 12R<sub>B6,y</sub> − 6(15.000 + 1.8497) = 0  
> R<sub>B6,y</sub> = **8.4248 kN upward**  
> R<sub>B0,y</sub> = 16.8497 − 8.4248 = **8.4248 kN upward**  
> R<sub>B0,x</sub> = **0**

<!-- whole-truss free-body diagram:
![One side truss with pedestrian loads, member self-weight, and support reactions]({{ '/assets/images/truss-fbd.png' | relative_url }})
-->

## Member-force analysis

Each side truss has 14 joints, 25 members, and 3 support reactions. The triangulated geometry satisfies the planar determinacy count, m + r = 25 + 3 = 2(14). I used a planar truss stiffness model with axial member stiffness EA/L, horizontal and vertical restraints at B0, and a vertical restraint at B6. The member force is EA/L times the relative joint displacement projected along the member axis.

The table lists all 25 members by grouping mirrored pairs. A positive sign means tension and a negative sign means compression. The unit-load coefficients are for an upward unit load at B3 and are used in the deflection calculation.

| Members | Final axial force per member (kN) | Unit-load coefficient at B3 |
|---|---:|---:|
| B0–B1, B5–B6 | 0.000 | 0.0000 |
| B1–B2, B4–B5 | +5.584 | −0.4000 |
| B2–B3, B3–B4 | +8.935 | −0.8000 |
| T0–T1, T5–T6 | −5.584 | +0.4000 |
| T1–T2, T4–T5 | −8.935 | +0.8000 |
| T2–T3, T3–T4 | −10.052 | +1.2000 |
| B0–T0, B6–T6 | −7.109 | +0.5000 |
| B1–T1, B5–T5 | −4.370 | +0.5000 |
| B2–T2, B4–T4 | −1.577 | +0.5000 |
| B3–T3 | −0.154 | 0.0000 |
| T0–B1, B5–T6 | +8.939 | −0.6403 |
| T1–B2, B4–T5 | +5.363 | −0.6403 |
| T2–B3, B3–T4 | +1.788 | −0.6403 |

### Joint equilibrium check

At T0, the compressed end vertical pushes upward with 7.109 kN. Half the weight of each of the three members meeting there gives a combined 0.1288 kN downward. Assume the unknown diagonal and top-chord forces point away from T0.

> ΣF<sub>y</sub> = 7.109 − 0.1288 − N<sub>T0–B1</sub>(2.5/3.2016) = 0  
> N<sub>T0–B1</sub> = **+8.939 kN**  
> ΣF<sub>x</sub> = N<sub>T0–T1</sub> + 8.939(2.0/3.2016) = 0  
> N<sub>T0–T1</sub> = **−5.584 kN**

These results agree with the stiffness solution.

<!-- joint T0 FBD:
![Joint T0 equilibrium with three member forces and joint self-weight]({{ '/assets/images/truss-joint-t0.png' | relative_url }})
-->

## Material selection and safety checks

The members are modeled as square hollow steel tubes with E = 200 GPa, yield strength F<sub>y</sub> = 250 MPa, and density ρ = 7850 kg/m³. These are assumed properties for the course model. The calculations use ideal square corners and pin-ended members.

| Member group | Count per truss | Length each (m) | Tube size (mm) | Area (mm²) | Minimum factor of safety |
|---|---:|---:|---:|---:|---:|
| Bottom chord | 6 | 2.000 | 30 × 30 × 2 | 224 | 6.27 |
| Top chord | 6 | 2.000 | 60 × 60 × 3 | 684 | 17.01 |
| Verticals | 7 | 2.500 | 45 × 45 × 3 | 504 | 6.62 |
| Diagonals | 6 | 3.202 | 30 × 30 × 2 | 224 | 6.26 |

For an outside width b and wall thickness t, the cross-sectional properties are A = b² − (b − 2t)² and I = [b⁴ − (b − 2t)⁴]/12. Tension members were checked for yielding. Compression members were checked against the smaller of the yield load F<sub>y</sub>A and the Euler buckling load π²EI/L².

**Governing tension member, T0–B1.** The stress is 8939 N ÷ 224 mm² = 39.91 MPa. The factor of safety against yielding is 250 ÷ 39.91 = **6.26**.

**Governing compression member, B0–T0.** The section has A = 504 mm² and I = 148,932 mm⁴. The yield capacity is 250(504) = 126,000 N = 126.0 kN. The buckling capacity is π²(200,000)(148,932) ÷ 2500² = 47.04 kN. Buckling governs, giving a factor of safety of 47.04 ÷ 7.109 = **6.62**.

The minimum over all members is **6.26**, above the required **2.0**.

## Vertical deflection

I used the unit-load method with an upward unit load at the midspan deck joint B3. For each member, N is the actual axial force, n is the axial force per unit applied load, L is its length, and A is its area. The total displacement is the sum of NnL/(EA) over the 25 members.

For example, B2–B3 contributes

> (8934.7 N)(−0.8000)(2000 mm) ÷ [(200,000 N/mm²)(224 mm²)] = **−0.3191 mm**.

| Member group | Contribution to B3 displacement (mm) |
|---|---:|
| Bottom chord | −0.8376 |
| Top chord | −0.6270 |
| Verticals | −0.3238 |
| Diagonals | −1.4726 |
| **Total** | **−3.2610** |

The midspan joint moves **3.261 mm downward**. The stiffness model gives a maximum bottom-joint displacement of **3.265 mm downward** at B2 and B4. This is within the **25 mm** limit.

<!-- virtual-load sketch:
![Truss with an upward unit load at the center bottom joint B3]({{ '/assets/images/truss-unit-load.png' | relative_url }})
-->

## Structural mass and design iterations

The combined mass of both trusses is twice the sum of ρAL over the members of one truss. The final section groups give

> Bottom chords per side = 7850(6)(224 × 10⁻⁶)(2.0) = 21.10 kg  
> Top chords per side = 7850(6)(684 × 10⁻⁶)(2.0) = 64.43 kg  
> Verticals per side = 7850(7)(504 × 10⁻⁶)(2.5) = 69.24 kg  
> Diagonals per side = 7850(6)(224 × 10⁻⁶)(3.2016) = 33.78 kg  
> Total for both trusses = 2(188.55) = **377.1 kg**

| Design | Combined truss-member mass | Minimum factor of safety | Maximum deck-joint deflection |
|---|---:|---:|---:|
| Iteration 1 — 60 × 60 × 3 mm tubes throughout | 651.9 kg | 15.17 | 1.756 mm |
| Iteration 2 — group-specific tube sizes | 377.1 kg | 6.26 | 3.265 mm |

The initial uniform section met the requirements with a large margin. The second iteration retained the larger top-chord section for compression and reduced the sections of the bottom chord, diagonals, and verticals. Recalculating self-weight and member forces for Iteration 2 gave a mass reduction of (651.9 − 377.1) ÷ 651.9 × 100% = **42.2%**.

## Final design and recommendation

I recommend Iteration 2 for the course model. It uses less material than the initial design while meeting the specified factor of safety and deflection limits. The reported mass includes both longitudinal trusses. A complete bridge design would also need to account for the deck, gusset plates, connections, and transverse bracing, and evaluate out-of-plane stability and asymmetric loading.

<!-- annotated final design drawing:
![Final Pratt truss with tube sizes and bridge dimensions]({{ '/assets/images/truss-final.png' | relative_url }})
-->
