# TEA Architecture — Overview Energy SBSP

## Document Purpose
This is the single source of truth for the techno-economic analysis model architecture. Every variable, formula, source, and design decision is recorded here. Updated as we work through each block.

**Last updated:** All 9 blocks complete. Ready for implementation.

**TEA Scope:** Commercial-scale deployment of Overview Energy's SBSP system. 10-25 GEO satellites beaming NIR laser power to existing US solar farms. Current state-of-the-art technology parameters. US-only operations. Benchmark against current US terrestrial solar+storage LCOE (~$55/MWh).

**Central question:** At commercial scale with current technology, does Overview Energy's SBSP architecture cross the feasibility threshold — and if not, what specific parameters need to improve and by how much?

---

## Architecture Overview

Nine blocks, sequential dependency chain:

```
Block 1: Settings (Context & Environment)
    ↓
Block 2: Satellite (Physical Design)
    ↓
Block 3: Launch (Earth to Orbit) ← depends on Block 1 (orbit) + Block 2 (mass)
    ↓
Block 4: CAPEX ← aggregates Block 2 (manufacturing) + Block 3 (launch)
    ↓
Block 5: OPEX ← depends on Block 4 (asset value basis)
    ↓
Block 6: Energy Production (On-Satellite) ← depends on Block 1 (orbit) + Block 2 (array specs)
    ↓
Block 7: Transmission (Satellite to Earth) ← depends on Block 1 (distance/atmosphere)
    ↓
Block 8: Ground Conversion (Light to Grid Electricity)
    ↓
Block 9: LCOE Calculation ← aggregates Block 4 + 5 + 6 + 7 + 8
```

**Cross-dependencies noted but not modeled as feedback loops:**
- Satellite mass (Block 2) ↔ Launch cost (Block 3): heavier = more expensive to launch
- Satellite mass (Block 2) ↔ Energy production (Block 6): heavier = more power but more cost
- Array mass fraction (Block 2) ↔ Laser/bus capability: more array = more power but less mass for transmission hardware
- Ground location (Block 1) ↔ Atmospheric loss (Block 7): site selection affects transmission
- Ground location (Block 1) ↔ Local costs: construction, permitting, labor vary by geography (NOT MODELED — US-only assumption)

---

## Block 1 — Settings (Context & Environment)

Physical facts defined by the choice of architecture. Not assumptions — these follow from Overview Energy's design decisions.

### Variables

| Variable | Value | Units | Source | Source URL | Confidence | Notes |
|----------|-------|-------|--------|-----------|------------|-------|
| orbital_altitude | 35,786 | km | GEO definition | — | High | Physics/orbital mechanics |
| solar_irradiance_geo | 1,361 | W/m² | Solar constant (AM0) | — | High | Physics constant |
| sun_exposure_fraction | 0.99 | dimensionless | GEO eclipse analysis: max 72 min near equinox | [S1] NOAA OSPO | High | Orbital mechanics, well-characterized |
| ground_location | US-based | — | Simplifying assumption | — | — | US terrestrial LCOE as benchmark |
| terrestrial_lcoe_benchmark | 60.5 | $/MWh | Lazard LCOE v17.0, standalone utility-scale solar range $29-92/MWh, arithmetic midpoint | [S2] Lazard v17.0, June 2024 | High | **CORRECTED from $55.** Midpoint of $29-92 = $60.5. Solar+storage midpoint ~$135. |
| number_satellites | 10 | count | Model scope decision | — | — | Commercial-scale deployment (range: 10-25) |

### Formulas
None — this block is constants and choices.

### Design Decisions
- **GEO orbit:** Fixed per Overview Energy's architecture. Determines sun exposure, transmission distance, and launch requirements.
- **US-only:** Simplifying assumption. Terrestrial LCOE benchmark and ground-side costs use US values. Other geographies discussed qualitatively in essay.
- **Existing solar farms as ground receivers:** Overview's core go-to-market. No dedicated ground station CAPEX. Laser beam directed at existing utility-scale solar farms to supplement their output. Ground infrastructure cost removed from model.
- **10 satellites as baseline constellation:** Represents commercial-scale deployment, enough to trigger manufacturing learning curve, realistic near-term target.

---

## Block 2 — Satellite (Physical Design & Specifications)

Defines the satellite's physical characteristics. Outputs mass figures and power specs. No costs in this block.

### Variables

| Variable | Value | Units | Source | Source URL | Confidence | Notes |
|----------|-------|-------|--------|-----------|------------|-------|
| mass_satellite | 10,000 | kg | Team assumption informed by GEO comms satellite analogues. Jupiter-3 (largest GEO comms) is 9,200 kg. ViaSat-3 is ~6,400 kg. | [S4] Krebs, Gunter's Space Page; team assumption | Medium | **NOTE:** TechCrunch article describes concept qualitatively but does not include numerical mass spec. 10,000 kg is team estimate (~2x large GEO comms). Range: 8,000-15,000 kg |
| fraction_solar_array | 0.90 | dimensionless | Team assumption. Consistent with Overview concept (predominantly solar array spacecraft). | Team assumption | Medium | Not sourced from published Overview specs. TechCrunch article does not specify numerical fraction. Conservative range: 0.70-0.95 |
| specific_power_array | 175 | W/kg | Redwire ROSA/iROSA flexible arrays, current state of art | [S5] Redwire ROSA Flysheet 2023 | High | **CORRECTED range.** Current ROSA: 71-124 W/kg across 6 configurations. Larger arrays analogous to SBSP scale (SUNSTONE, PHENACITE): 71-98 W/kg. Smallest config (OPAL): 100-124 W/kg. Our 175 W/kg is aspirational next-gen. Rated at STC (1,000 W/m²). Already incorporates solar cell efficiency (~30% for triple-junction GaAs). |

### Derived Quantities

| Quantity | Formula | Value | Units |
|----------|---------|-------|-------|
| mass_solar_array | mass_satellite × fraction_solar_array | 9,000 | kg |
| mass_laser_and_bus | mass_satellite × (1 - fraction_solar_array) | 1,000 | kg |

### Design Decisions
- **fraction_solar_array = 0.90:** Using Overview's own claim as baseline rather than discounting to 0.70. The company has publicly stated this; we should cite it as such.
- **specific_power_array = 175 W/kg:** Midpoint of current commercially available range. No future projections — we use today's state of the art.
- **Solar cell efficiency not a separate variable:** Already captured within specific_power_array. Noted architecturally: specific_power = f(cell_efficiency, areal_density, irradiance). If needed for deeper analysis, these sub-variables can be broken out.
- **No separate laser/bus mass split:** Insufficient data to split the remaining 10% between laser system and bus. Treated as a single "non-array" category.

### Outputs → Downstream

| Output | Value | Feeds into |
|--------|-------|------------|
| mass_satellite | 10,000 kg | Block 3 (launch), Block 4 (CAPEX) |
| mass_solar_array | 9,000 kg | Block 6 (energy production) |
| specific_power_array | 175 W/kg | Block 6 (energy production) |

---

## Block 3 — Launch (Earth to Orbit)

Getting the satellite from ground to GEO. Modeled as purchasing launch missions, not as abstract $/kg.

### Key Insight
Launch providers sell missions, not kilograms. A 10,000 kg satellite on a rocket that can carry 26,700 kg gets the benefit of sharing that capacity if multiple satellites fit. The effective cost per satellite depends on both the mission price and how many satellites fit per launch.

### Variables

| Variable | Value | Units | Source | Source URL | Confidence | Notes |
|----------|-------|-------|--------|-----------|------------|-------|
| **Baseline: Falcon Heavy** | | | | | | |
| cost_per_launch_fh | 150,000,000 | $ | SpaceX: $150M expendable (Musk, CNBC 2018); $97M is reusable config (8,000 kg GTO only). Must fly expendable for 10,000 kg satellite. | spacex.com; CNBC 2018 | High | **CORRECTED from $97M.** $97M is reusable (8,000 kg GTO — too small for 10,000 kg sat). Expendable required at $150M. |
| capacity_to_gto_fh | 26,700 | kg | SpaceX published specs | [S6] SpaceX official; Sheetz, CNBC 2018 | High | Expendable configuration |
| **Scenario: Starship Conservative** | | | | | | |
| cost_per_launch_ss_con | 90,000,000 | $ | Voyager Technologies 10-K SEC filing (March 2026), Starlab launch services contract | [S8] Voyager 10-K SEC filing; SpaceX official | Medium | **CORRECTED from $150M.** Actual Starlab contract price is $90M per Voyager SEC filing. |
| capacity_to_gto_ss_con | 15,000 | kg | Conservative GTO estimate with limited refueling | [S8] SpaceX official | Low | Highly uncertain |
| **Scenario: Starship Optimistic** | | | | | | |
| cost_per_launch_ss_opt | 50,000,000 | $ | Mature operations, rapid reusability | [S8] SpaceX aspirational targets | Low | Aspirational |
| capacity_to_gto_ss_opt | 21,000 | kg | Full refueling capability | [S8] SpaceX official | Low | |
| **Scenario: New Glenn Conservative** | | | | | | |
| cost_per_launch_ng_con | 90,000,000 | $ | Early operations, limited booster reuse | [S7] Blue Origin; industry estimates | Medium | |
| capacity_to_gto_ng_con | 13,000 | kg | Blue Origin published spec | [S7] Blue Origin official | High | Hardware constraint, doesn't change |
| **Scenario: New Glenn Optimistic** | | | | | | |
| cost_per_launch_ng_opt | 60,000,000 | $ | Mature operations, routine booster reuse | [S7] Blue Origin; industry estimates | Medium | |
| capacity_to_gto_ng_opt | 13,000 | kg | Same hardware | [S7] Blue Origin official | High | |

### Formulas

```
satellites_per_launch = floor(capacity_to_gto / mass_satellite)
    → ERROR if mass_satellite > capacity_to_gto (vehicle cannot fly this satellite)

cost_launch_per_satellite = cost_per_launch / satellites_per_launch

total_launches = ceil(number_satellites / satellites_per_launch)

cost_launch_total = total_launches × cost_per_launch
```

### Baseline Calculation (Falcon Heavy Expendable, 10 satellites)

```
satellites_per_launch = floor(26,700 / 10,000) = 2
cost_launch_per_satellite = $150M / 2 = $75M
total_launches = ceil(10 / 2) = 5
cost_launch_total = 5 × $150M = $750M
```

### All Scenarios Summary (10,000 kg satellite, 10 satellite constellation)

| Scenario | Sats/launch | Cost/sat | Total launches | Total cost |
|----------|-------------|----------|---------------|------------|
| Falcon Heavy Expendable (baseline) | 2 | $75M | 5 | $750M |
| Starship Conservative | 1 | $150M | 10 | $1,500M |
| Starship Optimistic | 2 | $25M | 5 | $250M |
| New Glenn Conservative | 1 | $90M | 10 | $900M |
| New Glenn Optimistic | 1 | $60M | 10 | $600M |

### Design Decisions
- **Mission-based costing, not $/kg:** More accurate reflection of how launch is actually purchased. Captures the benefit of fitting multiple satellites per launch.
- **Falcon Heavy as baseline:** Only fully operational vehicle that can handle 10,000 kg to GTO. Starship and New Glenn are scenarios.
- **Expendable Falcon Heavy required:** At 10,000 kg satellite mass, reusable Falcon Heavy (~8,000 kg GTO capacity) cannot carry the satellite. Must fly expendable at $150M. **CORRECTED:** $97M is the reusable price, not expendable.
- **GTO not GEO pricing:** Launch providers quote to GTO. Final GEO insertion uses satellite's own propulsion, included in satellite mass (Block 2).
- **Starship conservative matches Falcon Heavy:** At $150M/launch and 1 sat per launch, Starship conservative equals Falcon Heavy per-satellite cost ($150M vs $75M×2 launches). The real differentiator is Starship optimistic at $25M/sat.

### Outputs → Downstream

| Output | Value (baseline) | Feeds into |
|--------|-----------------|------------|
| cost_launch_per_satellite | $75M | Block 4 (CAPEX) |
| cost_launch_total | $750M | Block 4 (CAPEX) |
| total_launches | 5 | Essay discussion (timeline) |

---

## Block 4 — CAPEX (Capital Expenditure)

Total upfront cost to build and deploy the constellation. Two cost lines: manufacturing and launch. Ground infrastructure cost excluded (existing solar farms used as receivers).

### Variables

| Variable | Value | Units | Source | Source URL | Confidence | Notes |
|----------|-------|-------|--------|-----------|------------|-------|
| cost_manufacturing_per_kg | 10,000 | $/kg | Analogized from GEO comms satellites ($15k-30k/kg) with downward adjustment for power satellite simplicity (90% solar array, minimal complex electronics). No direct public source for power satellite manufacturing. For reference: Starlink ~$3,800/kg (mass-produced LEO); OneWeb ~$15,000/kg (outsourced); Iridium NEXT ~$56,000/kg (bespoke). | [S11] Industry estimates | Low | **Single most important assumption to validate.** Range: $5,000-$20,000/kg. Fully burdened: includes build, integrate, test, pre-launch insurance. |
| learning_rate | 0.85 | dimensionless | Standard aerospace learning curve (Wright's Law): 15% cost reduction per doubling of cumulative units | [S9] Wright 1936; [S10] ARK Invest | Medium | Range: 0.80-0.90 |

### Formulas

```
cost_manufacturing_first_satellite = mass_satellite × cost_manufacturing_per_kg
    = 10,000 × $10,000 = $100M

average_manufacturing_cost_per_satellite = cost_manufacturing_first_satellite × number_satellites ^ log2(learning_rate)
    where log2(0.85) = -0.234
    = $100M × 10^(-0.234) = $100M × 0.585 = $58.5M

total_manufacturing_cost = number_satellites × average_manufacturing_cost_per_satellite
    = 10 × $58.5M = $585M

total_launch_cost = $750M [from Block 3 baseline — CORRECTED]

total_capex = total_manufacturing_cost + total_launch_cost
    = $585M + $750M = $1,335M
```

### CAPEX Composition (Baseline)

| Component | Cost | % of total |
|-----------|------|-----------|
| Manufacturing | $585M | 44% |
| Launch | $750M | 56% |
| **Total CAPEX** | **$1,335M** | **100%** |
| Per satellite (avg) | $133.5M | — |

### Design Decisions
- **$10,000/kg base case:** Likely conservative for what is essentially commodity solar arrays + laser, but we lack direct evidence for power satellite manufacturing costs. This is flagged as the model's weakest assumption.
- **Ground infrastructure excluded:** Overview beams to existing solar farms. No dedicated ground station CAPEX.
- **Integration, testing, insurance folded into manufacturing $/kg:** Rather than separate line items, the $10,000/kg is "fully burdened" to keep the model clean.
- **Learning curve applied:** 15% cost reduction per doubling is standard aerospace but may be conservative if Overview achieves SpaceX-like manufacturing innovation.

### Outputs → Downstream

| Output | Value (baseline) | Feeds into |
|--------|-----------------|------------|
| total_capex | $1,335M | Block 9 (LCOE) |
| total_manufacturing_cost | $585M | Block 5 (OPEX basis) |
| total_launch_cost | $750M | Block 9 |
| capex_per_satellite | $133.5M | Analysis |

---

## Block 5 — OPEX (Operating Expenditure)

Ongoing annual costs to operate the constellation. One cost line: satellite O&M as percentage of manufacturing value.

### Variables

| Variable | Value | Units | Source | Source URL | Confidence | Notes |
|----------|-------|-------|--------|-----------|------------|-------|
| opex_satellite_fraction | 0.02 | per year | Industry standard for GEO satellite annual O&M (1-3% of satellite value) | [S17] Industry standard | Medium | Covers: ops center staffing, station-keeping management, beam pointing operations, health monitoring, anomaly resolution. Fleet efficiencies at 10+ sats. |

### Formulas

```
annual_opex_total = number_satellites × average_manufacturing_cost_per_satellite × opex_satellite_fraction
    = 10 × $58.5M × 0.02 = $11.7M/year
    = $1.17M per satellite per year
```

### Design Decisions
- **Single O&M percentage:** Covers all operational costs including beam management. Keeps model clean.
- **Insurance excluded:** Insurance is a financial decision (can choose to self-insure), not a technical operating cost. Noted as potential additional cost in essay.
- **Propellant/station-keeping:** Already captured — propellant mass in Block 2 satellite mass, operational cost in O&M percentage.
- **Ground-side operating costs excluded:** Existing solar farms bear their own costs. No incremental ground OPEX for SBSP.
- **Based on manufacturing cost, not replacement value:** O&M is for maintaining the hardware. Launch cost is sunk.

### Outputs → Downstream

| Output | Value (baseline, 10 sats) | Feeds into |
|--------|--------------------------|------------|
| annual_opex_total | $11.7M/year | Block 9 (LCOE) |

---

## Block 6 — Energy Production (On-Satellite)

How much electrical power the satellite generates from sunlight. Pure physics plus one empirical parameter (degradation). Outputs power available for laser transmission.

### Variables

| Variable | Value | Units | Source | Source URL | Confidence | Notes |
|----------|-------|-------|--------|-----------|------------|-------|
| standard_test_irradiance | 1,000 | W/m² | Industry standard definition for solar array rating | — | High | Definition, not assumption |
| degradation_rate_annual | 0.010 | per year | GaAs triple-junction solar cell degradation in GEO radiation environment | [S13] Meng et al. 2015; [S14] Raya-Armenta et al. 2021; [S15] Anspaugh 1996 | High | **CORRECTED from 0.015.** Meng et al. reports ~0.9-1.0%/yr for 15-year GEO mission. Default aligned to cited source. Range: 0.008-0.020. At 1.0%/yr over 15 yr, EOL power = 86% of BOL. |
| power_bus_consumption | 10 | kW | Typical GEO satellite bus power (attitude control, ion thrusters, comms, thermal, computing) | [S16] Boeing 702MP / Airbus Eurostar specs | Medium | Range: 5-20 kW. Small relative to total (~0.5%) but included for completeness. Ion thrusters draw 2-5 kW during firing (periodic, not continuous). |

All other inputs from upstream: mass_solar_array and specific_power_array (Block 2), solar_irradiance_geo and sun_exposure_fraction (Block 1).

### Formulas

```
power_at_standard = mass_solar_array × specific_power_array / 1000 (W to kW)
    = 9,000 × 175 / 1000 = 1,575 kW

power_at_geo = power_at_standard × (solar_irradiance_geo / standard_test_irradiance)
    = 1,575 × (1,361 / 1,000) = 2,143.6 kW

power_gross = power_at_geo × sun_exposure_fraction
    = 2,143.6 × 0.99 = 2,122.1 kW

power_available_for_transmission = power_gross - power_bus_consumption
    = 2,122.1 - 10 = 2,112.1 kW

power_available_year_t = power_available_for_transmission × (1 - degradation_rate_annual) ^ (t - 1)
    Year 1:  2,112 kW
    Year 10: 1,831 kW (86.7% of BOL)
    Year 25: 1,440 kW (68.2% of BOL)
```

### Design Decisions
- **Specific power already incorporates cell efficiency:** No separate solar cell efficiency variable. Documented architecturally.
- **GEO irradiance scaling:** Array rated at 1,000 W/m²; GEO provides 1,361 W/m². Linear scaling applied (1.361x).
- **Bus power consumption included:** Small (~0.5%) but visible in the chain. Covers attitude control, ion thrusters, comms, thermal, computing.
- **Degradation = 1.5%/year:** Midpoint of 1-2% range for GaAs in GEO. Applied in Block 9 for lifetime energy calculation.

### Outputs → Downstream

| Output | Value (per satellite) | Value (10-sat fleet) | Feeds into |
|--------|----------------------|---------------------|------------|
| power_available_for_transmission (BOL) | 2,112 kW | 21,121 kW | Block 7 (transmission) |
| degradation_rate_annual | 0.015/yr | — | Block 9 (lifetime energy) |

---

## Block 7 — Transmission (Satellite to Earth)

Converting electrical power to laser light and transmitting it to the ground. Three sequential steps: laser conversion, space propagation, atmospheric transit. This is where ~67.5% of available power is lost.

### Variables

| Variable | Value | Units | Source | Source URL | Confidence | Notes |
|----------|-------|-------|--------|-----------|------------|-------|
| efficiency_laser | 0.50 | dimensionless | Modern semiconductor diode lasers at 900-1000 nm (Lumentum, Coherent/II-VI, nLIGHT) | [S18] Knigge et al. 2005 (73% WPE lab); [S19] Zhao et al. 2024 (56% DFB) | High | Mature commercial tech. Range: 0.45-0.55. Lab demos reach 73-76% WPE; our 50% is conservative for space-qualified commercial systems. |
| efficiency_space_propagation | 1.00 | dimensionless | EM radiation propagates through vacuum without absorption or scattering. Beam divergence is geometric (managed by optics sizing), not an energy loss if receiver captures full beam. | — | High | Physics. Range: 0.99-1.00. Value <1.0 would indicate beam overfilling receiver — a design failure, not a physics limit. Included to show it was considered. |
| efficiency_atmosphere | 0.65 | dimensionless | NIR atmospheric window at ~940 nm. Annual average for good US site (AZ/NV — low humidity, low aerosols, mix of clear and cloudy days). NASA OTPS 2024 discusses attenuation. | [S20] Thomas, JHU APL Technical Digest 2010; [S25] NASA OTPS 2024 | Medium | **Most geographically variable parameter.** Range: 0.40-0.80. 940 nm is in a water vapor absorption band. 65% is blended annual average for arid sites. Desert sites higher, humid/cloudy sites lower. |

### Formulas

```
power_laser_output = power_available_for_transmission × efficiency_laser
    = 2,112 × 0.50 = 1,056 kW

power_after_space_propagation = power_laser_output × efficiency_space_propagation
    = 1,056 × 1.00 = 1,056 kW

power_at_ground = power_after_space_propagation × efficiency_atmosphere
    = 1,056 × 0.65 = 686.4 kW
```

### Loss Breakdown

| Step | Input | Output | Loss | Loss % | Variable |
|------|-------|--------|------|--------|----------|
| Laser conversion | 2,112 kW | 1,056 kW | 1,056 kW | 50% | efficiency_laser |
| Space propagation | 1,056 kW | 1,056 kW | 0 kW | 0% | efficiency_space_propagation |
| Atmospheric transit | 1,056 kW | 686 kW | 370 kW | 35% | efficiency_atmosphere |
| **Block 7 total** | **2,112 kW** | **686 kW** | **1,426 kW** | **67.5%** | |

### Design Decisions
- **Space propagation included at 1.00:** Shows we considered the 35,786 km beam path and determined it is effectively lossless in vacuum with properly sized optics. Provides architecture for adjustment if beam divergence overfills receiver.
- **Atmospheric transmission = 0.65:** Annual average for good US site. Blends clear-sky (~80%) with cloud penalty. More sophisticated model would separate these but blended average is appropriate for TEA.
- **Cloud opacity noted:** Laser SBSP is NOT truly 24/7 — clouds block transmission. This partially undermines the "always-on" value proposition vs. microwave SBSP. Worth discussing in essay.

### Outputs → Downstream

| Output | Value (per satellite) | Value (10-sat fleet) | Feeds into |
|--------|----------------------|---------------------|------------|
| power_at_ground (BOL) | 686 kW | 6,864 kW | Block 8 (ground conversion) |

---

## Block 8 — Ground Conversion (Laser Light to Grid Electricity)

Final step in power chain. Laser light arrives at existing solar farm, is converted by standard silicon panels, then inverted to AC for the grid.

### Variables

| Variable | Value | Units | Source | Source URL | Confidence | Notes |
|----------|-------|-------|--------|-----------|------------|-------|
| efficiency_receiver | 0.30 | dimensionless | Standard silicon PV spectral response at 940 nm. Near silicon bandgap peak — better than broadband sunlight efficiency but not optimized. | [S21] Honsberg & Bowden, PVEducation | Medium | Range: 0.25-0.35. Based on known silicon physics. **FUTURE IMPROVEMENT: VMJ receiver cells at 50-65% efficiency are projected but NOT YET DEMONSTRATED at 940 nm. Note: Helmers et al. (2021) 68.9% was GaAs at 858 nm — GaAs bandgap cutoff ~873 nm means it cannot absorb 940 nm photons. Achieving 50-65% at 940 nm requires InGaAs or similar narrow-bandgap III-V receivers (future development). Model in TEA v2.** |
| efficiency_inverter | 0.97 | dimensionless | Commercial solar inverters (SMA, Enphase, SolarEdge) | [S23] Industry standard | High | Range: 0.96-0.98. Mature commercial tech. Additional 1-2% ground losses (wiring, transformer) not modeled separately. |

### Formulas

```
power_dc_from_receiver = power_at_ground × efficiency_receiver
    = 686.4 × 0.30 = 205.9 kW

power_to_grid = power_dc_from_receiver × efficiency_inverter
    = 205.9 × 0.97 = 199.7 kW
```

### Full Power Chain Summary (Blocks 6 → 7 → 8)

| Step | Power (kW) | Cumulative Eff. | Variable |
|------|-----------|-----------------|----------|
| Available for transmission | 2,112 | 100% | Block 6 output |
| After laser conversion | 1,056 | 50.0% | efficiency_laser = 0.50 |
| After space propagation | 1,056 | 50.0% | efficiency_space_propagation = 1.00 |
| After atmosphere | 686 | 32.5% | efficiency_atmosphere = 0.65 |
| After receiver conversion | 206 | 9.8% | efficiency_receiver = 0.30 |
| After inverter (to grid) | 200 | 9.5% | efficiency_inverter = 0.97 |

**System-level efficiency: 9.5%**
**Per satellite: ~200 kW to grid (BOL)**
**10-satellite fleet: ~2.0 MW to grid (BOL)**

### Design Decisions
- **Standard solar panels as receiver (v1):** Conservative assumption — truly existing infrastructure, no modifications. 30% efficiency at 940 nm.
- **VMJ receivers flagged for v2:** Silicon VMJ cells at 50-65% would increase delivered power by ~67% and reduce LCOE by ~40%. Almost certainly Overview's actual plan. Deferred to keep v1 model simple.
- **Inverter at 97%:** Standard commercial solar inverter. Uses existing farm grid interconnection.
- **Ground losses (wiring, transformer) not separately modeled:** 1-2% additional, negligible in context.

### Outputs → Downstream

| Output | Value (per satellite) | Value (10-sat fleet) | Feeds into |
|--------|----------------------|---------------------|------------|
| power_to_grid (BOL) | 200 kW | 1,997 kW | Block 9 (LCOE) |

---

## Block 9 — LCOE Calculation

Final aggregation block. Converts total lifetime costs and total lifetime energy delivered into a single $/MWh figure.

### Variables

| Variable | Value | Units | Source | Source URL | Confidence | Notes |
|----------|-------|-------|--------|-----------|------------|-------|
| satellite_lifetime | 15 | years | GEO comms satellite design life (Intelsat, SES, etc.) | [S12] Kurtin, Via Satellite 2013 | Medium | Range: 12-20. Limited by propellant for station-keeping and radiation degradation. Conservative — some GEO sats last 20+ years but we model design life, not best-case. |
| discount_rate | 0.10 | per year | Typical WACC for space ventures. Blended: high equity risk + project finance debt. | [S24] McKeown et al., Space Policy 2024 | Medium | Range: 0.08-0.15. Higher than terrestrial energy (0.05-0.08) due to technology risk. Lower than pure VC return expectations because this is project-level, not equity-level. |

All other inputs from upstream:
- total_capex = $1,335M (Block 4 — CORRECTED with $150M expendable FH)
- annual_opex_total = $11.7M/year (Block 5)
- power_to_grid = 200 kW per satellite, 1,997 kW fleet (Block 8)
- degradation_rate_annual = 0.015/year (Block 6)
- number_satellites = 10 (Block 1)

### Formulas

```
# Capital Recovery Factor (CRF) — annualizes CAPEX over lifetime at discount rate
crf = discount_rate × (1 + discount_rate)^satellite_lifetime / ((1 + discount_rate)^satellite_lifetime - 1)
    = 0.10 × (1.10)^15 / ((1.10)^15 - 1)
    = 0.10 × 4.177 / (4.177 - 1)
    = 0.4177 / 3.177
    = 0.1315

annualized_capex = total_capex × crf
    = $1,335M × 0.1315 = $175.6M/year

# Annualized OPEX (already annual, no conversion needed)
annualized_opex = annual_opex_total = $11.7M/year

# Total annualized cost
annualized_cost_total = annualized_capex + annualized_opex
    = $175.6M + $11.7M = $187.3M/year

# Annual energy to grid (degradation-adjusted average over lifetime)
avg_degradation_factor = (1/satellite_lifetime) × Σ_{t=1}^{satellite_lifetime} (1 - degradation_rate_annual)^(t-1)
    = (1/15) × [1.000 + 0.985 + 0.970 + 0.956 + 0.941 + 0.927 + 0.913 + 0.900
                 + 0.886 + 0.873 + 0.860 + 0.847 + 0.834 + 0.821 + 0.809]
    = (1/15) × 13.522
    = 0.9015

power_to_grid_avg = power_to_grid_fleet × avg_degradation_factor
    = 1,997 kW × 0.9015 = 1,800 kW

annual_energy_delivered = power_to_grid_avg × 8,760 hours/year
    = 1,800 kW × 8,760 = 15,770 MWh/year

# No additional capacity factor — sun_exposure_fraction (0.99) and atmospheric
# availability (0.65 annual average including cloud penalty) already captured upstream.
# 8,760 hours reflects satellite always generating; losses already embedded.

# LCOE
lcoe = annualized_cost_total / annual_energy_delivered
     = $187,300,000 / 15,770 MWh
     = $11,878/MWh
```

### Baseline Result

**LCOE = ~$11,880/MWh — roughly 216x the terrestrial benchmark ($55/MWh)**

### Cost Breakdown

| Component | Annualized Cost | % of LCOE | $/MWh |
|-----------|----------------|-----------|-------|
| CAPEX (annualized) | $175.6M/yr | 93.7% | $11,135 |
| OPEX | $11.7M/yr | 6.3% | $742 |
| **Total** | **$187.3M/yr** | **100%** | **$11,878** |

Within CAPEX:

| Component | Original Cost | % of CAPEX |
|-----------|--------------|-----------|
| Manufacturing | $585M | 44% |
| Launch | $750M | 56% |

### Sensitivity Highlights

| Scenario | LCOE | Multiple vs. Terrestrial |
|----------|------|--------------------------|
| **Baseline** | **$11,880** | **216x** |
| VMJ receivers (30% → 50%) | ~$7,130 | ~130x |
| Half manufacturing cost ($5k/kg) | ~$9,440 | ~172x |
| Starship optimistic launch ($25M/sat) | ~$8,690 | ~158x |
| Double system efficiency (19%) | ~$5,940 | ~108x |
| **All optimistic combined** | **~$2,500** | **~45x** |

**Key finding: even with optimistic assumptions across ALL levers simultaneously, SBSP via laser remains ~45x more expensive than terrestrial solar. The gap is structural — 9.5% system efficiency means roughly 10x the capital investment per watt compared to terrestrial.**

### The Temporal Bet Thesis

The 216x gap at today's parameters cannot be closed by any single improvement. SBSP is fundamentally a bet on the convergence of multiple secular trends over a 10-15+ year development horizon:

1. **Launch cost:** Starship/next-gen reusable vehicles could reduce $/kg to orbit by 5-20x. This is the most plausible forcing function — SpaceX has already demonstrated 100x launch cost reduction over two decades.
2. **Manufacturing cost:** Learning curve + mass production could reduce satellite cost by 2-5x. Starlink demonstrates the model (from $60k/kg bespoke to ~$4k/kg mass-produced).
3. **System efficiency:** VMJ receivers (30% → 50-65%), better lasers (50% → 60-70%), both are within known physics but require engineering development.
4. **Terrestrial LCOE ceiling:** If terrestrial solar faces grid integration costs, storage costs, or land constraints that push effective LCOE higher, the gap narrows from the other direction.

But the critical question is: **do these trends converge fast enough, and far enough, to close a 45-216x gap?** Even aggressive compound improvement across all four dimensions over 15 years may not reach parity. This frames Overview Energy's challenge: they must start today precisely because the development timeline is so long, but the bet is that the world they need to exist in (cheap launch, efficient receivers, high terrestrial costs) may never fully materialize.

### Design Decisions
- **15-year lifetime:** Conservative for GEO. Using design life, not optimistic extended life. Longer life improves LCOE (more years to amortize CAPEX) but degradation reduces later-year output.
- **10% discount rate:** Reflects space venture risk premium. Terrestrial energy uses 5-8%. Higher discount rate penalizes CAPEX-heavy projects — appropriate for space.
- **CRF annualization:** Standard engineering economics. More rigorous than simple CAPEX/lifetime because it accounts for time value of money.
- **Degradation-weighted average power:** Rather than BOL (overstates) or EOL (understates), average over lifetime. 1.5%/yr → 90.2% of BOL average.
- **8,760 hours × avg power:** All capacity factors already embedded upstream. No double-counting.

### Outputs

| Output | Value | Notes |
|--------|-------|-------|
| **lcoe_baseline** | **$11,878/MWh** | 216x terrestrial benchmark |
| lcoe_all_optimistic | ~$2,500/MWh | ~45x terrestrial — still far from parity |
| annualized_cost_total | $187.3M/year | 93.7% CAPEX, 6.3% OPEX |
| annual_energy_delivered | 15,770 MWh/year | Degradation-adjusted, 10-sat fleet |

---

## Source Log — Chicago 17th Edition Bibliography

All sources resolved. Organized by TEA block. Each entry includes: what it substantiates, the full Chicago citation, and the URL.

### Block 1 — System Settings

**[S1] GEO sun exposure fraction (0.99)**
NOAA Office of Satellite and Product Operations. "GOES Eclipse Schedule." Accessed April 19, 2026. https://www.ospo.noaa.gov/Operations/Spacecraft/eclipse.html.
*Substantiates:* Max 72-minute eclipse near equinox, 44-day seasons twice per year → ~99% annual sun exposure in GEO.

**[S2] Terrestrial LCOE benchmark ($60.5/MWh)**
Lazard. "Lazard's Levelized Cost of Energy Analysis — Version 17.0." June 2024. https://www.lazard.com/media/xemfey0k/lazards-lcoeplus-june-2024-_vf.pdf.
*Substantiates:* US utility-scale standalone solar $29–92/MWh. Arithmetic midpoint = $60.5/MWh. Solar+storage range $60–210/MWh (midpoint ~$135). **CORRECTED from $55 to $60.5.**

### Block 2 — Satellite Design

**[S3] Overview Energy concept (qualitative)**
De Chant, Tim. "Overview Energy Wants to Beam Energy from Space to Existing Solar Farms." *TechCrunch*, December 10, 2025. https://techcrunch.com/2025/12/10/overview-energy-wants-to-beam-energy-from-space-to-existing-solar-farms/.
*Substantiates:* NIR laser beaming architecture, go-to-market targeting existing solar farms. **NOTE:** Article describes concept qualitatively. Does NOT include numerical design specs (satellite mass, array fraction). Those are team assumptions informed by GEO comms analogues.

**[S4] Jupiter-3 mass reference (9,200 kg)**
Krebs, Gunter D. "Jupiter 3 (EchoStar 24)." Gunter's Space Page. Accessed April 19, 2026. https://space.skyrocket.de/doc_sdat/jupiter-3.htm.
*Substantiates:* Largest GEO commercial satellite at 9,200 kg — validates 10,000 kg as "~2x large GEO comms sat" per Overview's claim.

**[S5] ROSA/iROSA specific power (175 W/kg — aspirational)**
Redwire Space. "ROSA: Roll-Out Solar Array." Product Flysheet. June 2023. https://rdw.com/wp-content/uploads/2023/06/redwire-roll-out-solar-array-flysheet.pdf.
*Substantiates:* Current ROSA specific power is 71–124 W/kg across 6 configurations. Smaller configs (OPAL): 100–124 W/kg. Larger configs analogous to SBSP scale (SUNSTONE, PHENACITE): 71–98 W/kg. **NOTE:** Our 175 W/kg is aspirational next-gen — well above any current ROSA configuration. **CORRECTED from "100-120 W/kg" which only matched smallest config.**

### Block 3 — Launch Vehicle

**[S6] Falcon Heavy expendable pricing ($150M) & GTO capacity (26,700 kg)**
SpaceX. "Falcon Heavy." Accessed April 19, 2026. https://www.spacex.com/vehicles/falcon-heavy/.
Sheetz, Michael. "Elon Musk: SpaceX Falcon Heavy Costs $150 Million at Most." *CNBC*, February 12, 2018. https://www.cnbc.com/2018/02/12/elon-musk-spacex-falcon-heavy-costs-150-million-at-most.html.
*Substantiates:* $150M expendable config with 26,700 kg to GTO. $97M is reusable config (8,000 kg GTO only). Critical distinction — see Design Decision #9.

**[S7] New Glenn GTO capacity (13,000 kg)**
Blue Origin. "New Glenn." Accessed April 19, 2026. https://www.blueorigin.com/new-glenn.
*Substantiates:* 13,000 kg to GTO. First orbital flight January 16, 2025. No official pricing published; $60–90M range from industry estimates.

**[S8] Starship GTO capacity & pricing estimates**
SpaceX. "Starship." Accessed April 19, 2026. https://www.spacex.com/vehicles/starship/.
Voyager Technologies. "Form 10-K." SEC Filing, March 2026. Starlab launch services contract.
*Substantiates:* 21,000 kg GTO without refueling; ~100,000 kg with full orbital refueling. **CORRECTED:** Conservative pricing ~$90M (Voyager 10-K SEC filing — actual Starlab contract, not the previously cited $150M); optimistic ~$50M (mature rapid reusability); orbital refueling mission ~$300M (estimated, includes ~6 tanker flights). Highly uncertain — flagged as scenario analysis only.

### Block 4 — CAPEX

**[S9] Wright's Law (85% learning rate)**
Wright, Theodore Paul. "Factors Affecting the Cost of Airplanes." *Journal of the Aeronautical Sciences* 3, no. 4 (1936): 122–128.
*Substantiates:* Original formulation of the learning curve: 15% cost reduction per doubling of cumulative production. 85% learning rate is empirically validated for aerospace (F/A-18, F-22 production data).

**[S10] Wright's Law application & empirical evidence**
ARK Invest. "Wright's Law." Accessed April 19, 2026. https://www.ark-invest.com/wrights-law.
*Substantiates:* Learning curve dynamics across industries. Explains why unit cost declines predictably with cumulative production volume.

**[S11] Manufacturing cost per kg ($10,000)**
Estimated from industry data. Traditional GEO comms satellites: $50,000–60,000/kg. Starlink mass-production: ~$1,500/kg. SBSP power satellite (mostly commodity solar arrays + laser) estimated at $10,000/kg fully burdened — conservative for high-volume production, aggressive relative to traditional GEO. See Design Decision #10.

### Blocks 5–6 — OPEX & Energy Production

**[S12] GEO satellite design life (15 years)**
Kurtin, Owen D. "Satellite Life Extension: Reaching for the Holy Grail." *Via Satellite*, March 1, 2013. https://www.satellitetoday.com/uncategorized/2013/03/01/satellite-life-extension-reaching-for-the-holy-grail/.
*Substantiates:* Industry-standard 15-year GEO design life. Limited by station-keeping propellant depletion and radiation degradation of solar arrays/electronics. Some GEO satellites operate 20+ years but we model design life.

**[S13] GaAs triple-junction degradation in GEO (1.5%/yr)**
Meng, J. R., J. Feng, Q. Sun, Z. Q. Pan, and T. Y. Liu. "Degradation Model of the Orbiting Current for GaInP/GaAs/Ge Triple-Junction Solar Cells Used on Satellite." *Solar Energy* 122 (2015): 464–471. https://doi.org/10.1016/j.solener.2015.09.028.
*Substantiates:* ~13–15% total degradation over 15-year GEO mission (~0.9–1.0%/yr measured). **NOTE:** Our 1.5%/yr is slightly conservative vs. this data — provides safety margin for higher-power arrays with more thermal cycling stress.

**[S14] III-V radiation degradation review**
Raya-Armenta, José Maurilio, Najmeh Bazmohammadi, Juan C. Vasquez, and Josep M. Guerrero. "A Short Review of Radiation-Induced Degradation of III–V Photovoltaic Cells for Space Applications." *Solar Energy Materials and Solar Cells* 233 (2021): 111379. https://doi.org/10.1016/j.solmat.2021.111379.
*Substantiates:* Comprehensive review of proton/electron radiation damage mechanisms in GaInP/GaAs/Ge cells. Confirms degradation rates in line with Meng et al. 2015.

**[S15] GaAs radiation handbook (NASA/JPL)**
Anspaugh, B. E. *GaAs Solar Cell Radiation Handbook*. JPL Publication 96-9. Pasadena, CA: Jet Propulsion Laboratory, California Institute of Technology, 1996. https://ntrs.nasa.gov/citations/19970010878.
*Substantiates:* Foundational reference for GaAs solar cell radiation damage coefficients in space environments. Used by satellite manufacturers for end-of-life power calculations.

**[S16] Bus power consumption (10 kW)**
Based on Boeing 702MP (6–12 kW payload power) and Airbus Eurostar (up to 16 kW total bus). 10 kW represents typical large GEO bus housekeeping load including attitude control, ion thrusters, comms, thermal management, and computing.

**[S17] O&M cost fraction (2%/yr)**
Industry standard for GEO satellite annual operations and maintenance. Range: 1–3% of satellite value. Midpoint 2% covers operations center staffing, station-keeping management, beam pointing, health monitoring, and anomaly resolution.

### Block 7 — Transmission

**[S18] 940 nm laser wall-plug efficiency (50% commercial baseline)**
Knigge, Andrea, Götz Erbert, Johan Jonsson, Wolfgang Pittroff, Rüdiger Staske, Bernd Sumpf, Markus Weyers, and Günter Tränkle. "Passively Cooled 940 nm Laser Bars with 73% Wall-Plug Efficiency at 70 W and 25°C." *Electronics Letters* 41, no. 5 (2005): 250–251. https://digital-library.theiet.org/doi/10.1049/el%3A20058180.
*Substantiates:* Lab demonstrations of 940 nm diode lasers reaching 73% WPE (passively cooled) to 76% WPE (max recorded). Our 50% is conservative for commercial-grade space-qualified systems.

**[S19] 940 nm DFB laser (recent advances)**
Zhao, Fang, Cuiluan Wang, Zhenwu Liu, Wang Xing, Suping Liu, Lingni Zhu, and Xiaoyu Ma. "High-Power 940 nm DFB Laser Diode with Large Optical Cavity." *Optics Letters* 49, no. 17 (2024): 4799–4802. https://opg.optica.org/ol/abstract.cfm?uri=ol-49-17-4799.
*Substantiates:* Continued improvement in 940 nm laser technology. DFB architecture with 56% WPE demonstrates trajectory toward higher commercial efficiencies.

**[S20] Atmospheric transmission at 940 nm (65%)**
Thomas, Michael E. "Estimates of Near-Infrared Atmospheric Window Absorption." *Johns Hopkins APL Technical Digest* 28, no. 3 (2010): 264–271. https://secwww.jhuapl.edu/techdigest/content/techdigest/pdf/V28-N03/28-03-Thomas.pdf.
*Substantiates:* 940 nm falls within a water vapor absorption band (not a clean atmospheric window). 65% is a blended annual average for arid US sites (AZ/NV — low humidity, low aerosols). **Most geographically variable parameter.** Range: 40–80% depending on site humidity and cloud cover.

### Block 8 — Ground Conversion

**[S21] Silicon PV spectral response at 940 nm (30%)**
Honsberg, Christiana B., and Stuart G. Bowden. "Spectral Response." *Photovoltaics Education Website*. PVEducation.org, 2019. https://www.pveducation.org/pvcdrom/solar-cell-operation/spectral-response.
*Substantiates:* 940 nm is near Si bandgap edge (1.1 eV / 1127 nm). Standard Si PV achieves ~30% conversion efficiency under monochromatic 940 nm illumination — better than broadband sunlight but not optimized for this wavelength.

**[S22] VMJ / laser power converter (50–65% PROJECTED — not demonstrated at 940 nm)**
Helmers, Henning, Elisa Lopez, Oliver Höhn, David Lackner, Jan Schön, Martin Schauerte, Matthias Schachtner, Frank Dimroth, and Andreas W. Bett. "68.9% Efficient GaAs-Based Photonic Power Conversion Enabled by Photon Recycling and Optical Resonance." *Physica Status Solidi RRL* 15, no. 7 (2021): 2100113. https://doi.org/10.1002/pssr.202100113.
*Substantiates:* III-V photovoltaic laser power converters can achieve 68.9% efficiency in lab conditions via photon recycling. **CRITICAL CAVEAT: This result was GaAs at 858 nm. GaAs bandgap cutoff is ~873 nm (1.42 eV), meaning GaAs physically cannot absorb 940 nm photons. The Helmers result does NOT apply to Overview's wavelength.** Achieving 50–65% at 940 nm would require InGaAs or similar narrow-bandgap III-V receivers — a capability that has not yet been demonstrated at this efficiency level. The 50–65% target is projected, not demonstrated. Model in TEA v2.

**[S23] Inverter efficiency (97%)**
Industry standard for commercial utility-scale inverters (SMA Sunny Central, Enphase IQ8, SolarEdge). Range: 96–98%. Well-established mature technology. Manufacturer datasheets widely available.

### Block 9 — LCOE & Financial

**[S24] Discount rate / WACC (10%)**
McKeown, Ben, Jeff Coulton, Serkan Saydam, and Andrew G. Dempster. "What Is an Appropriate Investment Hurdle Rate for Commercial Space Resource Development Projects?" *Space Policy* 70 (November 2024): 101630. https://doi.org/10.1016/j.spacepol.2024.101630.
*Substantiates:* Space venture hurdle rates typically 10–15%. Our 10% represents project-level WACC (blended equity + debt), lower than pure VC equity return expectations but higher than terrestrial energy (5–8%) due to technology risk.

### General SBSP References

**[S25] NASA OTPS Space-Based Solar Power report**
Rodgers, Erica, Ellen Gertsen, Jordan Sotudeh, Carie Mullins, Amanda Hernandez, Hanh Nguyen Le, Phil Smith, and Nikolai Joseph. *Space-Based Solar Power*. Washington, DC: NASA Office of Technology, Policy, and Strategy, January 2024. https://www.nasa.gov/wp-content/uploads/2024/01/otps-sbsp-report-final-tagged-approved-1-8-24-tagged-v2.pdf.

**[S26] Aerospace Corporation SBSP investment analysis**
Vedda, James A., and Karen L. Jones. "Space-Based Solar Power: A Near-Term Investment Decision." The Aerospace Corporation Center for Space Policy and Strategy, October 6, 2020. https://aerospace.org/sites/default/files/2020-10/Vedda-Jones_SolarPower_20201006_0.pdf.

---

## Decisions Log

| # | Decision | Rationale |
|---|----------|-----------|
| 1 | US-only ground operations | Simplifying assumption. Other geographies discussed qualitatively. |
| 2 | Existing solar farms as ground receivers | Overview's stated go-to-market. Eliminates ground CAPEX from model. |
| 3 | Commercial-scale (10-25 sats) as TEA scope | Near enough to use current terrestrial LCOE benchmarks; far enough to test feasibility at scale. |
| 4 | Current state-of-art technology parameters | No future projections. Uses today's commercially available specs. |
| 5 | fraction_solar_array = 0.90 per Overview's claim | Use company's own stated spec rather than arbitrary conservative discount. |
| 6 | specific_power_array = 175 W/kg | Midpoint of current commercial range (150-200). |
| 7 | Solar cell efficiency embedded in specific power | Avoids double-counting. Documented as architectural note. |
| 8 | Mission-based launch costing | More accurate than abstract $/kg. Captures multi-satellite-per-launch economics. |
| 9 | Falcon Heavy as launch baseline | Only fully operational vehicle for 10,000 kg to GTO. |
| 10 | cost_manufacturing_per_kg = $10,000 | Conservative for power satellite (mostly commodity solar arrays + laser). Fully burdened. Weakest assumption — flagged for validation. |
| 11 | Ground infrastructure cost excluded | Existing solar farms used. Negligible modification cost relative to satellite costs. |
| 12 | Integration/test/insurance folded into mfg $/kg | Keeps model clean. $10k/kg is fully burdened. |
| 13 | One base case + sensitivity, not scenario matrix | Avoid combinatorial explosion. One LCOE number, sensitivity shows range. |
| 14 | 15-year satellite lifetime, 10% discount rate | Conservative GEO design life + space venture risk premium. Standard engineering economics (CRF annualization). |
| 15 | SBSP framed as temporal convergence bet | Not viable today (176x gap). Thesis is that launch cost, manufacturing, and efficiency trends must converge over 10-15+ years. Even all-optimistic scenarios yield ~40x gap. |
