---
layout: project
title: Warren Truss Pedestrian Bridge
description: Lightweight 12 m steel footbridge designed with an equilateral Warren truss and member-by-member section sizing
technologies:
  - Statics
  - Truss Analysis
  - Python
featured: true
image: /assets/images/warren-truss-cover.svg
imagealt: Line diagram of a six-panel equilateral Warren truss, joints A to G along the bottom chord and H to M along the top chord, with the top chord drawn in red and all other members in blue
---

## Design Brief

The task was to design a 12 m long pedestrian bridge that carries a uniformly distributed pedestrian load of 30 kN. The design needs a factor of safety of at least 2 against both yielding and buckling, and its midspan vertical deflection has to stay under 25 mm. Within those limits, the goal was to make the bridge as light as possible.

My approach was to pick a geometry that keeps compression members short, and then size each *group* of members separately instead of using one tube size everywhere. Members in tension only need enough area to avoid yielding. Members in compression are governed by buckling, so they are the only ones that need to be stiffer.

## Geometry

![Six-panel equilateral Warren truss with joint labels, supports and section colors]({{ "/assets/images/warren-truss.svg" | relative_url }})

I chose a **Warren truss made of equilateral triangles**. The bottom chord is split into 6 panels of 2 m, and each top joint sits above the middle of a panel at a height of h = √3 m ≈ 1.73 m. This means:

- **every member is exactly 2 m long**, and every diagonal sits at 60° from horizontal
- there are no vertical members, so the truss has 23 members instead of 27
- the longest compression member is only 2 m, which matters because Euler buckling load drops with 1/L²

The bridge uses two identical side trusses spaced 2 m apart, with the deck spanning between their bottom chords. The truss is statically determinate: 13 joints give 2(13) = 26 equations, and there are 23 members plus 3 reaction components.

## Assumptions and Loading

- Each side truss is a planar, pin-jointed truss with a pin support at A and a roller at G.
- The 30 kN pedestrian load is split equally between the two trusses, so each one carries 15 kN, or 1.25 kN/m.
- The deck passes this load to the bottom chord joints by tributary length. That gives 2.5 kN at each interior joint B–F and 1.25 kN at each end joint A and G.
- The self-weight of each member is included in the final check by putting half of it on each of its two end joints.
- Steel properties: σ_y = 345 MPa, E = 200 GPa, ρ = 7850 kg/m³.

## Reactions

By symmetry, each support takes half of the 15 kN:

```text
ΣM_A = 0:  G_y(12) − 15(6) = 0   →  G_y = 7.50 kN ↑
ΣF_y = 0:  A_y + 7.50 − 15 = 0   →  A_y = 7.50 kN ↑
ΣF_x = 0:  A_x = 0
```

## Method of Joints (pedestrian load only)

All members are assumed to be in tension, so a negative result means compression. With 60° diagonals, sin 60° = 0.8660 and cos 60° = 0.5. Because the truss and its loading are symmetric about the vertical line through D, I only had to solve the left half.

**Joint A**
```text
ΣF_y: 7.50 − 1.25 + F_AH sin60 = 0      →  F_AH = −7.217 kN  (C)
ΣF_x: F_AB + F_AH cos60 = 0              →  F_AB = +3.608 kN  (T)
```

**Joint H** (top joint, no external load)
```text
ΣF_y: −F_AH sin60 − F_HB sin60 = 0       →  F_HB = +7.217 kN  (T)
ΣF_x: −F_AH cos60 + F_HB cos60 + F_HI = 0 →  F_HI = −7.217 kN  (C)
```

**Joint B** (2.5 kN deck load)
```text
ΣF_y: F_HB sin60 + F_BI sin60 − 2.5 = 0  →  F_BI = −4.330 kN  (C)
ΣF_x: −F_AB + F_BC − F_HB cos60 + F_BI cos60 = 0
                                          →  F_BC = +9.382 kN  (T)
```

**Joint I**
```text
ΣF_y: −F_BI sin60 − F_IC sin60 = 0       →  F_IC = +4.330 kN  (T)
ΣF_x: −F_HI − F_BI cos60 + F_IC cos60 + F_IJ = 0
                                          →  F_IJ = −11.547 kN (C)
```

**Joint C**
```text
ΣF_y: F_IC sin60 + F_CJ sin60 − 2.5 = 0  →  F_CJ = −1.443 kN  (C)
ΣF_x: −F_BC + F_CD − F_IC cos60 + F_CJ cos60 = 0
                                          →  F_CD = +12.269 kN (T)
```

**Joint J**
```text
ΣF_y: −F_CJ sin60 − F_JD sin60 = 0       →  F_JD = +1.443 kN  (T)
ΣF_x: −F_IJ − F_CJ cos60 + F_JD cos60 + F_JK = 0
                                          →  F_JK = −12.990 kN (C)
```

**Check at Joint D:** 1.443 sin60 + 1.443 sin60 − 2.5 = 0 ✓

A useful pattern shows up here. The diagonal forces shrink toward midspan (7.2 → 4.3 → 1.4 kN) because they carry shear, while the chord forces grow toward midspan because they carry bending moment. The top chord is always in compression and the bottom chord is always in tension.

| Members | Force (kN) | Type |
|---|---|---|
| AB, FG | 3.608 | Tension |
| BC, EF | 9.382 | Tension |
| CD, DE | 12.269 | Tension |
| HI, LM | 7.217 | Compression |
| IJ, KL | 11.547 | Compression |
| JK | 12.990 | Compression |
| AH, MG | 7.217 | Compression |
| HB, FM | 7.217 | Tension |
| BI, LF | 4.330 | Compression |
| IC, EL | 4.330 | Tension |
| CJ, KE | 1.443 | Compression |
| JD, DK | 1.443 | Tension |

## Section Selection

Instead of one tube size for the whole truss, I split the members into three groups based on what limits them:

| Group | Governing check | Section (square hollow steel) | A (mm²) | I (mm⁴) | Mass (kg/m) |
|---|---|---|---|---|---|
| Top chord (HI–LM) | Buckling, highest compression | 40 × 40 × 2 mm | 304 | 73,365 | 2.386 |
| Bottom chord (AB–FG) | Yield, tension only | 30 × 30 × 2.5 mm | 275 | 34,948 | 2.159 |
| Diagonals | Buckling of end diagonals | 30 × 30 × 2.5 mm | 275 | 34,948 | 2.159 |

For a square tube with outer width b and wall thickness t:

```text
A = b² − (b − 2t)²        I = [b⁴ − (b − 2t)⁴] / 12

40×40×2:    A = 40² − 36² = 304 mm²        I = (40⁴ − 36⁴)/12 = 73,365 mm⁴
30×30×2.5:  A = 30² − 25² = 275 mm²        I = (30⁴ − 25⁴)/12 = 34,948 mm⁴
```

Hollow tubes put the material far from the centroid, which gives a high I for the area used. That is exactly what a buckling-limited member needs.

## Self-Weight

```text
Top chord:    5 members × 2 m × 2.386 kg/m = 23.86 kg
Bottom chord: 6 members × 2 m × 2.159 kg/m = 25.91 kg
Diagonals:   12 members × 2 m × 2.159 kg/m = 51.81 kg
                                   one side = 101.58 kg
                              both trusses = 203.16 kg
W_side = 101.58 × 9.81 = 996 N ≈ 1.00 kN
```

Half of each member's weight goes to each of its end joints:

| Joint(s) | Self-weight (kN) | Deck load (kN) | Total (kN) |
|---|---|---|---|
| A, G | 0.0424 | 1.25 | 1.2924 |
| B – F | 0.0847 | 2.50 | 2.5847 |
| H, M | 0.0658 | 0 | 0.0658 |
| I – L | 0.0892 | 0 | 0.0892 |

With self-weight, the reactions become A_y = G_y = (15 + 0.996)/2 = 8.00 kN. I re-solved the truss with these joint loads using the same method of joints, and checked the results with a short Python stiffness-matrix script.

| Members | Force with self-weight (kN) | Type |
|---|---|---|
| AB, FG | 3.872 | Tension |
| BC, EF | 10.047 | Tension |
| CD, DE | 13.134 | Tension |
| HI, LM | 7.705 | Compression |
| IJ, KL | 12.337 | Compression |
| JK | 13.880 | Compression |
| AH, MG | 7.743 | Compression |
| HB, FM | 7.667 | Tension |
| BI, LF | 4.683 | Compression |
| IC, EL | 4.580 | Tension |
| CJ, KE | 1.595 | Compression |
| JD, DK | 1.492 | Tension |

Self-weight only raises member forces by about 7%, since the whole structure weighs roughly 2 kN against a 30 kN live load.

## Yield Check

```text
Bottom chord CD:  σ = 13,134 N / 275 mm² = 47.8 MPa   →  n = 345 / 47.8 = 7.22
Top chord JK:     σ = 13,880 N / 304 mm² = 45.7 MPa   →  n = 345 / 45.7 = 7.56
End diagonal AH:  σ =  7,743 N / 275 mm² = 28.2 MPa   →  n = 345 / 28.2 = 12.3
```

The minimum yield factor of safety is **7.22**, well above 2. Yielding is not what limits this design.

## Buckling Check

Each compression member is treated as a pinned–pinned Euler column with L = 2 m:

```text
P_cr = π² E I / L²

40×40×2:    P_cr = π²(200,000)(73,365) / 2000² = 36.20 kN
30×30×2.5:  P_cr = π²(200,000)(34,948) / 2000² = 17.25 kN
```

| Member | Section | \|F\| (kN) | P_cr (kN) | n_b |
|---|---|---|---|---|
| JK (top chord, midspan) | 40×40×2 | 13.880 | 36.20 | 2.61 |
| IJ, KL | 40×40×2 | 12.337 | 36.20 | 2.93 |
| HI, LM | 40×40×2 | 7.705 | 36.20 | 4.70 |
| AH, MG (end diagonals) | 30×30×2.5 | 7.743 | 17.25 | **2.23** |
| BI, LF | 30×30×2.5 | 4.683 | 17.25 | 3.68 |
| CJ, KE | 30×30×2.5 | 1.595 | 17.25 | 10.8 |

The governing member is the end diagonal AH (and MG by symmetry), with **n_b = 2.23 > 2** ✓.

## Deflection (Unit-Load Method)

To find the vertical deflection at midspan joint D, I applied a virtual 1 kN downward load at D and solved for the resulting member forces f_i. Then:

```text
δ_D = Σ F_i f_i L_i / (E A_i)
```

Because the sections differ, EA is not the same for every member: EA = 55,000 kN for the 30×30×2.5 tubes and 60,800 kN for the 40×40×2 tubes. Grouping the contributions:

| Group | Σ F f L / EA (mm) |
|---|---|
| Bottom chord | 2.093 |
| Top chord | 2.021 |
| Diagonals | 1.166 |
| **Total δ_D** | **5.28 mm** |

That is **5.28 mm < 25 mm** ✓, under a quarter of the allowable. My Python stiffness model gives the same 5.28 mm, which confirms the hand calculation.

## Design Iterations

| Iteration | Sections | Total mass | n_yield | n_buckling | δ_D | Result |
|---|---|---|---|---|---|---|
| 1 | All members 40×40×2 | 219.5 kg | 7.52 | 2.60 | 4.99 mm | Passes |
| 2 | Top 40×40×2, others 30×30×2.5 | **203.2 kg** | 7.22 | 2.23 | 5.28 mm | **Passes, lightest** |
| 3 | Top 40×40×2, bottom 30×30×2.5, diagonals 30×30×2 | 183.9 kg | 7.27 | 1.89 | 5.51 mm | Fails buckling (AH) |

Iteration 1 showed that one uniform section was oversized for most members: the tension members were working at less than 15% of yield. In iteration 2, I moved the bottom chord and diagonals down to 30×30×2.5, which saved 16 kg. In iteration 3, I tried thinner 30×30×2 diagonals, but the end diagonals' buckling factor dropped to 1.89. So the end diagonals set the lower limit on the diagonal size.

I also compared other truss shapes and heights in Python before settling on this one. Shorter trusses (around 1.5 m) came out slightly lighter on paper. I kept the equilateral geometry because the 60° angles and equal 2 m members make it simpler to fabricate and to check by hand, and it gives more margin on deflection.

## Final Design

| Property | Value | Requirement |
|---|---|---|
| Truss type | Equilateral Warren, 6 panels, h = 1.73 m | — |
| Sections | Top chord 40×40×2; bottom chord and diagonals 30×30×2.5 | — |
| Total truss mass (both sides) | **203.2 kg** | Minimize |
| Minimum yield factor of safety | 7.22 | ≥ 2 ✓ |
| Minimum buckling factor of safety | 2.23 (end diagonals) | ≥ 2 ✓ |
| Midspan deflection | 5.28 mm | < 25 mm ✓ |

The final bridge uses two equilateral Warren trusses and meets every requirement at **203 kg**. Three choices made it light: short 2 m compression members, sizing members by how they actually fail, and using a larger tube only for the top chord.

**Limitations:** These results are for an idealized pin-jointed model with static, symmetric loading. A full design would also need to check unsymmetric (half-span) pedestrian loading, lateral bracing of the top chord, connection design, and dynamic or vibration comfort. Thin-walled tubes also need a local-buckling check. Those were outside the scope of this project.
