# Chemistry Lab — GitHub Pages release candidate v0.16

Create a public repository named `chemistry-lab` under `jkramer-cloud`. Upload the contents of this ZIP at the repository root (not the ZIP itself). In Settings → Pages, select Deploy from a branch, `main`, `/ (root)`, and Save. The expected URL is https://jkramer-cloud.github.io/chemistry-lab/. The site has a Back to PlayForge link to https://jkramer-cloud.github.io/.

All runtime content is embedded in index.html. The 17 JSON files are reviewable source data; the Markdown files document prior QA. No accounts or server required. The separate PlayForge update must go in the `jkramer-cloud.github.io` repository, not this one.

Release candidate: independent educator review, actual Chromebook storage, physical printing and comprehensive accessibility testing remain pending. Local progress is not secure assessment evidence. Export backups before changing browser origins.

---

# Chemistry Lab v0.16 — Final QA release candidate

Extract the ZIP and open `index.html` in a modern browser. All runtime content is embedded. JSON banks are included for teacher review. There are 13 laboratories, 5,578 practice exercises, 24 missions and four learning pathways. The compact interface and teacher tools from Phase 15 Refined are retained; no facility/shop/economy features. See `PHASE-16-QA.md` for specific test results and remaining checks. Back up previous progress via Settings → Export, then import if the browser does not share storage between file locations. No GitHub or PlayForge publishing has occurred.

## Prior build notes (historical)
# Chemistry Lab v0.15 — Interface and teacher tools

Open `index.html` in a browser. This cumulative standalone build is based on Phase 14, not the facility-upgrade prototype. All 13 labs, 5,578 practice exercises, four pathways and 24 mission scenarios remain available. No shop, upgrade economy, or new missions added.

## Changes
- Compact station selector and progress summary.
- Teacher tools: select lab, level, skill, guided/practice/mastery/challenge mode, mastery length or challenge duration.
- Local progress summary, skill-level CSV export and printable progress/session reports.
- Retains original save key and existing JSON import/export.

Reports describe local self-reported practice, not secure grades or class-wide monitoring. Print names can be added on paper; the app does not collect student names. All prior question/data files are unchanged.

## Testing
Chromium in-memory tests with simulated storage passed all 13 navigation and mastery launch controls, CSV download, print flow with a stub, mission/pathway entry, and no observed JavaScript errors. Actual Chromebook storage, physical printing, exhaustive historical regression and independent curriculum review remain untested.

## Previous development notes
# Chemistry Lab — Phase 11 / v0.11

Cumulative standalone browser application. Extract the ZIP and open `index.html`; all runtime content is embedded. No network connection or sign-in is needed for gameplay. JSON banks are included for teacher review, not runtime dependencies. Keep the original save export before upgrading. Browser data is local to its origin/profile and may not carry across folders or devices; use Settings → Export/Import.

## Phase 6: Chemical Reaction Lab

348 new tasks using 96 selected reaction equations from the previous bank plus observation scenarios. There are 2,381 cumulative exercises (not all unique reaction equations). Skills:
- Reactants and products: 96
- Reaction patterns: 84
- Reaction families: 67
- Product prediction: 62
- Observable evidence: 27
- Chemical or physical: 12

Explore, Guided, Practice, Reaction Run, Mastery. Sort chemical species into reactants/products, classify patterns or families, type missing product formulas, and evaluate chemical versus physical changes. Choice ordering is shuffled; recent tasks are avoided where possible. Shared XP, three achievements, per-skill progress and challenge records.

Classification uses the introductory pattern or family named by each prompt; categories can overlap. Product tasks are restricted to selected reaction scenarios with stipulated outcomes/conditions. The lab does not predict arbitrary reactions or simulate real conditions, molecular mechanisms, or laboratory procedures. It is not a guide to mixing chemicals. No separate oxidation-state/redox assessment or general activity/solubility predictor yet.

Reference: OpenStax Chemistry 2e, section 4.2, https://openstax.org/books/chemistry-2e/pages/4-2-classifying-chemical-reactions

## Checks performed

- All 96 reused source equations checked for atom conservation using the existing parsed atom inventories.
- All 348 task IDs and prompt/equation/skill combinations distinct; choice keys and missing-product placeholders structurally validated.
- Chromium in-memory page test: sampled every new skill; exercised all five modes, completed ten-item mastery, ran and ended a challenge, switched between all six stations, checked shared progress report and save validation/migration; no page errors observed.
- Six previous JSON bank files byte-for-byte unchanged.
- Physical Chromebook, persistent device storage, full regression and independent chemistry educator review are not completed. In-memory browser test is not a guarantee of storage persistence. No GitHub or PlayForge publishing was performed. The previous Back to PlayForge link is preserved.

## Next

Phase 7: molar mass and mole conversions; Phase 8: stoichiometry and advanced chemistry.

## Phase 7 / v0.7 — Molar Mass & Mole Lab

This cumulative build adds 604 distinct calculation tasks: 124 molar masses and 80 each of six conversion directions (grams↔moles, moles↔particles, grams↔particles). Total across phases 1–7: 2,985. The 118-element reference includes 84 rounded standard atomic weights; unavailable standard weights are marked with a dash. Values are representative classroom approximations, not isotope-specific masses or uncertainty data. Reference: https://ciaaw.org/abridged-atomic-weights.htm and https://openstax.org/books/chemistry-2e/pages/3-1-formula-mass-and-the-mole-concept. The Avogadro constant is exactly 6.02214076e23 mol^-1. Numerical response tolerance is 0.5%, not strict significant-figure grading. Particle conversion questions specify atoms, molecules, or formula units. The virtual scale is a calculation visualization, not a physical experiment. Mastery and Mass Run retain the atomic mass reference but hide the conversion map and hints. No network needed for gameplay; external reference links are optional. Existing JSON banks are unchanged. Open index.html directly; no server required. Previous progress uses the same storage key with a new mole field and validation. Browser tests used in-memory HTML and simulated localStorage because browser policy blocked navigation; real Chromebook storage, exhaustive prior-lab regression, and independent educator review remain pending.

## Phase 8 / v0.8 — Stoichiometry Lab

504 new distinct prompts across 12 skills, for 3,489 cumulative practice exercises (not unique reactions). Twelve existing balanced equations are used in symbolic reaction models. Explore includes adjustable starting amounts and reaction progress, remaining reactants, product quantities, limiting reactant and total mass. Guided, Practice, Yield Run and Mastery reuse the established session framework. Includes shared XP, three achievements, recent-task avoidance, per-skill progress, records, export/import compatibility, and the existing atomic mass reference. Formula responses are case-sensitive; numerical responses accept decimal/E notation and 0.5% tolerance. Mastery retains atomic masses but hides hints and conversion guide.

Skill counts: 48 each for mole ratios, mass to mass, limiting reactant, excess remaining, theoretical yield, percent yield, actual yield, conservation of mass, limiting product moles; 24 each for molarity, solution moles and dilution.

QA: all 504 keys independently recalculated from displayed prompts; 12 reaction models checked for elemental and mass conservation; all nine earlier JSON files checked byte-for-byte against Phase 7. Chromium in-memory tests sampled all 12 skills and all five modes, checked reaction progress, challenge and mastery reports, all eight navigation tabs, progress report, and validation/migration of serialized save data. No runtime errors observed in these tests. Physical Chromebook, actual persistent local-file storage, exhaustive previous lab regression and independent educator review remain pending.

This is idealized single-reaction arithmetic, not a real reaction simulator, experimental protocol, rate prediction or feasibility model. Solution questions assume specified final volume and no solute loss during dilution. Strict significant-figure grading, pH, thermochemistry, gases, equilibrium and kinetics are deferred. No GitHub or PlayForge changes made.

References: https://openstax.org/books/chemistry-2e/pages/4-3-reaction-stoichiometry ; https://openstax.org/books/chemistry-2e/pages/4-4-reaction-yields ; https://openstax.org/books/chemistry-2e/pages/3-3-molarity


## Phase 9 / v0.9 — Acids, Bases & pH

Adds station 09 and 344 distinct questions (3,833 cumulative tasks). The eight skills are pH classification (29), pH and pOH (27), pH from hydronium (27), pH from hydroxide (27), ion concentrations (54), strong acid and base pH (40), neutralization volume (20), and titration pH (120). The pH meter explores 0–14 and shows both ion concentrations; the HCl/NaOH titration workbench plots pH against virtual added volume and displays the equivalence point. All simulations are idealized at 25 °C, with concentration approximating activity, additive volumes, complete strong-electrolyte dissociation and water autoionization. Indicator colors are illustrative. The model is not an experimental procedure. Weak acids, buffers, activity corrections, and temperature-dependent equilibria are excluded.

Use the complete index.html offline. The JSON bank is a teacher-reviewable copy embedded in the HTML. Existing browser save key remains unchanged; when upgrading from a file-based installation, export progress from the earlier version and import into the new version if the browser does not share file storage. No GitHub changes.

Answer acceptance: pH and pOH within ±0.015 units; concentrations and volumes within 0.5% relative error. Classification is case-insensitive. No significant-figure scoring.

Verification: 344 independently recomputed answer keys, including numerical bisection of the strong acid/base charge balance; all eight skill types sampled in Chromium; Explore, Guided, Practice, Challenge and Mastery tested; initial/equivalence/post-equivalence states checked; nine-station navigation and serialized save validation/migration tested; all prior JSON files byte-identical. Browser tests used an in-memory document with simulated localStorage. Physical Chromebook and actual persistent storage tests, complete prior-station gameplay regression and independent chemistry educator review remain pending.

References: [OpenStax Chemistry 2e: pH and pOH](https://openstax.org/books/chemistry-2e/pages/14-2-ph-and-poh); [Acid–base titrations](https://openstax.org/books/chemistry-2e/pages/14-7-acid-base-titrations).


## Phase 10 / v0.10 — Gas Laws Lab

504 new tasks, 4,337 cumulative practice exercises across ten laboratories. Eleven skill categories: Kelvin conversion (56), Boyle law (48), Charles law (48), pressure-temperature law (48), Avogadro law (48), combined gas law (48), ideal gas pressure (48), ideal gas volume (48), ideal gas amount (48), ideal gas temperature (48), particle theory (16).

Explore five settings: free piston, Boyle, Charles, Gay-Lussac/Amontons, and Avogadro. Fixed variables are disabled and derived quantities update automatically from PV = nRT using R = 0.082057 L atm/(mol K). Live absolute-pressure gauge, schematic particle motion (disabled with reduced animation preference), graph, and numeric readouts. The simulator is idealized and does not model molecular dynamics, actual equipment, phase changes or nonideal gases.

Guided, Practice, Pressure Run, Mastery, shared XP, per-skill tracking and three achievements. Numerical answer tolerance 0.5% relative (minimum 0.01 °C for Celsius); negative Celsius and E notation supported. Mastery hides conversion guidance. The stated R remains available. No strict significant-figure grading.

QA: all 488 numeric keys checked against invariant equations, 16 conceptual keys reviewed. Chromium in-memory tests passed for five simulator settings, all eleven skills, all five modes, challenge and mastery reports, ten-lab navigation and serialized save validation/migration. Twelve prior JSON files were byte-identical. The browser test used simulated storage; real Chromebook and persistent storage tests, exhaustive previous-lab regression and independent chemistry educator review remain pending.

References: [OpenStax Chemistry 2e gas laws](https://openstax.org/books/chemistry-2e/pages/9-2-relating-pressure-volume-amount-and-temperature-the-ideal-gas-law); [kinetic molecular theory](https://openstax.org/books/chemistry-2e/pages/9-5-the-kinetic-molecular-theory).

Remaining planned stations: thermochemistry, kinetics and equilibrium, electrochemistry, followed by final review/refinement. No GitHub or PlayForge changes.


## Phase 11 / v0.11 — Thermochemistry Lab

416 new distinct exercises; 4,753 cumulative practice tasks across 11 laboratories. Ten numerical skills have 40 tasks each: heat transfer, specific heat, temperature change, sample mass, thermal equilibrium, calorimetry, reaction enthalpy, Hess law, phase change heat and multistep heating. Energy concepts includes 16 additional tasks.

Three exploration models: insulated metal–water calorimeter with signed heat and energy balance; water heating/cooling curve with phase transitions at 1 atm; carbon oxidation Hess cycle with adjustable amount and reversible direction. Calorimeter progress is illustrative, not a time simulation; constant specific heats and ideal insulation are assumed. Phase change constants are rounded classroom approximations. Hess cycle uses supplied representative reaction enthalpies, not an experimental procedure.

Five modes: Explore, Guided, Practice, Heat Run, Mastery. Shared XP, recent-task avoidance, per-skill progress, challenge records and three achievements (Thermal Explorer, Calorimetry Specialist, Hess Law Engineer). Signed decimal and scientific E notation accepted; numeric tolerance 0.5% relative with 0.000001 absolute floor. No strict significant-figure grading.

QA: all 400 numerical keys recalculated from input metadata; 16 conceptual keys checked against stated concepts. Chromium in-memory test passed all three workbenches, samples from all 11 skills, five modes, challenge/mastery reports, all 11 station tabs, and validation of serialized save data including a valid record without the new module. No page errors observed. All 13 previous JSON files are byte-identical to the Phase 10 directory. Physical Chromebook tests, persistent real-device storage, exhaustive regression and independent educator review remain pending.

References: [OpenStax Chemistry 2e calorimetry](https://openstax.org/books/chemistry-2e/pages/5-2-calorimetry), [enthalpy](https://openstax.org/books/chemistry-2e/pages/5-3-enthalpy), [phase transitions](https://openstax.org/books/chemistry-2e/pages/10-3-phase-transitions).

Remaining: Phase 12 kinetics & equilibrium; Phase 13 electrochemistry; final refinement and testing. No GitHub or PlayForge changes.


## Phase 12 — Kinetics & Equilibrium (v0.12)

Cumulative standalone release. Open `index.html` in a browser; no installation or account required. Earlier JSON banks unchanged. New `kinetics-equilibrium-bank.json` is a teacher-reviewable copy of the embedded bank.

446 new distinct exercises (5,199 cumulative).

- Average reaction rate: 40
- Stoichiometric rates: 40
- Rate laws: 40
- Reaction order: 40
- First order decay: 40
- Half life: 40
- Activation energy: 40
- Equilibrium constant: 40
- Reaction quotient: 40
- Equilibrium direction: 24
- Equilibrium composition: 40
- Rate factors: 8
- Le Chatelier principle: 14

Three exploration workbenches: symbolic collision chamber (illustrative surface-limited Arrhenius model), schematic activation energy profiles, analytic reversible first-order A ⇌ B concentration/time model. The catalyst speeds both directions equally in the reversible model, leaving K unchanged. No real chemical experimentation. Guided, practice, Rate Run and mastery modes use the existing scoring, progress, settings, export/import framework. Numeric tolerance ±0.5% (minimum 1e-9), exact reaction order.

Validation: 400 numerical keys independently recalculated with Decimal, 24 direction keys checked, 22 conceptual prompts reviewed. Chromium in-memory testing: all 13 skill categories sampled, three workbenches, five modes, navigation through 12 labs, serialized save validation. Actual persistent device storage and Chromebook operation not tested; prior modules not exhaustively retested. Independent educator review pending.

References: OpenStax Chemistry 2e chapters 12 and 13. No GitHub or PlayForge changes.

## Phase 13 — Electrochemistry (v0.13)

379 new exercises, 5578 cumulative practice tasks. Three virtual experiments: standard-state galvanic cell builder, ideal electrolysis, oxidation number decoder. Five modes and shared progress.

- Oxidation numbers: 32
- Cell voltage: 21
- Electrode roles: 21
- Redox agents: 42
- Electron transfer: 21
- Redox balancing: 42
- Reaction direction: 21
- Half reaction balancing: 37
- Electrolysis mass: 72
- Electrical charge: 36
- Faraday conversions: 20
- Cell concepts: 14

Sources: OpenStax Chemistry 2e sections 17.2, 17.3, 17.7. Classroom-rounded reduction potentials, 25 °C, no actual cell current or kinetics; ideal electrolysis assumes 100% current efficiency and sufficient ions. No physical experiment instructions. Numerical tolerance 0.5%, integers exact. Chromebook and independent educator review pending. No GitHub or PlayForge changes.

## Phase 14 — Research pathways and missions
Four suggested pathways, 35 practice goals, eight interactive missions with three scenarios each (24 total). First success per scenario grants 75 XP and a patch; replay is free and does not grant duplicate XP. Daily selection rotates through the same 24 scenarios by local calendar date. No grade locks or mandatory timers. Existing 5,578 practice exercises unchanged. Browser tests used in-memory HTML and simulated storage; all 24 mission solutions, repeat reward prevention, all 35 pathway launches, save validation and migration passed. Daily selector added after initial testing; see test notes. Independent educator review, physical Chromebook testing and exhaustive regression remain pending. No repository or PlayForge changes.
