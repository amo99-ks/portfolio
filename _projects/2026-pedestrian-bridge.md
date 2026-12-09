---
layout: project
title: "Design and Optimization of a Lightweight Pedestrian Bridge"
description: "ENGRD 2020 Structural Engineering Design Project"
technologies:
  - Structural Mechanics
  - Truss Analysis
  - Materials Selection
  - Engineering Optimization
featured: true
image: /assets/images/IMG_0354.jpg
imagealt: Dimensioned engineering drawing of a pedestrian truss bridge
---

## Executive Summary

This project investigated the design and optimization of a lightweight pedestrian truss bridge spanning a 12 m gorge in Ithaca, New York. The primary objective was to minimize structural mass while supporting a uniformly distributed pedestrian load of 30 kN, maintaining a minimum factor of safety of 2.0, and limiting vertical deflection to 25 mm.

A four-panel Pratt truss constructed from 6061-T6 aluminum was selected based on its structural efficiency, material properties, and practical panel spacing. The design was evaluated using the method of joints, axial stress calculations, self-weight analysis, and the unit-load method for vertical deflection.

The initial strength-based design exceeded the allowable deflection, demonstrating the importance of considering both strength and stiffness. Subsequent design iterations varied member dimensions to reduce material usage while satisfying the structural constraints.

The final design achieved a combined longitudinal truss mass of approximately 17.14 kg, a minimum factor of safety of 2.46, and a maximum vertical deflection of approximately 24.15 mm. Compared with the feasible uniform-diameter configuration, the optimized design reduced structural mass by approximately 24%.

## Design Objectives and Constraints
The objective of this project is to develop a lightweight pedestrian truss bridge spanning a 12m gorge in Ithaca, New York. The bridge must support a uniformly distributed pedestrian load of 30kN while maintaining a minimum factor of safety of 2.0 and a maximum vertical deflection of 25mm. The primary design objective is to minimize structural mass while satisfying these strength, stiffness, and geometric constraints.
## Initial Design Concepts
Both Warren and Pratt truss configurations were considered. Although reducing the number of members can decrease structural mass, excessively long deck panels may introduce practical construction challenges. A four-panel Pratt truss was selected as the initial design because its symmetrical geometry, triangulated structure, and a 3m panel spaving provides a reasonable balance between strutural efficiency and practicality. Subsequent design iterations will investigate the effects of truss height, materials selection, and individual member cross-sectional areas on overall structural performance and mass.
![Concept Designs]({{ '/assets/images/IMG_0334.jpg' | relative_url }})
## Truss Geometry

### Initial Configuration
The initial design consists of two identical four-panel Pratt trusses separated by a distance of 2m. Each. truss has a total span of 12m and an initial height of 3m. The span is divided into four equally spaced panels, each measuring 3m in length.
![Initial Design]({{ '/assets/images/IMG_0333.jpg' | relative_url }})

### Member Dimensions
![Member Dimensions]({{ '/assets/images/IMG_0338.jpg' | relative_url }})

### Equivalent Nodal Loading
To maintain the two-force member assumption, the distributed load was converted into concentrated nodal forces using the tributary length method.
![Tributary Length Method]({{ '/assets/images/IMG_0339.jpg' | relative_url }})

## Free-Body Diagrams and Support Calculations
![Fbd and support calculations]({{ '/assets/images/IMG_0340.jpg' | relative_url }})
The pin support at joint A provides horizontal and vertical reaction components, while the roller support at joint E provides a vertical reaction.

## Member-Force Analysis
The internal axial forces were determined using the method of joints. All unknown memeber forces were initially assumed to act in tension, with positive calculated values indicating tension and negative values indicating compression.

Due to the symmetrical geometry and loading, only one side of the truss required independent analysis.

![Method of Joints]({{ '/assets/images/IMG_0341.jpg' | relative_url }})

![Internal Member-Force Diagram]({{ '/assets/images/IMG_0342.jpg' | relative_url }})

The preliminary analysis identified eight tension mebers, four compression members, and one zero-force member. The maximum tensile force was 5.625 kN, while the maximum compressive force was 7.955 kN.

Member CG was identified as a zero-force member under pedestrian loading alone. However, it was retained to maintain geometric stability and accommodate additional loading, including member self-weight.

## Material and Cross-Section Selection
Three candidate materials were evaluated: A36 structural steel, 6061-T6 aluminum, and 7075-T6 aluminum. Material selection was based on density, yield strength, Young's modulus, specific strength, and specific stiffness.

6061-T6 aluminum was selected for the preliminary design due to its favorable strength-to-weight ratio, corrosion resistance, and fabrication characteristics. Although 7075-T6 aluminum offers greater yield strength, its specific stiffness is nearly identical to that of 6061-T6 aluminum. Therefore, its additional strength may provide limited weight savings if deflection governs the design.

A conservative assumed yield strength of 240 MPa was used for the preliminary 6061-T6 aluminum analysis.

Solid circular cross sections were selected to simplify member sizing. Since buckling is excluded from the analysis, axial strength and stiffness depend on cross-sectional area rather than cross-sectional shape.

## Stress Analysis

The preliminary cross-sectional dimensions were determined using the axial member forces and the required minimum factor of safety of 2.0. Based on the assumed yield strength of 6061-T6 aluminum, the maximum allowable axial stress was calculated to be 120 MPa.

Individual member diameters were selected to reduce unnecessary material usage while satisfying the strength requirement. Symmetrical members were assigned identical cross-sectional dimensions.

![Cross section and stress calculations]({{ '/assets/images/IMG_0343.jpg' | relative_url }})
![Preliminary design diameters]({{ '/assets/images/IMG_0344.jpg' | relative_url }})

The preliminary design achieved a minimum factor of safety of 2.04, occurring in members FG and GH. All members satisfied the initial yielding requirement.

These dimensions represent an initial strength-based design rather than the final optimized configuration. Member self-weight and vertical deflection will be evaluated to determine whether additional material is required.

## Self-Weight Analysis

Following preliminary cross-sectional sizing, the mass and weight of each member were calculated using the material density, cross-sectional area, and member length.

The preliminary mass of one longitudinal truss was calculated to be 5.959 kg, resulting in a combined structural mass of 11.918 kg and a total self-weight of 116.912 N.

![Memeber mass and weight]({{ '/assets/images/IMG_0345.jpg' | relative_url }})

To maintain the idealized two-force member assumption, half of each member's weight was assigned to each of its connecting joints. These additional nodal forces were combined with the original pedestrian loads to account for structural self-weight.


![Joint loading]({{ '/assets/images/IMG_0346.jpg' | relative_url }})
![FBD]({{ '/assets/images/IMG_0347.jpg' | relative_url }})

The updated vertical support reactions were both calculated to be 7.529 kN. The method of joints was repeated to determine the internal axial forces under the combined pedestrian loading and structural self-weight.

![member force]({{ '/assets/images/IMG_0348.jpg' | relative_url }})

Unlike the preliminary analysis, member CG experienced a small compressive force due to the self-weight applied at joint G.

### Updated Strength Verification

| Parameter | Result |
|---|---:|
| Total longitudinal truss mass | 11.918 kg |
| Total structural self-weight | 116.912 N |
| Maximum tensile force | 5.648 kN |
| Maximum compressive force | 7.987 kN |
| Maximum absolute axial stress | 118.365 MPa |
| Minimum factor of safety | 2.028 |
| Required factor of safety | 2.000 |

![stress and FOS calculations]({{ '/assets/images/IMG_0349.jpg' | relative_url }})

All members satisfied the required minimum factor of safety after incorporating structural self-weight. However, the preliminary cross-sectional dimensions must also satisfy the maximum allowable vertical deflection of 25 mm before the design can be considered feasible.


## Vertical Deflection Analysis

The vertical deflection of the truss was evaluated using the unit-load method, also known as the virtual work method. Actual member forces obtained from the combined pedestrian loading and self-weight analysis were used alongside virtual member forces generated by applying a unit vertical load at the joint of interest.

A downward unit load was applied at joint C to calculate the vertical displacement at the midpoint of the bridge. Virtual support reactions and internal member forces were determined using static equilibrium and the method of joints.

![Midpoint force fbd and calculations]({{ '/assets/images/IMG_0350.jpg' | relative_url }})

The displacement was calculated by summing the virtual work contributions of all 13 members.


![deflection calculations]({{ '/assets/images/IMG_0351.jpg' | relative_url }})

The calculated midpoint deflection was 37.093 mm, exceeding the maximum allowable deflection of 25 mm.


Additional unit-load analyses were performed to determine the vertical displacement of the remaining unsupported joints.


![virtual load 2]({{ '/assets/images/IMG_0352.jpg' | relative_url }})

| Joint | Downward Deflection (mm) |
|---|---:|
| A | 0.000 |
| B | 28.003 |
| C | 37.093 |
| D | 28.003 |
| E | 0.000 |
| F | 23.760 |
| G | 37.102 |
| H | 23.760 |

Although the preliminary design satisfied the minimum factor of safety requirement, its maximum vertical deflection exceeded the allowable limit. Therefore, the initial strength-based member dimensions were insufficient to satisfy the stiffness requirement.

The virtual work analysis revealed that the top chord, bottom chord, and diagonal members contributed most significantly to midpoint deflection. These results guided subsequent cross-sectional optimization to improve structural stiffness while minimizing additional material usage.
go

## Design Iterations and Optimization

The preliminary strength-based design satisfied the minimum factor of safety requirement but exceeded the maximum allowable vertical deflection. Therefore, additional design iterations were performed to minimize structural mass while satisfying both strength and stiffness constraints.

Three truss heights were investigated to evaluate the relationship between geometry and structural efficiency. The 3 m truss height provided the lowest calculated structural mass among the tested heights. Although increasing the truss height increased the length of certain members, it reduced chord forces and improved structural stiffness.

The material comparison indicated that 6061-T6 and 7075-T6 aluminum provided similar optimized masses because the design was primarily limited by stiffness rather than material strength. Consequently, 6061-T6 aluminum was retained due to its favorable fabrication characteristics and corrosion resistance.

Six design iterations were investigated by varying individual member diameters. Member self-weight, internal forces, axial stresses, factors of safety, and vertical deflections were recalculated for each iteration.

| Iteration | Mass (kg) | Minimum FOS | Maximum Deflection (mm) | Status |
|---|---:|---:|---:|---|
| 1 | 11.918 | 2.028 | 37.102 | Fail |
| 2 | 18.649 | 2.354 | 26.461 | Fail |
| 3 | 22.565 | 2.844 | 21.901 | Pass |
| 4 | 16.531 | 2.458 | 25.113 | Fail |
| 5 | 16.633 | 2.458 | 24.752 | Pass |
| 6 | 17.143 | 2.458 | 24.151 | Pass |


Iteration 6 was selected as the final design because it provided a favorable balance between structural mass, stiffness, and fabrication simplicity. Although Iteration 5 achieved a slightly lower mass, Iteration 6 allowed identical bottom chord dimensions and provided additional margin below the allowable deflection.

Compared with the feasible uniform-diameter design, the selected configuration reduced structural mass by 24.03%. Additionally, the maximum vertical deflection was reduced by 34.91% relative to the initial strength-based design.


## Final Design

Following the evaluation of several design iterations, a four-panel Pratt truss constructed from 6061-T6 aluminum was selected. The final configuration maintains a span of 12 m, a height of 3 m, and a bridge width of 2 m.

Individual solid circular member diameters were optimized to reduce structural mass while satisfying the required strength and stiffness constraints.


![final dimensioned drawing]({{ '/assets/images/IMG_0354.jpg' | relative_url }})

### Final Member Specifications

| Members | Diameter (mm) | Length (m) |
|---|---:|---:|
| AB, BC, CD, DE | 10 | 3.000 |
| FG, GH | 11 | 3.000 |
| BF, DH | 7 | 3.000 |
| CG | 6 | 3.000 |
| AF, HE | 11 | 4.243 |
| FC, CH | 9 | 4.243 |

### Final Structural Verification

The optimized member dimensions were used to recalculate structural self-weight, nodal loads, support reactions, internal member forces, axial stresses, and vertical deflections.

![Loading conditions drawing]({{ '/assets/images/IMG_0355.jpg' | relative_url }})
![internal member forces]({{ '/assets/images/IMG_0356.jpg' | relative_url }})

The maximum absolute axial stress was calculated to be 97.644 MPa, occurring in members BF and DH. This resulted in a minimum factor of safety of 2.458, exceeding the required value of 2.0.

The maximum vertical displacement was calculated to be 24.151 mm at joint G, satisfying the maximum allowable deflection of 25 mm. The maximum deck displacement occurred at joint C and was calculated to be 24.138 mm.

### Final Design Performance

| Parameter | Requirement | Final Result | Status |
|---|---|---|---|
| Bridge span | 12 m | 12 m | Pass |
| Truss height | 2.0–3.0 m | 3.0 m | Pass |
| Bridge width | 2.0 m | 2.0 m | Pass |
| Pedestrian load | 30 kN | 30 kN | Pass |
| Minimum factor of safety | 2.0 | 2.458 | Pass |
| Maximum vertical deflection | 25 mm | 24.151 mm | Pass |
| Self-weight | Included | 168.171 N | Pass |
| Support conditions | Pin and roller | Pin and roller | Pass |
| Structural symmetry | Required | Symmetrical | Pass |
| In-plane rigidity | Required | Verified | Pass |

The final combined mass of both longitudinal trusses was calculated to be 17.143 kg. This represents a 24.03% reduction in structural mass compared with the feasible uniform-diameter design. Additionally, the maximum vertical deflection was reduced by 34.91% relative to the initial strength-based configuration.

The selected design satisfies all modeled mandatory project requirements while balancing structural efficiency, stiffness, and fabrication simplicity.

The analysis excludes buckling in accordance with instructor guidance. Connection design, deck strength, transverse bracing, and out-of-plane stability would require further investigation before physical construction.

## Engineering Recommendations and Reflection

This project demonstrated that an efficient structural design must balance several competing engineering requirements rather than simply minimize material usage. Although the initial strength-based design satisfied the required factor of safety, it exceeded the maximum allowable vertical deflection. This revealed that stiffness, rather than material yielding, was the governing design constraint.

The material comparison also demonstrated the importance of distinguishing specific strength from specific stiffness. Although 7075-T6 aluminum offers greater yield strength than 6061-T6 aluminum, their similar specific stiffness values limit the potential mass savings in a deflection-controlled structure.

Optimizing individual member diameters proved more efficient than uniformly increasing the cross-sectional dimensions of the entire structure. By identifying the members that contributed most significantly to vertical deflection, additional material could be strategically distributed where it provided the greatest structural benefit.

The final design was selected to balance structural mass, stiffness, and fabrication simplicity. Assigning identical dimensions to several member groups reduced the number of distinct cross-sectional sizes while maintaining additional margin below the allowable deflection.

Before physical implementation, further analysis would be necessary to evaluate member buckling, connection strength, deck loading, transverse bracing, fatigue, and out-of-plane stability. Although these considerations were outside the scope of the current analysis, they would be essential to the development of a construction-ready pedestrian bridge.

Overall, this project strengthened my understanding of how structural mechanics, materials selection, and iterative design can be integrated to develop an efficient engineering solution.

## References

- Cornell University, ENGRD 2020: Mechanics of Solids. Fall 2026 Portfolio Project — Pedestrian Truss Bridge Design.

- MatWeb. Aluminum 6061-T6 Material Properties.

- MatWeb. Aluminum 7075-T6 Material Properties.

- MatWeb. ASTM A36 Structural Steel Material Properties.

- Cornell University. ENGRD 2020 Course Lecture Notes — Trusses, Static Equilibrium, Axial Stress, and Axial Deformation.
