---
layout: project
title: Lightweight Pedestrian Truss Bridge
description: Design and analysis of a 12 m pedestrian bridge using two steel Pratt trusses.
technologies:
  - Statics
  - Truss analysis
featured: true
image: /assets/images/truss-final.png
imagealt: Hand-drawn Pratt truss showing bridge dimensions and steel tube sizes.
---

## Executive summary

This project evaluates a lightweight pedestrian bridge spanning 12 m. The proposed bridge uses two identical six-panel steel Pratt trusses spaced 2.0 m apart.

The final design has a combined truss-member mass of **377.1 kg**, a minimum calculated factor of safety of **6.26**, and a maximum deck-joint displacement of **3.261 mm downward**. It satisfies the specified safety and deflection limits in the idealized planar model.

Compared with an initial design using the same large tube section throughout, selecting different sections for different member groups reduces truss-member mass by **42.2%**.

## Design requirements

| Parameter | Requirement | Selected design or result |
|---|---|---|
| Span | 12.0 m | 12.0 m |
| Truss height | 2.0–3.0 m | 2.5 m |
| Bridge width | 2.0 m | 2.0 m |
| Pedestrian load | 30 kN total, uniformly distributed | 15.0 kN per side truss |
| Minimum factor of safety | 2.0 | 6.26 |
| Maximum vertical displacement | 25 mm | 3.265 mm over all joints |
| Supports | Pin and roller | Pin at B0 and roller at B6 |
| Structural configuration | Planar, pin-jointed truss | Two matching longitudinal Pratt trusses |

## Geometry and design concept

Each side truss has six panels, each 2.0 m long. The selected height is 2.5 m.

Bottom joints B0 through B6 have x-coordinates of 0, 2, 4, 6, 8, 10, and 12 m, with y = 0. Top joints T0 through T6 are directly above the corresponding bottom joints at y = 2.5 m.

The members consist of six bottom-chord segments, six top-chord segments, seven verticals, and six diagonals. The diagonals are T0–B1, T1–B2, T2–B3, B3–T4, B4–T5, and B5–T6.

The length of each diagonal is

> Ld = √(panel width² + height²)  
> Ld = √(2.0² + 2.5²) = **3.20156 m**

The horizontal and vertical direction factors used to resolve diagonal forces are

> c = 2.0/Ld = **0.624695**  
> s = 2.5/Ld = **0.780869**

The Pratt arrangement places the longer diagonals in tension under the modeled loading. Compression members can then be sized separately to provide buckling resistance.

![Dimensioned Pratt truss]({{ '/assets/images/truss-geometry.png' | relative_url }})

*Figure 1. Dimensioned side view of one longitudinal truss. The bridge has two matching side trusses spaced 2.0 m apart.*

## Analysis assumptions

The analysis uses straight members connected by ideal pins. Loads act at joints, and members carry axial forces.

The deck transfers the uniformly distributed pedestrian load to the bottom joints. The two side trusses share this load equally. Member self-weight is included by assigning half of each member’s weight to each end joint.

The assumed steel properties are

- Young’s modulus, E = **200 GPa**
- Yield strength, Fᵧ = **250 MPa**
- Density, ρ = **7850 kg/m³**

Tube section properties are calculated using ideal square corners. Compression members are treated as pin-ended, with effective lateral restraint assumed at the joints.

The reported mass includes the two longitudinal trusses. Decking, connections, gusset plates, and transverse bracing require additional weight allowances and design checks.

## Section selection and member self-weight

The first design used 60 × 60 × 3 mm square hollow tubes throughout. A second iteration used different sections for the chords, verticals, and diagonals.

The calculations below describe the second iteration. Its self-weight, member forces, safety factors, and deflections were recalculated after changing the tube sizes.

For outside width b and wall thickness t,

> Area: A = b² − (b − 2t)²  
> Second moment of area: I = [b⁴ − (b − 2t)⁴]/12

For example, the 30 × 30 × 2 mm tube has

> A = 30² − 26² = **224 mm²**  
> I = (30⁴ − 26⁴)/12 = **29,418.7 mm⁴**

| Member group | Count per side | Length each (m) | Tube size (mm) | A (mm²) | I (mm⁴) |
|---|---:|---:|---|---:|---:|
| Bottom chord | 6 | 2.000 | 30 × 30 × 2 | 224 | 29,418.7 |
| Top chord | 6 | 2.000 | 60 × 60 × 3 | 684 | 371,412 |
| Verticals | 7 | 2.500 | 45 × 45 × 3 | 504 | 148,932 |
| Diagonals | 6 | 3.20156 | 30 × 30 × 2 | 224 | 29,418.7 |

For each member,

> mᵢ = ρAᵢLᵢ  
> Wᵢ = mᵢg

Using areas in m² and g = 9.81 m/s² gives

| Member type | Mass of one member (kg) | Weight of one member (kN) |
|---|---:|---:|
| Bottom-chord segment | 3.5168 | 0.03450 |
| Top-chord segment | 10.7388 | 0.10535 |
| Vertical | 9.8910 | 0.09703 |
| Diagonal | 5.6296 | 0.05523 |

Half of each member’s weight is assigned to each connected joint. For example,

> Self-weight at B0 = ½[W(B0–B1) + W(B0–T0)]  
> Self-weight at B0 = **0.065765 kN**

At T0, the three connected members contribute

> Self-weight at T0 = ½[W(T0–T1) + W(B0–T0) + W(T0–B1)]  
> Self-weight at T0 = **0.128802 kN**

## Pedestrian loading and joint loads

Each side truss supports half the total pedestrian load.

> Wped = 30/2 = **15.00 kN per truss**  
> w = Wped/span = 15.00/12.0 = **1.25 kN/m**

Each interior bottom joint collects load from half a panel on either side. This gives a 2.0 m tributary length. An end joint collects load from half of one panel, giving a 1.0 m tributary length.

> Interior pedestrian load = w(2.0 m) = **2.50 kN**  
> End pedestrian load = w(1.0 m) = **1.25 kN**

The pedestrian loads sum to

> 5(2.50) + 2(1.25) = **15.00 kN**

The combined pedestrian and member-weight loads for the final design are listed below. All act downward. Mirrored joints have equal loads.

| Joints | Pedestrian load per joint (kN) | Member self-weight per joint (kN) | Combined load per joint (kN) |
|---|---:|---:|---:|
| B0, B6 | 1.250000 | 0.065765 | 1.315765 |
| B1, B5 | 2.500000 | 0.110628 | 2.610628 |
| B2, B4 | 2.500000 | 0.110628 | 2.610628 |
| B3 | 2.500000 | 0.138242 | 2.638242 |
| T0, T6 | 0 | 0.128802 | 0.128802 |
| T1, T5 | 0 | 0.181476 | 0.181476 |
| T2, T4 | 0 | 0.181476 | 0.181476 |
| T3 | 0 | 0.153863 | 0.153863 |

The member self-weight totals **1.84966 kN per side truss**. Therefore,

> Wtotal = Wped + Wself  
> Wtotal = 15.00 + 1.84966 = **16.84966 kN**

## Support reactions

The geometry and loading are symmetric, placing the resultant downward load at midspan.

Taking moments about B0,

> ΣM(B0) = 0  
> 12R(B6,y) − 6(16.84966) = 0  
> R(B6,y) = **8.42483 kN upward**

Vertical equilibrium gives

> ΣFᵧ = 0  
> R(B0,y) + R(B6,y) − 16.84966 = 0  
> R(B0,y) = **8.42483 kN upward**

There is no external horizontal load.

> ΣFₓ = 0  
> R(B0,x) = **0**

![Whole-truss free-body diagram]({{ '/assets/images/truss-fbd.png' | relative_url }})

*Figure 2. Pedestrian loads and reactions for one side truss. Member self-weight is included through the joint loads tabulated above.*

## Member-force analysis

Each side truss has 14 joints, 25 members, and 3 support reactions. The triangulated configuration satisfies the planar determinacy count

> m + r = 2j  
> 25 + 3 = 2(14)

The member forces can be found by progressing from the left support toward the center. Symmetry gives the corresponding forces on the right half.

Unknown member forces are assumed to act away from each joint. Positive results indicate tension, and negative results indicate compression. Calculations retain unrounded values internally, with rounded results shown below.

### Joint B0

The bottom chord is horizontal. Its force follows from horizontal equilibrium.

> ΣFₓ = N(B0–B1) = 0  
> N(B0–B1) = **0**

Vertical equilibrium gives

> ΣFᵧ = R(B0,y) + N(B0–T0) − 1.315765 = 0  
> N(B0–T0) = 1.315765 − 8.424830  
> N(B0–T0) = **−7.109064 kN**, compression

This compressed vertical pushes upward on T0.

### Joint T0

The known end-vertical force acts upward. The diagonal T0–B1 acts down and right when assumed in tension.

Using s = 0.780869,

> ΣFᵧ = 7.109064 − 0.128802 − sN(T0–B1) = 0  
> N(T0–B1) = (7.109064 − 0.128802)/s  
> N(T0–B1) = **+8.939097 kN**, tension

Using c = 0.624695,

> ΣFₓ = N(T0–T1) + cN(T0–B1) = 0  
> N(T0–T1) = −c(8.939097)  
> N(T0–T1) = **−5.584210 kN**, compression

![Joint T0 free-body diagram]({{ '/assets/images/truss-joint-t0.png' | relative_url }})

*Figure 3. Force directions used in the joint T0 calculation.*

### Joint B1

Diagonal T0–B1 pulls up and left on B1. The combined external load is 2.610628 kN downward.

> ΣFᵧ = N(B1–T1) + sN(T0–B1) − 2.610628 = 0  
> N(B1–T1) = 2.610628 − s(8.939097)  
> N(B1–T1) = **−4.369633 kN**, compression

Horizontal equilibrium gives

> ΣFₓ = −N(B0–B1) − cN(T0–B1) + N(B1–B2) = 0  
> N(B1–B2) = 0 + c(8.939097)  
> N(B1–B2) = **+5.584210 kN**, tension

### Joint T1

The compressed vertical pushes upward on T1. The joint self-weight is 0.181476 kN downward.

> ΣFᵧ = 4.369633 − 0.181476 − sN(T1–B2) = 0  
> N(T1–B2) = (4.369633 − 0.181476)/s  
> N(T1–B2) = **+5.363458 kN**, tension

Then

> ΣFₓ = −N(T0–T1) + N(T1–T2) + cN(T1–B2) = 0  
> N(T1–T2) = −5.584210 − c(5.363458)  
> N(T1–T2) = **−8.934735 kN**, compression

### Joint B2

The external downward load is 2.610628 kN.

> ΣFᵧ = N(B2–T2) + sN(T1–B2) − 2.610628 = 0  
> N(B2–T2) = 2.610628 − s(5.363458)  
> N(B2–T2) = **−1.577529 kN**, compression

Horizontal equilibrium gives

> N(B2–B3) = N(B1–B2) + cN(T1–B2)  
> N(B2–B3) = 5.584210 + c(5.363458)  
> N(B2–B3) = **+8.934735 kN**, tension

### Joint T2

The compressed vertical pushes upward with 1.577529 kN. Joint self-weight is 0.181476 kN downward.

> ΣFᵧ = 1.577529 − 0.181476 − sN(T2–B3) = 0  
> N(T2–B3) = (1.577529 − 0.181476)/s  
> N(T2–B3) = **+1.787819 kN**, tension

Horizontal equilibrium gives

> N(T2–T3) = N(T1–T2) − cN(T2–B3)  
> N(T2–T3) = −8.934735 − c(1.787819)  
> N(T2–T3) = **−10.051577 kN**, compression

### Center joints and symmetry

At B3, both adjacent diagonals pull upward. They have equal forces by symmetry.

> ΣFᵧ = N(B3–T3) + 2s(1.787819) − 2.638242 = 0  
> N(B3–T3) = **−0.153863 kN**, compression

At T3, this vertical provides 0.153863 kN upward, balancing the joint self-weight. Horizontal equilibrium gives equal forces in T2–T3 and T3–T4.

The remaining right-side forces mirror the left side.

### Complete member-force table

| Members | Force per member (kN) | Behavior |
|---|---:|---|
| B0–B1, B5–B6 | 0.000 | Zero axial force |
| B1–B2, B4–B5 | +5.584 | Tension |
| B2–B3, B3–B4 | +8.935 | Tension |
| T0–T1, T5–T6 | −5.584 | Compression |
| T1–T2, T4–T5 | −8.935 | Compression |
| T2–T3, T3–T4 | −10.052 | Compression |
| B0–T0, B6–T6 | −7.109 | Compression |
| B1–T1, B5–T5 | −4.370 | Compression |
| B2–T2, B4–T4 | −1.578 | Compression |
| B3–T3 | −0.154 | Compression |
| T0–B1, B5–T6 | +8.939 | Tension |
| T1–B2, B4–T5 | +5.363 | Tension |
| T2–B3, B3–T4 | +1.788 | Tension |

## Stress and factor-of-safety checks

Tension can cause a member to yield. Compression can cause yielding or buckling, so both capacities are checked.

The axial stress and yield capacity are

> σ = |N|/A  
> Pᵧ = FᵧA

For the assumed pin-ended compression members,

> Pcr = π²EI/(KL)²  
> K = 1

The safety factors are

> Tension: FS = Pᵧ/|N|  
> Compression: FS = min(Pᵧ, Pcr)/|N|

### Governing tension check

The outer diagonals carry the largest tensile stress. For T0–B1,

> σ = 8939.10 N / 224 mm² = **39.91 MPa**  
> FS = Fᵧ/σ = 250/39.91 = **6.26**

### Governing compression check

For end vertical B0–T0,

> Pᵧ = (250 N/mm²)(504 mm²) = **126.0 kN**  
> Pcr = π²(200,000 N/mm²)(148,932 mm⁴)/(2500 mm)²  
> Pcr = **47.04 kN**

Buckling gives the smaller capacity.

> FS = 47.04/7.109 = **6.62**

For the top chord, the yield and buckling capacities are 171.0 kN and approximately 183.3 kN. Using the maximum top-chord compression of 10.052 kN gives FS = 171.0/10.052 = **17.01**.

| Member group | Maximum axial stress magnitude (MPa) | Minimum calculated safety factor |
|---|---:|---:|
| Bottom chord | 39.89 | 6.27 |
| Top chord | 14.70 | 17.01 |
| Verticals | 14.11 | 6.62 |
| Diagonals | 39.91 | 6.26 |

The minimum calculated factor of safety is **6.26**, exceeding the required **2.0**.

## Vertical deflection by the unit-load method

To calculate displacement at B3, apply an upward unit load there. Solve the truss again with this unit load as the external loading for the virtual system.

Let Nᵢ be the actual member force and nᵢ be the axial force per unit applied load. The displacement is

> δ(B3) = Σ[NᵢnᵢLᵢ/(EAᵢ)]

The upward unit-load direction defines positive displacement upward.

![Unit-load diagram]({{ '/assets/images/truss-unit-load.png' | relative_url }})

*Figure 4. Upward unit load at the center deck joint B3.*

### Virtual member forces

The upward unit load produces downward reactions of 0.5 unit at each support.

At B0, vertical equilibrium gives a tensile end-vertical force of 0.5 unit. At T0,

> −0.5 − sn(T0–B1) = 0  
> n(T0–B1) = −0.5/s = **−0.640312**

Horizontal equilibrium then gives

> n(T0–T1) = −c(−0.640312) = **+0.400000**

Continuing joint equilibrium toward the center gives the coefficients below. These are member forces per unit upward applied load.

| Members | Unit-load coefficient |
|---|---:|
| B0–B1, B5–B6 | 0.0000 |
| B1–B2, B4–B5 | −0.4000 |
| B2–B3, B3–B4 | −0.8000 |
| T0–T1, T5–T6 | +0.4000 |
| T1–T2, T4–T5 | +0.8000 |
| T2–T3, T3–T4 | +1.2000 |
| B0–T0, B6–T6 | +0.5000 |
| B1–T1, B5–T5 | +0.5000 |
| B2–T2, B4–T4 | +0.5000 |
| B3–T3 | 0.0000 |
| All six diagonals | −0.640312 |

### Deflection calculation

Use actual member forces in N, lengths in mm, areas in mm², and E = 200,000 N/mm².

For example, member B2–B3 contributes

> NnL/(EA) = (8934.735)(−0.8000)(2000)/[(200,000)(224)]  
> Contribution = **−0.3191 mm**

Both B2–B3 and B3–B4 have this contribution. Summing the contributions of all 25 members gives

| Member group | Contribution to B3 displacement (mm) |
|---|---:|
| Bottom chord | −0.8376 |
| Top chord | −0.6270 |
| Verticals | −0.3238 |
| Diagonals | −1.4726 |
| Total | **−3.2610** |

The negative sign means that B3 moves downward.

Repeating the unit-load calculation at the other joints gives the following downward displacements.

| Joints | Downward displacement (mm) |
|---|---:|
| B0, B6 | 0.000 |
| B1, B5 | 1.800 |
| B2, B4 | 2.941 |
| B3 | **3.261** |
| T0, T6 | 0.176 |
| T1, T5 | 1.909 |
| T2, T4 | 2.980 |
| T3 | **3.265** |

The maximum deck-joint displacement is **3.261 mm at B3**. The maximum over all joints is **3.265 mm at T3**. Both are below the allowable **25 mm**.

## Structural mass

For two identical side trusses,

> mtotal = 2ρΣ(AᵢLᵢ)

Areas are converted from mm² to m².

> Bottom chord per side = 7850(6)(224 × 10⁻⁶)(2.0) = **21.10 kg**  
> Top chord per side = 7850(6)(684 × 10⁻⁶)(2.0) = **64.43 kg**  
> Verticals per side = 7850(7)(504 × 10⁻⁶)(2.5) = **69.24 kg**  
> Diagonals per side = 7850(6)(224 × 10⁻⁶)(3.20156) = **33.78 kg**

Using unrounded terms,

> Mass per side = **188.548 kg**  
> Combined truss-member mass = 2(188.548) = **377.1 kg**

This also confirms the self-weight used in the reaction and member-force calculations.

> Weight per side = 188.548(9.81)/1000 = **1.84966 kN**

## Comparison of design iterations

The initial design used 60 × 60 × 3 mm tubes throughout. The second iteration retained that section for the top chord and reduced the sizes of the bottom chord, diagonals, and verticals.

Self-weight, member forces, safety factors, and displacements were recalculated for both iterations.

| Design | Combined truss-member mass (kg) | Minimum safety factor | Maximum displacement over all joints (mm) |
|---|---:|---:|---:|
| Initial, uniform 60 × 60 × 3 mm tubes | 651.9 | 15.17 | 1.756 |
| Final, group-specific tube sizes | 377.1 | 6.26 | 3.265 |

The mass reduction is

> Reduction = [minitial − mfinal]/minitial × 100%  
> Reduction = (651.946 − 377.097)/651.946 × 100%  
> Reduction = **42.2%**

The smaller sections increase stress and deflection, but the final design remains within the specified limits. This makes the second iteration more material-efficient than the initial design.

## Final design and recommendation

![Final truss design]({{ '/assets/images/truss-final.png' | relative_url }})

*Figure 5. Final truss geometry and steel tube sizes.*

The second iteration is the preferred option of the two evaluated. It reduces truss-member mass by **42.2%** while maintaining a minimum calculated factor of safety of **6.26** and a maximum joint displacement of **3.265 mm**.

The comparison demonstrates the benefit of selecting member sizes according to their axial forces and buckling requirements. Further geometry and section trials could identify additional mass savings.

These results apply to the stated idealized course model. A complete bridge design would also evaluate deck and connection weight, transverse bracing, out-of-plane stability, local section behavior, connection capacity, and additional loading cases.