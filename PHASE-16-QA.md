# Chemistry Lab v0.16 — Final quality assurance

Release candidate, December 6, 2026. Baseline: **Phase 15 Refined**, not the discarded research facility prototype. No new learning systems or questions added. No GitHub or PlayForge changes.

## Corrections
- Fixed Formula and Periodic Table completed-session printing: the reports now include content from their result-body elements.
- Teacher report total is calculated from the active question banks instead of a fixed denominator.
- Corrected stale browser-tab title and updated version labels.

## Data audit
All 5,578 exercise IDs are globally unique. All 13 embedded question banks exactly match their teacher-readable JSON copies. All 17 JSON data files are byte-for-byte unchanged from the refined Phase 15 baseline. No conflicting keys found for identical prompt/formula/skill combinations. This is not a claim that all tasks are pedagogically unique; variants and cross-skill repetition are intentional.

| Question bank | Recalculated or reference cross-checked | Conceptual structure only | Total |
|---|---:|---:|---:|
| reaction-bank | 139 | 0 | 139 |
| formula-bank | 680 | 0 | 680 |
| periodic-question-bank | 778 | 0 | 778 |
| construction-bank | 209 | 0 | 209 |
| bonding-bank | 179 | 48 | 227 |
| reaction-analysis-bank | 158 | 190 | 348 |
| mole-bank | 604 | 0 | 604 |
| stoichiometry-bank | 504 | 0 | 504 |
| acid-base-bank | 344 | 0 | 344 |
| gas-law-bank | 488 | 16 | 504 |
| thermochemistry-bank | 400 | 16 | 416 |
| kinetics-equilibrium-bank | 424 | 22 | 446 |
| electrochemistry-bank | 365 | 14 | 379 |
| **Total** | **5,272** | **306** | **5,578** |

Checks included independent recursive formula parsing, atom counts, minimum positive integer reaction ratios and matrix rank, periodic-table reference matching, particle inventories, charge and Lewis electron accounting, reaction side and missing-product matching, molar mass and mole conversion calculations, prompt-derived stoichiometry, acid–base calculations, gas laws, thermochemistry, kinetics and equilibrium, electrochemical calculations and half-reaction conservation. All 12 stoichiometry models conserve mass using the classroom reference. Cross-checks rely on the supplied reference data and problem metadata where appropriate; they are not independent verification of every scientific fact or wording. The 306 conceptual questions received structural/choice-key checks, not a comprehensive chemistry educator review.

## Integrated Chromium regression testing
- 114 skill-category samples accepted through their actual answer controls across all 13 labs.
- 13 completed five-question mastery sessions and 13 completed untimed challenge sessions; practice and guided modes exercised in each lab.
- 13 session print-report flows verified with stubbed printing, including repaired Formula and Periodic reports.
- All 13 teacher mastery launch controls, CSV file download, teacher progress print flow.
- All 24 science missions reached their target and awarded the correct first-completion XP; repeated claims did not award extra XP.
- All 35 pathway launch controls across four pathways selected the intended lab, level and skill.
- Serialized state validation, older-save defaults, actual JSON backup download and import using simulated storage, malformed import rejection and simulated storage quota error warning.
- Wrong but proportional equation coefficients rejected, correct retry accepted.
- Reduced-motion setting toggled and applied; reaction interface checked for horizontal overflow at 1366×768, 1024×768 and 390×844.
- No external network requests or JavaScript errors observed during the offline integrated regression run. No exhaustive testing of every simulation setting or every browser.

Testing used a headless Chromium in-memory document because browser policy blocked direct file and web navigation. A test-only hook exposed current questions inside eight module closures for the integrated regression; no test hooks are shipped. Mission and final backup tests used the uninstrumented application. LocalStorage was simulated; actual persistent browser storage, cross-device backups, real printing, physical Chromebook testing, full accessibility/performance audits and independent educator curriculum review remain outstanding. No formal standards alignment or secure student assessment is claimed. The application models idealized science, not experimental procedures.

## Teacher smoke test before classroom use
1. Extract the archive and open index.html on a school Chromebook. Confirm the initial screen loads and switch laboratories.
2. Solve one practice exercise, close/reopen the page, and verify that the progress persists. Export a backup and verify import on another test profile if desired.
3. Complete one mastery session, check the report, and download CSV. Try printing or Save as PDF.
4. Review the intended assigned content and its answer explanations before assigning students. Check the Back to PlayForge link against the intended deployment site.

The current build is an offline-capable release candidate for teacher pilot testing, not a certification that every classroom environment or question has been independently validated.
