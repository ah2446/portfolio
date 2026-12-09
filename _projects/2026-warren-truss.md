---
layout: project
title: Warren Truss Pedestrian Bridge
description: Lightweight 12 m steel footbridge for an Ithaca gorge, designed as a 6-panel Warren truss with members sized by failure mode
technologies:
  - Statics
  - Truss Analysis
  - Structural Design
featured: true
image: /assets/images/warren-cover.svg
imagealt: Six-panel Warren truss with joints A to G on the bottom members and H to M on the top members; the top members and end diagonals are drawn in red and all other members in blue
---

> **AI use:** This project was completed with substantial help from an AI assistant (Claude, by Anthropic). The [AI Use Disclosure](#ai-use-disclosure) at the bottom of this page explains what it did and how the results were checked.

## Executive Summary

The Ithaca community needs a lightweight pedestrian bridge to cross a 12 m gorge. The proposed design uses two identical **6-panel Warren trusses**, each **2.0 m tall**, placed 2.0 m apart. They are built from only two sizes of square hollow steel tube.

| Result | Value | Requirement |
|---|---|---|
| Total mass of both longitudinal trusses (excluding deck, transverse bracing and connection hardware) | **217.4 kg** | Minimize |
| Minimum factor of safety (buckling, top member JK) | **3.00** | ≥ 2.0 ✓ |
| Minimum factor of safety (yield, bottom member CD) | **8.31** | ≥ 2.0 ✓ |
| Maximum vertical deflection (joint D, idealized truss) | **4.29 mm** | ≤ 25 mm ✓ |

This is the lightest configuration among those evaluated. Most of the weight saving comes from sizing each member for the way it can actually fail. Members in tension only need enough area to avoid yielding, so they use the smaller tube. The larger tube is used only for the members carrying the most compression, where buckling governs.

## Design Objectives and Requirements

The truss must:

1. use a configuration suited to a 12 m span,
2. use a material and cross-section chosen for each member,
3. meet a factor of safety of at least 2.0, and
4. be as light as possible while meeting every requirement.

| Parameter | Specification | This design |
|---|---|---|
| Bridge span | 12 m | 12.0 m ✓ |
| Truss height | 2.0–3.0 m | 2.0 m ✓ |
| Bridge width | 2.0 m | Trusses 2.0 m apart ✓ |
| Maximum vertical load | 30 kN, uniformly distributed | 15 kN per truss ✓ |
| Minimum factor of safety | 2.0 | 3.00 ✓ |
| Maximum vertical deflection | 25 mm | 4.29 mm ✓ |
| Supports | Pin and roller | Pin at A, roller at G ✓ |
| Configuration | Planar, pin-jointed, straight members | ✓ |
| Rigid | — | Made entirely of triangles; m + r = 23 + 3 = 26 = 2j ✓ |
| Symmetric about centerline | — | Symmetric about the vertical line through D ✓ |
| Self-weight | Included in final check | ✓ |

## Initial Sketches and Proposed Geometry

![Initial sketches of the Pratt, Howe and Warren configurations considered, each with 6 panels]({{ "/assets/images/sketches.svg" | relative_url }})

I considered three common truss layouts for the bridge: Pratt, Howe and Warren, each with six 2 m panels. I set the truss height to 2.0 m, the minimum allowed. A taller truss lowers the force in the top and bottom members, but it also makes the diagonals longer, which adds material (see the height study further down).

**Top and bottom member forces.** The top members are in compression and the bottom members in tension, and both carry their largest force at midspan. To estimate it, I used the method of sections: cut the truss through the middle panel and take moments about the joint at the cut. The moment there is the same as for a simply supported beam under a uniform load, and dividing it by the height gives the member force:

```text
M_max = wL²/8 = (1.25)(12)²/8 = 22.5 kN·m
F_top ≈ F_bottom ≈ M_max / h = 22.5 / 2.0 = 11.25 kN
```

This matches the force in JK from the method of joints below. At the same height, it is the same for all three layouts, so the top and bottom members did not decide the choice.

**Diagonals and verticals.** The real difference between the layouts is in the members connecting the top and bottom: the diagonals, plus the verticals in the Pratt and Howe. A diagonal's force is roughly the shear divided by sin θ, and the shear is largest next to the supports, where V = 7.50 − 1.25 = 6.25 kN:

| Layout (6 panels, h = 2 m) | Diagonal angle | Longest diagonal in compression | Force |
|---|---|---|---|
| Pratt | 45° | Sloped end member, 2.83 m | 6.25 / 0.707 = 8.84 kN |
| Howe | 45° | Diagonals, 2.83 m | 6.25 / 0.707 = 8.84 kN |
| Warren | 63.4° | End diagonal, 2.24 m | 6.25 / 0.894 = 6.99 kN |

**Buckling.** Buckling is the limiting check for this bridge, and the Euler load drops with 1/L². Comparing the worst compression diagonal in each layout, using the same 40×40×2 mm tube (I = 73,365 mm⁴):

```text
Pratt / Howe:  P_cr = π²(200,000)(73,365) / 2828² = 18.1 kN  →  n = 18.1 / 8.84 = 2.05
Warren:        P_cr = π²(200,000)(73,365) / 2236² = 29.0 kN  →  n = 29.0 / 6.99 = 4.15
```

I selected the **Warren truss** because its worst compression diagonal is both shorter and less heavily loaded, which gives about twice the buckling margin with the same tube. Every diagonal is also the same length (2.236 m), which keeps fabrication simple.

**Weight.** Mass is total member length × mass per metre, so I also compared the total member length of one truss:

```text
Pratt / Howe:  bottom 12 + top 8 + verticals 5(2.0) + diagonals 6(2.828) = 46.97 m
Warren:        bottom 12 + top 10 + diagonals 12(2.236)                  = 48.83 m
```

The Warren truss uses only about 4% more length. Because its compression members are shorter and carry less force, they can use smaller tubes than the 2.83 m Pratt or Howe members would need for the same safety factor. That more than offsets the extra length.

## Dimensioned Engineering Drawing

![Dimensioned elevation of the Warren truss with 2 m panels, 2 m height, 2.236 m diagonals at 63.4 degrees, and a section view showing the two trusses 2 m apart]({{ "/assets/images/warren-dimensioned.svg" | relative_url }})

- 6 panels × 2.00 m = 12.00 m span; the top joints H–M sit above the panel midpoints at h = 2.00 m
- Diagonal length: L_d = √(1.0² + 2.0²) = √5 = 2.236 m
- Diagonal angle: θ = arctan(2.0 / 1.0) = 63.43°, so sin θ = 2/√5 = 0.8944 and cos θ = 1/√5 = 0.4472
- Joints: A–G along the bottom members, H–M along the top members

## Assumptions and Loading

- Each side truss is planar, made of straight members, with ideal pin joints; there is a pin support at A and a roller at G.
- The 30 kN pedestrian load is shared equally by the two trusses: **15 kN per truss**, or w = 15/12 = **1.25 kN/m**.
- The deck transfers load to the bottom joints in proportion to the length of deck each joint supports: **2.50 kN** at each interior joint B–F and **1.25 kN** at the end joints A and G.
- Members carry axial force only. Each member's self-weight is split into two halves, applied at its two end joints (final check only).
- Material: structural steel with σ_y = 345 MPa, E = 200 GPa, ρ = 7850 kg/m³.

## Free-Body Diagrams

![Free-body diagram of one side truss showing 1.25 kN loads at A and G, 2.50 kN loads at B to F, and reactions A_x, A_y and G_y]({{ "/assets/images/fbd-global.svg" | relative_url }})

**Whole-truss equilibrium** (pedestrian load only):

```text
ΣM_A = 0:  G_y(12) − 15(6) = 0        →  G_y = 7.50 kN ↑
ΣF_y = 0:  A_y + G_y − 15 = 0         →  A_y = 7.50 kN ↑
ΣF_x = 0:  A_x = 0
```

## Member-Force Analysis (Method of Joints)

![Free-body diagrams of joints A, H, B, I, C and J with every member force drawn as tension]({{ "/assets/images/fbd-joints.svg" | relative_url }})

Every member is first assumed to be in tension, so a negative result means compression. Because the truss and loading are symmetric about the vertical line through D, only the left half needs to be solved.

**Joint A** (net upward force 7.50 − 1.25 = 6.25 kN)
```text
ΣF_y: 6.25 + F_AH(0.8944) = 0              →  F_AH = −6.988 kN  (C)
ΣF_x: F_AB + F_AH(0.4472) = 0              →  F_AB = +3.125 kN  (T)
```

**Joint H** (no external load)
```text
ΣF_y: −F_AH(0.8944) − F_HB(0.8944) = 0     →  F_HB = +6.988 kN  (T)
ΣF_x: −F_AH(0.4472) + F_HB(0.4472) + F_HI = 0
                                            →  F_HI = −6.250 kN  (C)
```

**Joint B** (2.50 kN down)
```text
ΣF_y: F_HB(0.8944) + F_BI(0.8944) − 2.50 = 0  →  F_BI = −4.193 kN  (C)
ΣF_x: −F_AB + F_BC − F_HB(0.4472) + F_BI(0.4472) = 0
                                               →  F_BC = +8.125 kN  (T)
```

**Joint I**
```text
ΣF_y: −F_BI(0.8944) − F_IC(0.8944) = 0     →  F_IC = +4.193 kN  (T)
ΣF_x: −F_HI − F_BI(0.4472) + F_IC(0.4472) + F_IJ = 0
                                            →  F_IJ = −10.000 kN (C)
```

**Joint C** (2.50 kN down)
```text
ΣF_y: F_IC(0.8944) + F_CJ(0.8944) − 2.50 = 0  →  F_CJ = −1.398 kN  (C)
ΣF_x: −F_BC + F_CD − F_IC(0.4472) + F_CJ(0.4472) = 0
                                               →  F_CD = +10.625 kN (T)
```

**Joint J**
```text
ΣF_y: −F_CJ(0.8944) − F_JD(0.8944) = 0     →  F_JD = +1.398 kN  (T)
ΣF_x: −F_IJ − F_CJ(0.4472) + F_JD(0.4472) + F_JK = 0
                                            →  F_JK = −11.250 kN (C)
```

**Check at joint D:** 2 × 1.398 × 0.8944 − 2.50 = 0 ✓

| Members | Force (kN) | Type |
|---|---|---|
| AB, FG | 3.125 | T |
| BC, EF | 8.125 | T |
| CD, DE | 10.625 | T |
| HI, LM | 6.250 | C |
| IJ, KL | 10.000 | C |
| JK | 11.250 | C |
| AH, MG | 6.988 | C |
| HB, FM | 6.988 | T |
| BI, LF | 4.193 | C |
| IC, EL | 4.193 | T |
| CJ, KE | 1.398 | C |
| JD, DK | 1.398 | T |

The truss works like a beam. The top and bottom members carry the bending, so their forces grow toward midspan, with the top members in compression and the bottom members in tension. The diagonals carry the shear, so their forces get smaller toward midspan, and alternate between tension and compression.

## Material and Cross-Section Selection

**Material:** structural steel (σ_y = 345 MPa). It is stiff, strong for its weight, easy to weld, and readily available as hollow tube.

**Cross-section:** square hollow sections (SHS). Placing the material away from the centroid gives a high second moment of area I for the amount of material used, and it is the same about both axes. That makes SHS efficient for buckling-critical members.

```text
A = b² − (b − 2t)²          I = [b⁴ − (b − 2t)⁴] / 12

40×40×2 mm:    A = 40² − 36² = 304 mm²     I = (40⁴ − 36⁴)/12 = 73,365 mm⁴    m = ρA = 2.386 kg/m
30×30×2.5 mm:  A = 30² − 25² = 275 mm²     I = (30⁴ − 25⁴)/12 = 34,948 mm⁴    m = ρA = 2.159 kg/m
```

| Member group | Governing check | Section |
|---|---|---|
| Top members HI–LM (C) | Buckling, highest compression | 40×40×2 |
| End diagonals AH, MG (C) | Buckling, largest diagonal force | 40×40×2 |
| Bottom members AB–FG (T) | Yield | 30×30×2.5 |
| Interior diagonals (T and C) | Yield / buckling | 30×30×2.5 |

## Total Truss Mass

This mass covers the members of the two longitudinal trusses only. It excludes the deck, the transverse bracing between the trusses, and connection hardware (gusset plates, welds and bolts).

```text
Top members:     5 × 2.000 m = 10.000 m × 2.386 kg/m = 23.86 kg
End diagonals:   2 × 2.236 m =  4.472 m × 2.386 kg/m = 10.67 kg
Bottom members:  6 × 2.000 m = 12.000 m × 2.159 kg/m = 25.91 kg
Interior diags: 10 × 2.236 m = 22.361 m × 2.159 kg/m = 48.27 kg
                                         one truss = 108.71 kg
                                 total (2 trusses) = 217.42 kg
W_truss = 108.71 × 9.81 = 1066 N = 1.066 kN
```

## Final Verification Including Self-Weight

Half of each member's weight is added to each of its end joints:

| Joint(s) | Self-weight (kN) | Pedestrian load (kN) | Total (kN) |
|---|---|---|---|
| A, G | 0.0474 | 1.25 | 1.2974 |
| B, C, D, E, F | 0.0897 | 2.50 | 2.5897 |
| H, M | 0.0733 | 0 | 0.0733 |
| I, J, K, L | 0.0942 | 0 | 0.0942 |

```text
A_y = G_y = (15 + 1.066) / 2 = 8.033 kN
```

The truss was solved again by the method of joints with these joint loads:

| Members | Force (kN) | Type | Section | Stress (MPa) | Yield FoS |
|---|---|---|---|---|---|
| AB, FG | 3.368 | T | 30×30×2.5 | 12.25 | 28.2 |
| BC, EF | 8.736 | T | 30×30×2.5 | 31.77 | 10.9 |
| CD, DE | 11.420 | T | 30×30×2.5 | **41.53** | **8.31** |
| HI, LM | 6.699 | C | 40×40×2 | 22.04 | 15.7 |
| IJ, KL | 10.725 | C | 40×40×2 | 35.28 | 9.78 |
| JK | 12.067 | C | 40×40×2 | 39.69 | 8.69 |
| AH, MG | 7.531 | C | 40×40×2 | 24.77 | 13.9 |
| HB, FM | 7.449 | T | 30×30×2.5 | 27.09 | 12.7 |
| BI, LF | 4.554 | C | 30×30×2.5 | 16.56 | 20.8 |
| IC, EL | 4.448 | T | 30×30×2.5 | 16.18 | 21.3 |
| CJ, KE | 1.553 | C | 30×30×2.5 | 5.65 | 61.1 |
| JD, DK | 1.448 | T | 30×30×2.5 | 5.26 | 65.5 |

**Yield:** σ = F/A, and the factor of safety is n = σ_y / σ. The lowest value is in CD and DE: 345 / 41.53 = **8.31 ≥ 2** ✓

**Buckling:** each compression member is treated as a pinned–pinned Euler column, so P_cr = π²EI / L² and n_b = P_cr / |F|.

```text
40×40×2,   L = 2.000 m:  P_cr = π²(200,000)(73,365)/2000² = 36.20 kN
40×40×2,   L = 2.236 m:  P_cr = π²(200,000)(73,365)/2236² = 28.96 kN
30×30×2.5, L = 2.236 m:  P_cr = π²(200,000)(34,948)/2236² = 13.80 kN
```

| Member | \|F\| (kN) | P_cr (kN) | n_b |
|---|---|---|---|
| HI, LM | 6.699 | 36.20 | 5.40 |
| IJ, KL | 10.725 | 36.20 | 3.38 |
| **JK** | **12.067** | **36.20** | **3.00** |
| AH, MG | 7.531 | 28.96 | 3.85 |
| BI, LF | 4.554 | 13.80 | 3.03 |
| CJ, KE | 1.553 | 13.80 | 8.88 |

The lowest buckling factor of safety is **n_b = 3.00** (top member JK), which is ≥ 2 ✓. Buckling, not yield, is the limiting check, which is why the compression members drive the tube sizes.

## Vertical Deflection (Unit-Load Method)

A virtual 1 kN downward load is applied at midspan joint D. The resulting virtual member forces f_i are found the same way as the real forces. The deflection is then:

```text
δ_D = Σ F_i f_i L_i / (E A_i)
```

where F_i are the real member forces (with self-weight). The virtual reactions are 0.5 kN at each support, which gives:

| Members | F_i (kN) | f_i | L_i (m) | EA (kN) | F f L / EA (mm), both members |
|---|---|---|---|---|---|
| AB, FG | 3.368 | +0.250 | 2.000 | 55,000 | 0.061 |
| BC, EF | 8.736 | +0.750 | 2.000 | 55,000 | 0.476 |
| CD, DE | 11.420 | +1.250 | 2.000 | 55,000 | 1.038 |
| HI, LM | −6.699 | −0.500 | 2.000 | 60,800 | 0.220 |
| IJ, KL | −10.725 | −1.000 | 2.000 | 60,800 | 0.706 |
| JK | −12.067 | −1.500 | 2.000 | 60,800 | 0.595 |
| AH, MG | −7.531 | −0.559 | 2.236 | 60,800 | 0.310 |
| HB, FM | 7.449 | +0.559 | 2.236 | 55,000 | 0.339 |
| BI, LF | −4.554 | −0.559 | 2.236 | 55,000 | 0.207 |
| IC, EL | 4.448 | +0.559 | 2.236 | 55,000 | 0.202 |
| CJ, KE | −1.553 | −0.559 | 2.236 | 55,000 | 0.071 |
| JD, DK | 1.448 | +0.559 | 2.236 | 55,000 | 0.066 |
| **Total** | | | | | **4.29 mm** |

**δ_D = 4.29 mm ≤ 25 mm** ✓. D is at midspan, which is where a symmetric truss under symmetric load deflects the most.

This result comes only from the members stretching and shortening in the idealized pin-jointed truss. It does not include flexibility of the connections, deformation of the deck, or deformation of any bracing. With 4.29 mm against a 25 mm limit, there is a large margin for those effects.

## Comparison of Design Iterations

**Height study.** I compared heights by hand using the same estimates as before: top/bottom member force ≈ M/h, end-diagonal force ≈ V / sin θ, and diagonal length = √(1² + h²). The masses use the final tube sizes, and the factors of safety use the pedestrian load only:

| h (m) | Diagonal length (m) | Top/bottom member force (kN) | Total length per truss (m) | Mass (kg) | Interior diagonal BI, buckling n | Notes |
|---|---|---|---|---|---|---|
| 1.73 | 2.000 | 12.99 | 46.00 | 205.0 | 3.98 | **Rejected:** below the 2.0 m minimum height |
| **2.00** | **2.236** | **11.25** | **48.83** | **217.4** | **3.29** | **Selected** |
| 2.50 | 2.693 | 9.00 | 54.31 | 241.5 | 2.36 | 11% heavier |
| 3.00 | 3.162 | 7.50 | 59.95 | 266.3 | 1.75 ✗ | Heavier, and BI buckles: it would need bigger tubes |

A taller truss lowers the top and bottom member forces, but every diagonal gets longer. That adds length, and because P_cr ∝ 1/L², the longer diagonals also lose buckling capacity. Of the heights evaluated, the minimum height of 2.0 m gives the lightest design.

**Section iterations at h = 2.0 m:**

| # | Change | Mass (kg) | Min FoS | δ_D (mm) | Result |
|---|---|---|---|---|---|
| 1 | All members 40×40×2 | 233.1 | 2.98 | 4.08 | Pass, but tension members are oversized |
| 2 | Bottom members → 30×30×2.5 | 227.6 | 2.99 | 4.22 | Pass |
| 3 | Tension diagonals → 30×30×2.5 | 221.5 | 3.00 | 4.27 | Pass |
| 4 | Interior compression diagonals → 30×30×2.5 | **217.4** | **3.00** | **4.29** | **Pass, final** |
| 5 | End diagonals AH, MG → 30×30×2.5 | 215.4 | 1.83 | 4.32 | **Fail:** AH buckles |
| 6 | Top members → 30×30×2.5 | 212.9 | 1.43 | 4.44 | **Fail:** JK buckles |

Each mass is Σ(length × mass per metre). Each pass/fail comes from the Euler check on the most critical member, using the forces above. For example:

```text
Iteration 5:  AH as 30×30×2.5, L = 2.236 m:  P_cr = 13.80 kN,  n = 13.80 / 7.53 = 1.83 < 2 ✗
Iteration 6:  JK as 30×30×2.5, L = 2.000 m:  P_cr = 17.25 kN,  n = 17.25 / 12.07 = 1.43 < 2 ✗
```

Iterations 5 and 6 show that the top members and end diagonals are already at the smallest tube that passes. The final design saves 15.7 kg (7%) compared with using one tube size everywhere.

## Final Design and Recommendations

![Final design showing 40x40x2 top members and end diagonals in red, 30x30x2.5 bottom members and interior diagonals in blue, with member forces in kN]({{ "/assets/images/warren-final.svg" | relative_url }})

**Recommendation:** build two 6-panel Warren trusses, 12 m long and 2.0 m tall, spaced 2.0 m apart. Use 40×40×2 mm SHS for the top members and the end diagonals, and 30×30×2.5 mm SHS for the bottom members and interior diagonals. Both trusses together have a mass of **217.4 kg** (excluding deck, transverse bracing and connection hardware), the minimum factor of safety is **3.00**, and the midspan deflection of the idealized truss is **4.29 mm**. Every design requirement is met, and this is the lightest configuration among those evaluated. It is not proven to be the lightest possible design.

**Limitations and next steps:**
- The Euler buckling checks treat each member as a pinned-pinned column buckling in the plane of the truss. I did not verify sideways (out-of-plane) buckling of the assembled bridge, local buckling of the thin hollow-tube walls, or the strength of the connections. These would need checking before construction.
- The analysis assumes ideal pin joints and loads applied only at the joints. Real welded or bolted joints behave slightly differently.
- Only the full, evenly spread 30 kN load was checked. If people stood on just one half of the bridge, some diagonals would carry different forces, so that case should also be checked.
- The self-weight check includes the truss members only, not the deck itself, which would add load to the bottom joints.
- The tube sizes should be confirmed against a supplier's catalog, and the steel painted or galvanized against rust, since the bridge is outdoors.

## AI Use Disclosure

This project was completed with substantial help from **Claude (Anthropic's AI assistant)**, used through the Claude in Chrome extension. In keeping with the course's AI policy, here is what was used and how.

**Prompts used (in order):**
1. Asked Claude to look at a classmate's published portfolio page as a format example, along with the portfolio submission instructions.
2. "yeah go please": approved Claude setting up the GitHub repository from the course template and turning on GitHub Pages.
3. Asked for a design that is different from the example page and lighter while still working.
4. Asked whether the page fits the prompt and would earn a good grade.
5. Uploaded this assignment's PDF and asked Claude to make sure every requirement and rule is met.
6. Asked which diagrams were needed and asked Claude to draw them.

**What Claude produced:**
- The repository setup and **all** of the page content: the text, every table, and all six diagrams (initial sketches, whole-truss free-body diagram, joint free-body diagrams, dimensioned drawing, final design drawing and cover image).
- A Python computer model of the truss that Claude used behind the scenes to search options and cross-check numbers. This is not a method covered in the course, and the page does not rely on it: every number shown comes from hand methods (method of joints, method of sections, Euler buckling, the unit-load method) and can be reproduced with a calculator.
- The method-of-joints, stress, buckling, mass and unit-load deflection calculations shown above.

**Iteration:**
- Claude's first design used an equilateral Warren truss (h = 1.73 m), because the brief had been taken from the example page.
- After the assignment PDF was provided, that design was found to violate the 2.0–3.0 m height requirement. The truss was redesigned at h = 2.0 m, and the tension and compression diagonals were sized separately.

**Verification:**
- Claude cross-checked the method-of-joints forces and the unit-load deflection against its Python model, and they matched.
- The joint-D equilibrium check closes to zero.
- Total load: the reactions 2 × 8.033 kN equal 15 kN plus the 1.066 kN self-weight.

{% comment %}
ALEXANDER: add your own exact prompts above, plus anything you checked yourself
(for example, "I re-derived joints A, H and B by hand and got the same values").
If the course wants the full conversation, link or attach it too.
{% endcomment %}
