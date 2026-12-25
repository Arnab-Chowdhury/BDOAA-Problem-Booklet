# Chapter 5 — Celestial Mechanics: Response to Scientific Audit and Revision Summary

**BDOAA Problem Booklet 2018–2026**  
**Chapter editor:** Arnab Chowdhury  
**Date:** 26 December 2026  
**Status:** Revised chapter source complete; final scientific review and PDF compilation pending.

## 1. Scope

This document records the scientific, editorial and pedagogical revisions to Chapter 5 of the BDOAA Problem Booklet, compares the revised problems with the official booklet, explains the removal of selected problems, and identifies outstanding scientific and typesetting checks. The scientific audit is used as a cross-check; its proposed wording and mark allocations are considered individually.

References:

- [Official booklet before revision](https://github.com/Astronomy-Olympiad-BDOAA/BDOAA-Problem-Booklet/blob/main/BDOAA_Booklet.tex) — source blob `2434869388a1031c659324768f64d7eab2de1996`.
- [Editor's earlier working booklet](https://github.com/Arnab-Chowdhury/BDOAA-Problem-Booklet/blob/main/BDOAA_Booklet.tex) — source blob `3f57c4b124191c39522d17ed01b43fe0d6b3224b`.
- [Scientific and language audit, Revision 2](https://github.com/Astronomy-Olympiad-BDOAA/BDOAA-Problem-Booklet/blob/0145da6d7a14f0b6f1dcee8b859b39ba3fce6988/audits/BDOAA-Chapter-5-Scientific-Audit.md).

The source comparison is based on the GitHub versions retrieved on 26 December 2026. The source blob identifiers identify the exact versions compared. The revised booklet source is identified by blob `597bd721fb18c1a7eb8aa6374397a700f0909116`. Problem titles are used for stable identification; the implemented chapter order is documented in Section 6.

## 2. Editorial principles

- Preserve the original problem's intention unless the original is scientifically inconsistent, ambiguous, or excessively difficult for its intended audience.
- Use concise, bilingual English and Bengali questions with matching numerical data, assumptions, and instructions.
- Provide the assumptions necessary to produce a unique answer, without giving away the solution.
- Use consistent astronomical notation, SI units, and standard terminology.
- Assign marks in proportion to the work required, using square brackets in the working chapter.
- Keep source paragraphs and item text on continuous lines; use intentional line breaks for language transitions, paragraphs, and mathematical environments.
- Prefer editable figures, and avoid needless expansion of problem statements.

The corrected integrated Chapter 5 contains **22 active problems and 185 marks**: 19 revised Regional problems (140 marks) and three retained National problems (45 marks). Four Regional problems are deliberately removed: Apparent Weight in a Rocket, Driving the Space Car, Escape!!, and Shrinking Space. Missing Mass remains withheld. The audit's proposed 196-mark total is not applicable to this corrected collection.

## 3. Problem-by-problem response

| Problem | Issues identified and revisions already made | Working marks |
|---|---|---:|
| **Elliptical Orbits** (2024) | Corrected Earth's semimajor axis from 1.015 AU to 1 AU; retained eccentricity 0.01671 and the ellipse relation. Removed redundant phrasing. The revised semiminor axis is approximately 0.999860 AU. | 2 |
| **Earth's Mass Loss** (2024) | Explicitly specified that the satellite's orbit **after** the mass loss is circular. Kept altitude 12,000 km and period 24 h; shortened the narrative and removed the unnecessarily supplied Kepler relation. This avoids treating an arbitrary instantaneous distance as the semimajor axis. The problem does not require the satellite to remain in orbit through an instantaneous mass-loss event without a manoeuvre. | 3 |
| **Geological Black Hole** (2025) | Specified the Sun and the 3-solar-mass black hole orbit their common barycentre in circular orbits with a centre-to-centre separation of 1 AU. This fixes the ambiguity concerning the relative semimajor axis and the velocity immediately after replacement. Revised period: approximately 0.50 yr. | 3 |
| **Great Opposition** (2018) | Explicitly specified circular, counterclockwise orbits and the angular-position convention (0°–360° measured counterclockwise from the initial position). Retained the 1:5 orbital-radius ratio, seven-year interval, and Kepler's third-law relation. Redrew the two-panel TikZ figure and labelled it not to scale. The result is approximately 286.2°. | 5 |
| **Kepler's Second Law** (2025) | Specified that the three dividing lines originate at the Sun, ensuring the regions represent areas swept from the occupied focus. Reduced marks to reflect the short proportionality calculation. The answer is 20 days. | 2 |
| **Orbital Resonance** (2023) | Specified Io, Europa, and Ganymede in increasing orbital-period order, in coplanar circular prograde orbits. Defined the synodic period as successive same-side alignments, and stated the particular resonance rule for neighbouring pairs rather than presenting it as a general definition of resonance. The periods are in the ratio 1:2:4 in the stated order. | 3 |
| **High Altitude Projectile** (2023) | Corrected the impossible maximum altitude of 3 Earth radii to **1.5 Earth radii** above the surface. Kept the launch speed; asked for the trajectory with justification, speed at maximum altitude, and launch angle above the horizontal. The corrected data permit a bound elliptical trajectory and a real numerical answer. | 2+2+2 = 6 |
| **Sun–Jupiter Barycenter** (2018) | Specified circular barycentric orbits and a 5.2 AU centre-to-centre separation. Clarified that the angular displacement is the maximum displacement from the Sun's mean position. Retained the calculation of barycentre distance, orbital speed, angular displacement, and period. | 2+3+3 = 8 |
| **Not a Circle!** (2025) | Simplified the introductory historical passage; clarified the comparison with a circular orbit of the **same semimajor axis**. Retained the minimum-to-maximum flux ratio and satellite-launch mechanical-energy calculation. Reduced the angular-momentum subpart from four marks to three. The surface-launch assumption should be expressed as starting at rest with no rotation or dissipative losses before final publication. | 2+3+4 = 9 |
| **Early Solar System** (2023) | Consolidated the initial and final radius calculations in part (a), allowing the final radius to be reused in part (c). Specified uniform area distribution of cloud centres in a circular region and asked whether the contracted cloud lies entirely inside the habitable zone. Provided the moment of inertia and the tidal-disruption distance relation where needed. Simplified assumptions and eliminated the repeated radius calculation. | 2+3+3+2 = 10 |
| **Kilonova: A Collision Course!** (2019) | Separated circular binary motion and independent radial infall into two clearly labelled cases. Specified edge-on observation, zero barycentre radial velocity, and negligible gravitational-wave losses for the circular binary. For infall, specified Newtonian gravity, initially stationary identical stars, and negligible tidal deformation and energy loss. Asked for the speed immediately before surface contact and the approximate collision time when the initial separation is much greater than the stellar radius; this avoids requiring the exact finite-radius infall integral. | 3+4+2+4 = 13 |
| **Kepler's Law** (2021) | Rewrote the historical introduction and replaced ambiguous apsis distances with clearly defined periapsis and apoapsis quantities. Specified an instantaneous tangential increase to the local escape speed and asked for the subsequent trajectory. Added a comparison of the minimum speed increase required at the two apsides. For thermal equilibrium, specified the spherical satellite, uniform temperature, albedo, blackbody thermal emission, and neglected planetary shadow/heating. | 2+2+3+2+6+4 = 19 |
| **Orbital Period** (2025) | Removed the ambiguity in the minor-axis crossing question by explicitly asking for **both the minimum and maximum crossing times**. Kept the major-axis crossing in part (a). No route choice or assumption is now required from the student. | 2+4 = 6 |
| **Asteroid Belt** (2022) | Removed unused mass and radius data. Specified a coplanar prograde encounter and circular Earth orbit. Asked for orbital dimensions first, warning time second, and relative encounter speed third, with Earth's gravity neglected for the encounter calculation. This ordering builds progressively from the new orbit to the encounter. | 2+2+4 = 8 |
| **Satellite Worlds** (2025) | Specified the opposition geometry and retained the angular diameter of 0.8 arcsec, surface gravity, and orbital radius. Simplified the exobase description. Replaced RMS speed at 90 K with the explicitly supplied mean molecular speed at 150 K, and connected the speed ratio to an approximate gas-retention criterion. This is a deliberate change of the numerical model, so the old answer key cannot be reused. | 4+2+4 = 10 |
| **Realistic Orbits** (2025) | Specified the centre-of-mass condition directly in the stem. Increased the moon radius from **2,000 km to 4,000 km** to make the implied density realistic. Retained the orbital speed relative to the barycentre, planet mass, planet radius, distance and mass-ratio questions. | 5+2 = 7 |
| **Perturbed Circular Orbit** (2024) | Explicitly specified a circular initial orbit, altitude of 15 Earth radii, initial mass of 5,000 kg inclusive of the ejected mass, and ejection speed relative to the remaining spacecraft. Both languages ask for changes in angular momentum and mechanical energy. The convention for comparing pre- and post-ejection mass remains to be made explicit before final marking. | 4+3+4 = 11 |
| **To Breathe or Not to Breathe** (2025) | Replaced the problematic task of finding an atmospheric boundary from equality of escape and molecular speeds with a physically motivated, approximate gas-retention question. Supplied the mean molecular speed relation and six-times-speed criterion. Asked whether oxygen can be retained and what minimum planet mass is necessary at unchanged radius and temperature. This changes the task and requires a new key. | 3+2 = 5 |
| **Visibility of Bangladesh Satellite-1** (2018) | **Retained.** Defined a geostationary satellite, supplied the orbital radius, and clarified maximum latitude, visible surface fraction, and antenna elevation from a specified observer in Bangladesh. Used the satellite longitude 119.1° E and observer coordinates 24° N, 90° E rather than an unspecified latitude or a longitude-only geometry. Retain the Chapter 5 version as instructed; reconcile overlapping Chapter 2 content separately, without deleting this problem. | 3+3+4 = 10 |
| **Subtotal** | 19 revised Regional problems | **140** |

### 3.1 Response to the proposed marks for the eight previously unmarked problems

The scientific audit proposed 56 marks across eight previously unmarked Regional problems. The table below compares those proposals with the allocations printed in the revised source. The rationale concerns the wording and required work in the revised questions; these are working editorial allocations, pending final review.

| Problem | Audit's proposed marks | Revised marks | Rationale for the revised allocation |
|---|---:|---:|---|
| Orbital Period | 3+5 = 8 | 2+4 = 6 | Part (a) is a direct application of Kepler's third law and the half-period relation (2). Part (b) now asks for both minor-axis crossing times (4); the eccentricity and swept-area/time calculation are common to both arcs, and the second time follows by subtraction from the period. |
| Asteroid Belt | 2+3+2 = 7 | 2+2+4 = 8 | The subparts have been reordered: orbital dimensions (2), warning time (2), then relative encounter speed and overtaking direction (4). The warning-time allocation is unchanged; the relative-speed subpart gains one mark for applying orbital energy or the vis-viva relation, comparing the two speeds consistently and identifying which body overtakes the other. |
| Escape!! | 3 | Removed | Excluded from the revised collection; no marks retained. Escape-speed scaling is covered by the retained problems (see Section 5.1). |
| Satellite Worlds | 4+3+3 = 10 | 4+2+4 = 10 | Keep four marks for estimating Titan's density. Part (b) directly reuses the radius and surface gravity obtained or supplied in part (a) to calculate the exobase escape speed (2). Part (c) now requires the mean molecular speed, its ratio to the escape speed and application of the retention criterion (4), rather than the earlier RMS-speed comparison. |
| Realistic Orbits | 5+2 = 7 | 5+2 = 7 | Accepted unchanged. Deriving and solving the barycentric orbital-distance equation, including rejection of the overlapping solution, merits five marks; the mass ratio follows from the centre-of-mass relation (2). The increased moon radius does not change this allocation. |
| Perturbed Circular Orbit | 3+4+4 = 11 | 4+3+4 = 11 | Retain the total of eleven marks, shifting one mark to part (a), which requires the initial circular speed, momentum conservation for the recoil in the radial direction and the resulting speed. Part (b) reuses these quantities to calculate changes in angular momentum and mechanical energy (3); the mass-comparison convention still needs clarification. Part (c) retains four marks for the new orbital parameters and the two apsidal distances. |
| Shrinking Space | 3+2 = 5 | Removed | Excluded from the revised collection; no marks retained, for the thematic and modelling reasons in Section 5.1. |
| To Breathe or Not to Breathe | 5 (internal split 2+2+1) | 3+2 = 5 | The original single question has been replaced by two parts. Allocate three marks to the molecular-speed and escape-speed calculations and the gas-retention conclusion, and two to determining the minimum planetary mass at fixed radius and temperature. The total is unchanged. |
| **Total** | **56** | **47** | **Six retained questions; two removed.** |

Of the 56 proposed marks, eight belonged to the two removed problems. The six retained problems therefore had 48 marks proposed in the audit and now carry 47 marks. The one-mark net reduction comes from reducing Orbital Period by two marks and increasing Asteroid Belt by one. All other changes redistribute marks internally without changing the corresponding problem totals.

The 47 marks are already included in the revised Regional subtotal of 140 marks and the revised Chapter 5 total of 185 marks. The chapter is organised by topic and approximate difficulty rather than by mark total alone.

## 4. Important scientific checks on the revised questions

These checks refer to the editor's revised text, not necessarily the previous audit's answer key.

### High Altitude Projectile

Let the Earth's gravitational parameter be $\mu=GM_\oplus$ and its radius be $R=R_\oplus$. The initial specific mechanical energy is $-\mu/(3R)$, giving a semimajor axis of $1.5R$. The maximum centre distance for any bound orbit with that energy is $3R$, so the original height of $3R$ above the surface was impossible.

Under the corrected height of $1.5R$ above the surface:

- The trajectory is an elliptical arc.
- The speed at maximum altitude is $\sqrt{2GM_\oplus/(15R_\oplus)}$.
- Conservation of angular momentum gives a launch angle of approximately 37.8° above the horizontal.

Neglect Earth's rotation and air resistance to complete the idealized model.

### Realistic Orbits

The earlier density concern applied to the **old 2,000 km moon radius**. The current working source already specifies a 4,000 km radius.

The physically admissible orbital solution is approximately:

- Centre-to-centre distance: 72,900 km.
- Planet-to-moon mass ratio: 8.85.
- Moon mass: approximately $8.6\times10^{23}$ kg.
- Implied mean moon density with 4,000 km radius: approximately 3,200 kg/m³.

This is a reasonable density for a rocky body. The smaller mathematical distance root (approximately 8,236 km) is inadmissible because the body radii sum to 11,400 km. The radius change therefore addresses the audit's physical-realism concern without changing the admissible orbital solution.

### Satellite Worlds

Using the revised mean molecular speed relation, Titan's estimated radius is approximately 2,466 km, and escape speed at the exobase is approximately 2.035 km/s. At 150 K the mean nitrogen molecular speed is approximately 337 m/s, giving a ratio of approximately **6.04**.

Under the explicitly supplied approximate six-times criterion, Titan can retain nitrogen. The result is close to the threshold, so intermediate quantities should not be rounded too aggressively; assess consistent calculations using the adopted constants. The previous key of 7.2 is based on a different temperature and RMS-speed model and must not be carried over.

### To Breathe or Not to Breathe

At 17°C (290.15 K), the mean molecular speed for oxygen is approximately 438 m/s and the surface escape speed for the stated planet is approximately 255 m/s. The planet cannot retain oxygen under the stipulated rule. The minimum mass at unchanged radius and temperature is approximately $2.12\times10^{23}$ kg.

The six-times criterion is an approximation for long-term thermal retention, not a universal atmospheric boundary or a complete model of atmospheric escape.

### Perturbed Circular Orbit

The question is mechanically solvable, but part (b) should specify the comparison between the spacecraft's full 5,000 kg mass before ejection and its remaining 4,500 kg mass afterward, or between the retained 4,500 kg material before and after. These are different definitions of the change in extensive quantities.

For the final version, one convention should be stated in the question and its answer key. Until clarified, either consistently applied convention is defensible.

## 5. Removed, withheld and retained problems

### 5.1 Regional problems removed from Chapter 5

Four Regional problems were deliberately excluded from the revised active collection. The editorial rationale below is based on the original problem statements. Removal reflects thematic relevance, pedagogical value, redundancy and, where applicable, scientific ambiguity; it does not imply that every removed question has an incorrect answer.

| Removed problem | Original task | Reason for removal |
|---|---|---|
| **Driving the Space Car** (Regional 2024) | Calculate the travel time to Alpha Centauri at a constant speed of 100 km/s using the supplied light-travel times. | The calculation is fundamentally a distance–speed–time exercise with unit conversion. It does not test gravitation, orbital dynamics or Kepler's laws. The astronomical setting is incidental to the mechanics, and the same elementary skill can be practised elsewhere. |
| **Apparent Weight in a Rocket** (Regional 2024) | Calculate a 50 kg passenger's apparent weight in a rocket accelerating vertically upward at 9.8 m/s², with local gravity given. | This is a standard Newton's second-law/apparent-weight exercise analogous to an accelerating lift. The result of 980 N follows directly from $N=m(g+a)$ under the local constant-gravity assumption. It does not require celestial mechanics, and the original five-mark allocation is disproportionate to the calculation. It would fit introductory Newtonian mechanics better. |
| **Escape!!** (Regional 2025) | Given the surface escape speed and its relation to local gravitational acceleration, find the escape speed at a height of three planetary radii. | For the exterior field of a spherical planet, $g(r)=GM/r^2$, so $v_e\propto r^{-1/2}$; the answer follows in one scaling step (5 km/s). The physical idea is valid under the spherical-gravity assumption, but the exercise duplicates escape-speed concepts already used more meaningfully in **To Breathe or Not to Breathe**, **Satellite Worlds**, and **Kepler's Law**. Retaining those questions provides more varied and substantive practice. |
| **Shrinking Space** (Regional 2025) | Estimate the speed needed for a round trip to Alpha Centauri within a traveller's remaining lifetime, then estimate the path-shortening factor for a hypothetical wormhole traversed by a slower spacecraft. | The first part mixes interstellar travel-time arithmetic with a potential relativistic interpretation: the stated age and lifetime naturally refer to the traveller's proper time, whereas the distance is in the Earth frame. Classical and relativistic treatments give different results, as reflected in the old key. The wormhole premise is hypothetical and offers no specified space-time model beyond an assumed shortened path. The problem primarily concerns kinematics, relativity and speculative travel rather than orbital mechanics; a separate relativity-themed treatment would require explicit reference frames and assumptions. |

The retained questions still cover the relevant escape-speed, gravitation, orbital-energy and dynamical concepts. Removing the four exercises makes room for a more coherent, progressively challenging collection without removing an essential celestial-mechanics learning objective.

### 5.2 Withheld problem: Missing Mass (Regional 2025)

**Missing Mass** is kept commented out rather than counted as an active question or included among the four newly removed problems. It asks for the galaxy's total dark-matter mass fraction from measured and predicted circular speeds at a single radius (20 kpc). Under a spherical enclosed-mass approximation, the given speeds imply an enclosed dark-matter fraction of $1-(150/250)^2=0.64$ within that radius. They do not determine the global fraction of the galaxy; for a general flattened mass distribution, the enclosed-mass inference also requires further modelling assumptions. If reconsidered for publication, the question should explicitly ask for the fraction within 20 kpc and state the adopted mass model.

### 5.3 Retained National problems

| Official problem | Editorial status | Marks in revised chapter |
|---|---|---:|
| The First Interstellar Comet | Retained as a separately included National 2022 problem; wording and answer key unchanged. | 8 |
| Sun Rays and Solar Bodies | Retained as a separately included National 2020 problem; wording and answer key unchanged. | 14 |
| Retrograde Motion | Retained as a separately included National 2022 problem; wording and answer key unchanged. | 23 |
| **Retained National subtotal** | Three active problems | **45** |
| **Combined total** | 22 active problems | **185** |

The three National files, their figures and their existing answer keys remain intact. The official resources/citations section following Chapter 5 is unchanged.

## 6. Implemented chapter organization

Problems are arranged by topic and approximate difficulty:

1. **Orbital geometry and Kepler's laws:** Elliptical Orbits → Kepler's Second Law → Great Opposition → Orbital Resonance → Orbital Period → Retrograde Motion.
2. **Circular motion and two-body systems:** Earth's Mass Loss → Geological Black Hole → Visibility of Bangladesh Satellite-1 → Sun–Jupiter Barycenter → Realistic Orbits.
3. **Orbital energy and trajectories:** To Breathe or Not to Breathe → Satellite Worlds → High Altitude Projectile → Not a Circle! → Asteroid Belt → Perturbed Circular Orbit → Kepler's Law.
4. **Astrophysical applications:** Early Solar System → Kilonova: A Collision Course! → Sun Rays and Solar Bodies → The First Interstellar Comet.

The topic divisions are source comments, not printed subsection headings.

## 7. Scientific and editorial verification checklist

- [x] Correct the numerical inconsistency in High Altitude Projectile.
- [x] Specify the final circular orbit in Earth's Mass Loss and the relative circular orbit in Geological Black Hole.
- [x] Correct Earth's semimajor axis and clarify swept-area geometry.
- [x] Specify prograde resonance and encounter geometry.
- [x] Ask for both minor-axis crossing times in Orbital Period.
- [x] Increase the moon radius in Realistic Orbits.
- [x] Retain Bangladesh Satellite-1.
- [x] Assign marks to all 19 working problems.
- [ ] Clarify mechanical-energy/angular-momentum mass convention in Perturbed Circular Orbit.
- [ ] State the surface-launch idealizations for Not a Circle! and High Altitude Projectile; check key and English/Bengali correspondence.
- [x] Remove the four agreed Regional problems and retain the three National problems in their topic groups.
- [x] Update result boxes and keys for revised statements and reordered subparts.
- [ ] Independently verify the numerical answers and marking conventions for all revised problems.
- [x] Preserve the official preamble and global macros; apply square-bracket marks locally within Chapter 5.
- [x] Implement the agreed topic-based order and verify the source mark total (185).
- [ ] Compile the booklet; verify content, numbering, bilingual consistency, figures, page layout, answer boxes, constants, and table-of-contents links.
- [x] Confirm by source comparison that the revision is confined to Chapter 5.

**Verification status:** The revised source contains 22 active problems (185 marks), excludes all four selected Regional problems, retains Bangladesh Satellite-1, and uses the topic-wise order documented above. The scientific checks are based on source inspection and selected analytical calculations. Full PDF compilation and independent verification of every solution remain outstanding.
