---
layout: project
title: MAE 4272 Wind Turbine Design Report
description: Design process and blade performance assessment 
technologies: [Blade Element Theory, Aerodynamics, Airfoil Selection, Structural Analysis, 3D Printing, Wind Tunnel Testing, LabVIEW]
image: /assets/images/blade_cover.png
---

## Executive Summary

The objective of this project was to design and experimentally evaluate a small-scale wind turbine capable of generating 2 W of mechanical power at a wind velocity of 5 m/s and a constant rotational speed of 1200 rpm. The design was developed under dimensional, structural, and operational constraints while accounting for the expected wind velocity distribution.

The final design consisted of three twisted and tapered SG6043 airfoil blades manufactured from Accura 25. Each blade had a span of 6 in, a linear chord taper from 2 in at the root to 0.5 in at the tip, and a calculated root-to-tip twist of 37.7° to maintain a nominal angle of attack of 5°. Theoretical aerodynamic calculations predicted approximately 2 W of mechanical power at the selected operating conditions.

Experimental testing was conducted in a wind tunnel by varying the applied brake torque and measuring wind velocity, rotational speed, and torque. At the design operating point of 1200 rpm, the turbine generated 1.16 W, achieving 58% of the target power. The maximum measured power was 1.18 W at 1374 rpm, indicating that adjusting the rotational speed alone was insufficient to achieve the design objective. Although the blades satisfied the dimensional requirements and operated without structural failure, the aerodynamic performance fell below theoretical predictions.

The discrepancy was likely attributed to limitations in the available low-Reynolds-number airfoil data, simplified aerodynamic assumptions, and the omission of blade-tip losses. Future design iterations should incorporate airfoil data at more representative Reynolds numbers, refine the aerodynamic model, and optimize the blade geometry to improve power production.

## Context

The extraction of mechanical power from wind depends on the aerodynamic characteristics of the turbine blades and their operating conditions. For small-scale wind turbines, blade geometry and airfoil selection are particularly important due to the aerodynamic losses associated with low-Reynolds-number flow.

The purpose of this project was to design, manufacture, and experimentally evaluate the blades of a small-scale wind turbine operating at a fixed rotational speed. The turbine was intended to operate in an environment where wind velocity follows a Weibull probability distribution with a shape parameter of $k = 5$ and a scale parameter of $c = 5$ m/s.

## Design Objectives

Our primary objective was to generate 2 W of mechanical power at a wind velocity of 5 m/s while maintaining a constant rotational speed of 1200 rpm. The corresponding performance targets were:

- Mechanical power: 2 W
- Total rotor torque: 15.9 N·mm
- Power coefficient: approximately 0.26
- Tip-speed ratio: 4.47

To achieve these objectives, we focused on airfoil selection, blade span, chord distribution, and twist angle to improve aerodynamic performance while maintaining structural integrity.

## Design Constraints

The blade design was subject to the following constraints:

**Table 1. Design Constraints**

| Constraint | Requirement |
|---|---|
| Blade span | ≤ 6 in |
| Hub compatibility | Matches standard hub adapter dimensions |
| Maximum axial distance | < 2 in |
| Fixed operating speed | ≤ 2000 rpm |
| Brake torque | < 0.035 N·m |
| Maximum bending stress | < 55 MPa |

## Design Process and Rationale

### 1. Operating Conditions and Airfoil Selection

We selected our design wind velocity based on the provided Weibull probability distribution. While the most probable wind velocity was approximately 4.8 m/s, the power available in the wind is proportional to the cube of its velocity. Multiplying the probability density by the cube of the wind velocity indicated that the greatest contribution to the available wind energy occurred at approximately 5.35 m/s. We chose a design wind velocity of 5 m/s as a compromise between these two values.

We selected the SG6043 airfoil due to its relatively high lift-to-drag ratio at low Reynolds numbers, and because we found from research that it was a good choice for small wind turbines. We chose a nominal angle of attack of 5° to maintain a high lift-to-drag ratio while allowing for some variation in angle of attack before stall. Our estimated Reynolds number varied from 15,900 to 28,400 along the blade span. Since the lowest Reynolds number with lift/drag data available on Airfoil Tools was 50,000, we used this data to approximate the aerodynamic characteristics of our blades. At a 5° angle of attack, we got a lift coefficient of 0.77 and a lift-to-drag ratio of approximately 13.

Given this lift-to-drag ratio, we selected a rotational speed of 1200 rpm, corresponding to a tip-speed ratio of 4.47 and a predicted power coefficient of approximately 0.27. This was slightly above the power coefficient of 0.26 required to achieve our target power output. Knowing our target power and rotational speed, we calculated the required torque across all three blades:

> ω = 1200 × (2π / 60) = 125.7 rad/s
>
> τ<sub>req</sub> = P / ω = 2 / 125.7 = 15.9 N·mm

### 2. Blade Span and Twist

We opted to use the full 6 in allowable blade span to maximize the swept area of the turbine. Accounting for the 1 in radius of the existing hub, this resulted in a total rotor radius of 7 in. To determine the required blade twist, we first assumed an axial induction factor of 1/3 across the entire blade span, corresponding to the theoretical maximum power extraction for an ideal wind turbine. This resulted in an axial air velocity of 3.33 m/s at the rotor plane:

> V<sub>a</sub> = (1 − a)V<sub>∞</sub> = (1 − 1/3)(5) = 3.33 m/s

We then divided the blade into radial sections and calculated the tangential velocity of the blade at each radius. Knowing both the axial air velocity and tangential blade velocity, we calculated the magnitude and direction of the relative air velocity at each section:

> V<sub>t</sub> = ωr
>
> W = √(V<sub>a</sub>² + V<sub>t</sub>²)
>
> φ = tan⁻¹(V<sub>a</sub> / V<sub>t</sub>)

Since the tangential velocity of the blade increases with radius while the assumed axial air velocity remains constant, the relative flow angle decreases from root to tip. To maintain a constant angle of attack of 5° along the blade span, we calculated the required pitch angle at each section by subtracting the desired angle of attack from the local relative flow angle:

> β(r) = φ(r) − α

The relative flow angle decreased from 46.2° at the root to 8.5° at the tip, resulting in a total blade twist of 37.7°.

### 3. Blade Taper

With the blade span and twist determined, we iterated on the chord distribution until our predicted shaft power reached 2 W. For each iteration, we calculated the chord length at each radial section. Using the local chord length, relative air velocity, and lift and drag coefficients, we calculated the aerodynamic forces acting on each section of the blade:

> dL = ½ ρ W² c C<sub>L</sub> dr
>
> dD = ½ ρ W² c C<sub>D</sub> dr

Since only the tangential component of the aerodynamic force contributes to torque about the rotor axis, we resolved the lift and drag forces in the tangential direction:

> dF<sub>t</sub> = dL sin φ − dD cos φ

We then multiplied the tangential force acting on each section by its respective radius and summed the torque contributions across all three blades:

> τ<sub>total</sub> = 3 Σ<sub>i=1</sub><sup>n</sup> F<sub>t,i</sub> r<sub>i</sub>

To account for additional aerodynamic and frictional losses, we assumed an overall efficiency of 85% when calculating the predicted shaft power:

> P<sub>shaft</sub> = η τ<sub>total</sub> ω

Our final design consisted of a linear taper from a 2 in chord at the root to a 0.5 in chord at the tip. We chose a linear taper to keep the geometry simple while providing a larger cross-section near the root, where the bending moment was greatest. This geometry resulted in a predicted aerodynamic torque of 18.73 N·mm and a shaft power of approximately 2 W after accounting for the assumed efficiency.

### 4. Structural Analysis

To determine whether our final blade geometry satisfied the bending stress constraint, we modeled each blade as a cantilever beam subjected to a uniformly distributed aerodynamic load. To simplify the analysis, we approximated the airfoil as a rectangular cross-section with a width equal to the local chord length and a height equal to the maximum airfoil thickness, approximately 10% of the chord length.

Since the cross-sectional geometry varied along the blade span, we calculated the area moment of inertia, bending moment, and maximum bending stress at each radial section:

> I = bh³ / 12
>
> M(r) = (w / 2)(R − r)²
>
> σ(r) = M(r)h / (2I)

Where w is the distributed aerodynamic load, R is the rotor radius, and r is the radial position of the section being evaluated. We then compared the maximum calculated bending stress of approximately 5.2 MPa to the flexural strength of Accura 25 to determine the minimum factor of safety of the blade:

> FOS = 55 MPa / σ<sub>max</sub> = 10.5

Although approximating the airfoil as a rectangular cross-section overestimates its area moment of inertia and consequently underestimates the bending stress, the large calculated factor of safety gave us confidence that the blades would withstand the expected aerodynamic loads. The final blade (Figure 1) meets the 6 in span and 2 in axial-depth limits.

![Final Blade Design]({{ "/assets/images/wind_turbine_blade.png" | relative_url }}){:width="600px"}
*Figure 1. Final Blade Design*

![Final Blade Design]({{ "/assets/images/blade_geometry.png" | relative_url }}){:width="600px"}
*Figure 1. Final Blade Design*

## Performance Assessment and Approach

### 1. Metrics

We judged the design on three metrics at the design condition (5 m/s and 1,200 rpm): shaft power, shaft torque, and power coefficient (Table 2). A full power curve from zero load to stall showed whether any shortfall came from the operating point or from the blade itself, and the blades were also checked for structural damage after testing.

**Table 2. Turbine Assessment Metrics**

| Metric | Definition | Pass criterion |
|---|---|---|
| Shaft power at 1,200 rpm | $P = Q\omega$ | ≥ 2.0 W |
| Shaft torque at 1,200 rpm | Brake torque $Q$ from the calibrated brake current | ≥ 15.9 N·mm |
| Power coefficient | $C_P = P / (\frac{1}{2}\rho A U^3)$ | ≥ 0.26 at λ ≈ 4.5 |

### 2. Test Setup and Protocol

The three printed blades were mounted on the standard hub in the Big Blue wind tunnel. A Placid B5Z magnetic particle brake applied the shaft torque, and LabVIEW recorded rotor speed, brake torque and the wind speed from the pitot-static tube. The test protocol was:

a. Set the tunnel to 5 m/s and let the rotor reach its free-running speed with the brake off.
b. Increase the brake current from zero toward stall in small steps, taking three LabVIEW readings at each step once the rpm settles.
c. Stop at stall, never exceeding the 35 N·mm brake rating.
d. Average the readings and compute power, $C_P$ and TSR to build the power curve.

## Results and Discussion

The rotor reached 56–59% of each performance target, and changing the operating speed recovered almost none of the gap (Table 3).

**Table 3. Measured performance at U ≈ 5 m/s and 1,200 rpm compared with design targets.**

| Metric | Target | Measured | Achieved |
|---|---|---|---|
| Shaft power at 1,200 rpm | 2.0 W | 1.16 W | 58% |
| Shaft torque at 1,200 rpm | 15.9 N·mm | 9.0 N·mm | 57% |
| Power coefficient $C_P$ at λ ≈ 4.5 | 0.26 | 0.146 | 56% |
| Peak power | 2.0 W at 1,200 rpm | 1.18 W at 1,374 rpm | 59% |
| Maximum torque (at stall) | < 35 N·mm brake limit | 9.9 N·mm | Within limit |

### 1. Power and Operating Point

Power rose only slightly from 1.16 W at 1,200 rpm to a peak of 1.18 W at 1,374 rpm, then fell almost linearly to zero near 2,600 rpm (Figure 2). The optimum speed is 14% above the design speed but gives only 2% more power, so the gap is not an operating-point problem.

![Power vs RPM]({{ "/assets/images/blade_power.png" | relative_url }}){:width="600px"}
*Figure 2. Shaft power versus rotor speed at U ≈ 5 m/s.*

### 2. Torque

Torque was 9.0 N·mm at 1,200 rpm and peaked at 9.9 N·mm just before stall (Figure 3). No brake setting could reach the 15.9 N·mm needed for 2 W, since the highest torque measured was 62% of the requirement.

![Torque vs RPM]({{ "/assets/images/blade_torque.png" | relative_url }}){:width="600px"}
*Figure 3. Shaft torque versus rotor speed at U ≈ 5 m/s.*

### 3. Power Coefficient

$C_P$ was 0.146 at the design tip-speed ratio and peaked at 0.151 at λ ≈ 5.1 (Figure 4), or 24.6% of the Betz limit against the 44% needed for 2 W. The curve has the expected shape, with a broad maximum near the design λ and a near-linear decline to zero at λ ≈ 9.7, so the model predicted the trend correctly even though it over-predicted the size.

![Cp vs TSR]({{ "/assets/images/blade_CP.png" | relative_url }}){:width="600px"}
*Figure 4. Power coefficient versus TSR. The red line marks the $C_P$ = 0.26 needed for 2 W.*

### 4. Data Quality

Repeated readings agreed within 1% at most brake settings and within 2.3% near stall. One outlier at about 2,985 rpm was excluded as an rpm measurement error. These uncertainties are far smaller than the 42% power gap, so they do not change the conclusions.

### 5. What Worked Well

Several parts of the design performed as intended. The blades survived all testing without damage, consistent with the predicted factor of safety of 10.5. The operating point was also well chosen. Power at 1,200 rpm was within 2% of the measured maximum at 1,374 rpm. Finally, the torque, power and $C_P$ curves followed the expected trends, so the underlying model captured the rotor's behavior correctly even though it over-predicted the size of the output.

### 6. What Fell Short

Power was about half the model's raw prediction (without losses) of 2.35 W ($C_P$ ≈ 0.31). The main likely cause is low-Reynolds-number losses. The blade runs at Re ≈ 16,000–28,000, but the design used a polar at Re = 50,000, where laminar separation bubbles are less severe, so the true L/D was probably well below 13. The design also had almost no margin, since the ideal $C_P$ for L/D = 13 is 0.27 against the 0.26 needed. The model was over-optimistic as well. It assumed a = 1/3 everywhere, ignored tip and hub losses, relied on an assumed 85% efficiency factor, and its 0.31 prediction exceeded the ideal ceiling. A slight tip-speed-ratio mismatch cost at most 2% more.

### 7. Improvement and Next Iteration

- **Redesign and remodel:** Size the blade from polars at Re = 20,000–30,000 and tune the twist for λ ≈ 5.1. Use full blade element momentum theory with the induction factors $a$ and $a'$ iterated at each station, and apply Prandtl tip and hub loss factors. With a factor of safety above 10, the new design can trade some structural margin for better aerodynamics, and it should aim for a power target with built-in margin to absorb modeling errors of this size.
- **Retest:** Test at several wind speeds, use finer brake steps between 1,200 and 1,400 rpm, and add a downstream pitot-static tube to measure the true induction factor.

## Conclusion

Our blades met every dimensional and structural requirement and ran within 2% of their peak power at the 1,200 rpm design speed, but they produced only 1.16 W, 58% of our 2 W target. The shortfall came from the blades' aerodynamic performance, not the operating point. Our group worked well together, dividing up responsibilities while making the larger design decisions as a group. Looking back, we should have spent more time checking each other's calculations and questioning early assumptions. The next step is to redesign the blades using low-Reynolds airfoil data and a model with tip losses.


