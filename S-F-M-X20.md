# S.F.M x20

The **S.F.M x20**, full name **Synthetic Fusion Modulator x20**, is a sustained-reaction fusion reactor developed by Citrus Technologies Inc. It achieves fusion through Proximity Lattice Reaction (PLR), a passive self-sustaining process that requires no bombardment array.

| S.F.M x20 | |
|---|---|
| **Type** | Sustained Proximity Lattice Reactor |
| **Developer** | Citrus Technologies Inc., Advanced Reactor Division |
| **In association with** | National Electrodynamics, Parafield Corp. |
| **Location** | Fairview Research Complex |
| **Fuel** | 20 solid synthetic isotope rods, zirconium-clad |
| **Output** | Approximately 90 percent of Fairview R.C. |
| **Status** | Operational, cleared April 15 2013 |
| **First appearance** | `CTI-SFM-X20-TECH` |

## Design

### Proximity Lattice Reaction (PLR)

The S.F.M does not ignite fuel like the S.F.R. It instead positions rods close enough for the heavy-nucleus lattice in the isotope cores to exchange neutron flux. That mutual excitation starts a slow, self-sustaining fusion reaction across the cluster. Output is controlled directly by rod spacing: tighter proximity means higher neutron exchange and more energy yield, wider spacing throttles it back down.

The water jacket makes this inherently stable. Any thermal spike increases moderation automatically, which slows the reaction rather than feeding it. The S.F.M does not escalate under disturbance the way the S.F.R does.

### Fuel rod architecture

Each fuel element is a solid synthetic isotope rod seated inside reinforced zirconium alloy cladding. The cladding keeps the isotope core isolated from direct coolant contact and is rated for prolonged neutron bombardment and thermal cycling. The rod is a [REDACTED] compound derivative, re-engineered by Citrus from Parafield's existing isotope series for low-flux sustained output.

Once cladded, each rod is submerged in a continuously circulated cold water jacket. The water handles two jobs: it keeps the cladding surface temperature in range, and it acts as a neutron moderator, slowing flux enough to prevent the reaction from running away on its own.

### Rod configuration

The 20 rods are split into four independent groups of five, designated **Clusters A through D**. Each cluster can be brought online or pulled offline without affecting the others, which gives operators real load flexibility. Minimum viable output needs at least two active clusters. Full power runs all four at calibrated proximity.

## Operating specifications

| Variable | Standard Value | Critical Threshold |
|---|---|---|
| **Rod Proximity** | 40 to 80 cm | Below 20 cm (Runaway Risk) |
| **Coolant Temperature** | 15 to 40 C | Above 80 C (SCRAM Trigger) |
| **Neutron Flux Index (NFI)** | 1.0 to 3.5 | Above 5.0 (Auto-SCRAM) |
| **Cladding Integrity** | 90 to 100 percent | Below 60 percent (Cluster Offline) |

## Safety systems

### Primary: SCRAM

When NFI exceeds 5.0 or coolant temperature exceeds 80 C, control room personnel initiate SCRAM. If no action is taken within 15 seconds of threshold breach, the F.R.C. facility AI takes over and executes AUTO-SCRAM without waiting for operator input. AUTO-SCRAM drives all clusters to maximum rod separation and bumps coolant circulation to emergency flow rate.

### Secondary: Emergency Rod Separation (E.R.S.)

If SCRAM does not bring NFI below 5.0 within 30 seconds, hydraulic separation arms physically drive all 20 rods past critical proximity at once. The system is spring-loaded and requires no facility power to trigger, meaning a full blackout still engages it automatically. The reaction attenuates to zero within roughly 45 seconds of full separation.

### Tertiary: Boron Curtain Injection (B.C.I.)

If E.R.S. is mechanically compromised and separation is incomplete, concentrated boron solution is pumped directly into the water jacket across all active clusters. Boron absorbs neutron flux aggressively, chemically killing the reaction and forcing NFI to zero. The reactor is contaminated afterward and requires full decontamination before returning to service. Estimated downtime is 3 to 6 weeks.

## Comparative notes

| | S.F.R Mark I | S.F.M x20 |
|---|---|---|
| **Reaction Type** | Pulsed ICF (Laser) | Sustained PLR (Proximity) |
| **Fuel Format** | Discrete pellet cells | Solid zirconium-clad rods |
| **Peak Output** | ~80 percent of United Columbus | ~90 percent of Fairview R.C. |
| **Primary Risk** | Laser symmetry / timing error | Rod proximity miscalibration |
| **Passive Safety** | None, disturbance escalates | Yes, disturbance attenuates |
| **Worst Case** | Thermal Runaway / Superstructure loss | Chemical contamination (BCI) |

## History

Developed by Citrus Technologies following independent research into Parafield Corp's proprietary synthetic isotope series. The x20 prototype was stable for 11 days before the formal demonstration. After a 22 day grid trial with one operator-error incident, Batista Cakewalk formally declared the project a success on April 15 2013. Source: `CTI-SFM-X20-TECH`, `CTI-MEET-001`, `CTI-CALL-002`.

## Appearances

* `CTI-SFM-X20-TECH`
* `CTI-MEET-001` (in main repo)
* `CTI-CALL-001` (in main repo)
* `CTI-CALL-002` (in main repo)

[[Cat-Technology]] [[Cat-Reactors]]
