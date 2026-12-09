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

**Design objectives.** The goal was a truss for a 12 m span, 2.0–3.0 m tall and 2.0 m wide, carrying a 30 kN uniformly distributed pedestrian load with a factor of safety of at least 2.0 and a vertical deflection under 25 mm, while using as little material as possible. That meant choosing a suitable truss layout, selecting a material and cross-section for each member, and checking the final design with the members' self-weight included.

| Result | Value | Requirement |
|---|---|---|
| Total mass of both longitudinal trusses (excluding deck, transverse bracing and connection hardware) | **217.4 kg** | Minimize |
| Minimum factor of safety (buckling, top member JK) | **3.00** | ≥ 2.0 ✓ |
| Minimum factor of safety (yield, bottom member CD) | **8.31** | ≥ 2.0 ✓ |
| Maximum vertical deflection (joint D, idealized truss) | **4.29 mm** | ≤ 25 mm ✓ |

This is the lightest configuration among those evaluated. Most of the weight saving comes from sizing each member for the way it can actually fail. Members in tension only need enough area to avoid yielding, so they use the smaller tube. The larger tube is used only for the members carrying the most compression, where buckling governs.

## Initial Sketches and Proposed Geometry

![Hand sketches of the Pratt, Howe and Warren designs, each with six 2 m panels and h = 2 m, with the Warren marked as the chosen design]({{ "/assets/images/hw-sketches.png" | relative_url }})

I considered three common truss layouts for the bridge: Pratt, Howe and Warren, each with six 2 m panels. I set the truss height to 2.0 m, the minimum allowed. A taller truss lowers the force in the top and bottom members, but it also makes the diagonals longer, which adds material (see the height study further down).

**Top and bottom member forces.** The top members are in compression and the bottom members in tension, and both carry their largest force at midspan. To estimate it, I used the method of sections: cut the truss through the middle panel and take moments about the joint at the cut. The moment there is the same as for a simply supported beam under a uniform load, and dividing it by the height gives the member force:

This matches the force in JK from the method of joints below. At the same height, it is the same for all three layouts, so the top and bottom members did not decide the choice.

**Diagonals and verticals.** The real difference between the layouts is in the members connecting the top and bottom: the diagonals, plus the verticals in the Pratt and Howe. A diagonal's force is roughly the shear divided by sin θ, and the shear is largest next to the supports, where V = 7.50 − 1.25 = 6.25 kN:

**Buckling.** Buckling is the limiting check for this bridge, and the Euler load drops with 1/L². Comparing the worst compression diagonal in each layout, using the same 40×40×2 mm tube (I = 73,365 mm⁴):

![Hand calculations: midspan moment 22.5 kN·m and top/bottom force 11.25 kN, a table of the longest compression diagonal in each layout, and the Euler buckling comparison giving n = 2.05 for Pratt/Howe and 4.15 for Warren]({{ "/assets/images/hw-layout-comparison.png" | relative_url }})

I selected the **Warren truss** because its worst compression diagonal is both shorter and less heavily loaded, which gives about twice the buckling margin with the same tube. Every diagonal is also the same length (2.236 m), which keeps fabrication simple.

**Weight.** Mass is total member length × mass per metre, so I also compared the total member length of one truss:

![Hand calculation of total member length: 46.97 m for Pratt/Howe and 48.83 m for Warren]({{ "/assets/images/hw-length-comparison.png" | relative_url }})

The Warren truss uses only about 4% more length. Because its compression members are shorter and carry less force, they can use smaller tubes than the 2.83 m Pratt or Howe members would need for the same safety factor. That more than offsets the extra length.

## Dimensioned Engineering Drawing

![Hand-drawn dimensioned elevation of the Warren truss with 2 m panels, h = 2 m, 2.236 m diagonals at 63.4 degrees, and an end view showing the two trusses 2 m apart]({{ "/assets/images/hw-dimensioned-drawing.png" | relative_url }})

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

![Hand-drawn free-body diagram of one side truss with 1.25 kN at A and G, 2.5 kN at B to F, reactions A_x, A_y and G_y, and the equilibrium equations giving A_y = G_y = 7.50 kN]({{ "/assets/images/hw-fbd-global.png" | relative_url }})

## Member-Force Analysis (Method of Joints)

Every member is first assumed to be in tension, so a negative result means compression. Because the truss and loading are symmetric about the vertical line through D, only the left half needs to be solved.

![Hand-written free-body diagram and equations for joint A, giving F_AH = -6.988 kN (C) and F_AB = 3.125 kN (T)]({{ "/assets/images/hw-joint-a.png" | relative_url }})

![Hand-written free-body diagrams and equations for joints H, B, I, C and J]({{ "/assets/images/hw-joints-hbicj.png" | relative_url }})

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

![Hand calculation of area, second moment of area and mass per metre for the 40x40x2 and 30x30x2.5 mm tubes]({{ "/assets/images/hw-cross-sections.png" | relative_url }})

| Member group | Governing check | Section |
|---|---|---|
| Top members HI–LM (C) | Buckling, highest compression | 40×40×2 |
| End diagonals AH, MG (C) | Buckling, largest diagonal force | 40×40×2 |
| Bottom members AB–FG (T) | Yield | 30×30×2.5 |
| Interior diagonals (T and C) | Yield / buckling | 30×30×2.5 |

## Total Truss Mass

This mass covers the members of the two longitudinal trusses only. It excludes the deck, the transverse bracing between the trusses, and connection hardware (gusset plates, welds and bolts).

![Hand calculation of total truss mass: 108.71 kg per truss and 217.42 kg for both trusses]({{ "/assets/images/hw-mass.png" | relative_url }})

The weight of one truss is W_truss = 108.71 × 9.81 = 1066 N = **1.066 kN**.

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

![Hand calculation of Euler buckling loads: 36.2 kN, 28.96 kN and 13.80 kN]({{ "/assets/images/hw-buckling.png" | relative_url }})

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

where F_i are the real member forces (with self-weight) from the table above.

**Virtual forces f_i.** With only the 1 kN load at D, the reactions are A_y = G_y = 0.5 kN. The joint free-body diagrams are the same as in the member-force analysis, with only the loads changed:

![Hand-written unit-load setup: free-body diagram with the 1 kN virtual load at D and 0.5 kN reactions, and the method-of-joints results for every virtual member force f_i]({{ "/assets/images/hw-unit-load.png" | relative_url }})

**Check at joint D:** 2 × 0.559 × 0.8944 − 1 = 0 ✓

**Summing F f L by tube size.** Because the truss uses two tubes, I added up F f L separately for each tube, then divided each total by that tube's EA:

| 30×30×2.5 members (EA = 55,000 kN) | F f L, both members (kN·m) |
|---|---|
| AB, FG | 3.368 |
| BC, EF | 26.208 |
| CD, DE | 57.100 |
| HB, FM | 18.623 |
| BI, LF | 11.385 |
| IC, EL | 11.120 |
| CJ, KE | 3.883 |
| JD, DK | 3.620 |
| **Sum** | **135.306** |

| 40×40×2 members (EA = 60,800 kN) | F f L (kN·m) |
|---|---|
| HI, LM | 13.398 |
| IJ, KL | 42.900 |
| JK (one member) | 36.201 |
| AH, MG | 18.828 |
| **Sum** | **111.327** |

```text
δ_D = 135.306 / 55,000 + 111.327 / 60,800
    = 0.002460 + 0.001831
    = 0.004291 m = 4.29 mm
```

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

![Hand-drawn final design: Warren truss with top members and end diagonals in 40x40x2 mm SHS and all other members in 30x30x2.5 mm SHS, 2 m panels and h = 2 m]({{ "/assets/images/hw-final-design.png" | relative_url }})

**Requirements check:**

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
7. Asked what hand work to write for the unit-load deflection, then uploaded my handwritten pages and asked Claude to crop them into the matching sections.

**What Claude produced:**
- The repository setup, the page text, and every typed table (member forces, self-weight, yield, buckling, deflection sums, height study and iterations).
- The cover image. Claude also drew computer versions of the other diagrams, which have since been replaced by my handwritten work.
- Cropping my handwritten pages and placing them in the matching sections.
- A Python computer model of the truss that Claude used behind the scenes to search options and cross-check numbers. This is not a method covered in the course, and the page does not rely on it: every number shown comes from hand methods (method of joints, method of sections, Euler buckling, the unit-load method) and can be reproduced with a calculator.
- The original calculations for the design. I then wrote out the following by hand myself, and they appear as images on this page: the initial sketches and layout comparison, the dimensioned drawing, the whole-truss and joint free-body diagrams, the method of joints, the tube properties, the mass, the buckling loads, the unit-load virtual forces and the final design drawing.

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
