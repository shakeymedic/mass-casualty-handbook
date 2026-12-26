# Fixes from the second-opinion review

26 December 2026. Works through `docs/perplexity-review-astra.md` (39 findings). There were no `perplexity-security-*.md` files in `docs/`.

| Outcome | Count | Findings |
|---|---:|---|
| Fixed | 16 | B01–B16 (B01 as the review's interim fix; see below) |
| Not real | 0 | None |
| Needs owner decision | 23 | C01–C23, all clinical content |

- **Clinical content is unchanged.** No dose, threshold, triage rule, guideline wording or answer key was edited.
- **Database security rules:** none exist in this project and none were changed, so nothing needs publishing separately.
- **Nothing was committed, pushed or deployed.** `index.html` is what Netlify serves, so the fixes go live only when the owner merges it.

## Final results

- **Build:** `python3 src/build.py` succeeded. Building twice gave an identical `index.html`.
- **Tests:** `node src/test.js` passed **404/404** on the final build (357 original checks and 47 new ones).
- **Before the fixes:** the original suite passed 357/357. With the new checks added and the site unfixed, 365/404 passed. All 39 failures were new checks, and every bug had at least one.
- **Dependencies:** the project has no lock file, so nothing was installed. The tests used the copy of Playwright and Chromium already on this machine.

## Bugs: all confirmed and fixed

Every bug was reproduced by an automated check that failed before the fix and passes after. Confidence that each fault was real, and that the tested behaviour is fixed, is **high** unless noted.

All fixes are in `src/template.html`, with the rebuilt `index.html`. B13 also changes one link entry in `src/learn_data.js`. All tests are in `src/test.js`, named by finding id.

| ID | Severity | What changed | Tests added |
|---|---|---|---|
| B01 | High | "All correct" no longer appears when actions outside the answer key are selected. They are listed as "Not assessed". Choices lock once marked. | All eight actions selected on all ten cards; choices lock, then unlock on a new card |
| B02 | High | A search that matches a rejected claim shows only the correction, in full, labelled "Correction to an error in the original report". | Seven searches, including `20 mg`; label, full text and link to the table row |
| B03 | Medium | Each casualty is scrolled into view between the clock and the answers. The clock now sits below the header at its real height, and narrow phones get a two-by-two answer grid. | Ten arrivals at each of 320 × 568, 360 × 640 and 568 × 320, checking what is actually visible |
| B04 | Medium | Skipped actions are shown as "not attempted" and left out of the score. | Skipped actions; an attempted wrong action is still marked |
| B05 | Medium | The drill clock runs only while an unanswered card is on screen. | Delayed entry, leaving and returning, hidden browser tab |
| B06 | Medium | The verdict uses this attempt's score. An earlier pass is kept and mentioned separately. | 8/8, then a 0/8 retry |
| B07 | Medium | A failed save shows a warning instead of "saved". | Storage blocked; write failure; reload after each |
| B08 | Medium | Resetting modules keeps timed runs. Timed runs have their own "Clear recent runs" button. | Reset with five saved runs; the new button |
| B09 | Medium | Filled debrief boxes print as full-length text. Blank ones stay as write-in boxes. | An 80-line answer, a long name, blank boxes |
| B10 | Medium | Tab stays inside the mobile menu and the page behind is inactive. Closing returns focus to the button used; choosing a page moves focus to its heading. | Menu and Search buttons, Tab, Shift+Tab, Escape, choosing a page |
| B11 | Medium | Back to the address without a hash restores the page first shown there. | Fresh start, remembered start page, Back and Forward |
| B12 | Low | Glossary results are found by term, and clear a filter that hides them. | Filter set before and after the first search |
| B13 | Low | The module 4 link opens the setup with MITT selected. A run in progress is left alone. | Both cases |
| B14 | Low | More decimals are shown near the boundary. Out-of-range figures are not compared, and a message says why. | 22 casualties with capacity 1; 51; a valid figure |
| B15 | Low | Answers after the time limit count as no decision. Runs with no decisions say so instead of showing 0.0 s. | Answer at 30.1 s; debrief, history and older saved runs |
| B16 | Low | Printed cards carry the rationale below the fold line, with the existing dose warning where relevant. The scenario label moved below the line. | All ten printed cards |

### Limits and side effects

- **B01 is not a full clinical key.** It stops false reassurance, but does not say whether an extra action is harmful. That needs the decision listed below.
- **B03 confidence:** high in Chromium phone emulation, medium on real phones, which were not tested.
- **B09 and B16:** also checked by eye in A4 PDFs from Chromium. Printers and other browsers were not tested.
- **B10 confidence:** high for the keyboard, medium for screen readers, which were not tested.
- **B11:** if the reader reloads on another page and then goes Back to the address without a hash, Home opens rather than the remembered page.
- **B16 makes existing rationale text more visible.** The printed SIM_08 and SIM_09 cards now include wording questioned in C01, C05, C08 and C13. Consider holding those two cards until it is reviewed.

## Clinical findings: owner decisions needed

I confirmed that the wording described in each finding is in the source (confidence **high**). I did not re-check the review's external guidelines, so I am not vouching for its clinical conclusions. A clinician should check the cited sources before any change.

### High

| ID | Confirmed in the source | Decision needed |
|---|---|---|
| C01 | SOP 6 lists a naloxone trial before atropine, and airway support after both. The quiz and SIM_09 pathway carry the same naloxone-first statement. | Whether to reorder care for a clear nerve-agent syndrome, and update the quiz and SIM_09 together |
| C02 | STEP 1 and 2 say to approach; no stop rule for a suspected hazard comes first. | Whether to add that rule before counting casualties |
| C03 | SOP 1 sends all arrivals through one triage point, with no contamination check. | Whether to add a hazard check and separate route |
| C04 | Dry decontamination has one exception (itchy, burning or painful skin). The nerve-agent section goes from undressing to washing. | Decontamination wording by hazard |
| C05 | COHb below 3% is taught as the oxygen endpoint, with severe defined as above 30%. | Whether to add symptom resolution and change the 30% wording |
| C06 | SOP 5 starts fluids above 20% TBSA at all ages, with a later note on lower local thresholds. | Which adult and paediatric burns pathways should lead |
| C07 | SOP 3 gives only the 1 g TXA example and fixed packs, with no paediatric branch or prior-dose check. | Paediatric branch and prior-dose check |
| C08 | Stridor and singed nasal hairs are in one "consider prophylactic intubation" list. | Whether to separate immediate from watchful airway signs, including in SIM_08 |
| C09 | The Tier 2 and glossary MITT summaries omit the rescue-breath exception. Other versions word or place it differently. | One agreed MITT description for all versions |
| C10 | "TST stops at step 1 for anyone walking" is stated without the in-extremis exception. | Whether to add the exception and an example |

### Medium

| ID | Confirmed in the source | Decision needed |
|---|---|---|
| C11 | MITT is worded "Aged under 2?", and the table says "Automatically P1" for both tools. | Whether to mirror the card's wording and explain the TST difference |
| C12 | The module 3 heart-rate question does not say whether the adult is walking. | Whether to amend the question and the huddle prompt |
| C13 | SIM_08 describes only face and neck burns but gives 25% TBSA, and "cannot speak" with V3. | New burn description or percentage, and a consistent GCS |
| C14 | SOP 6 says "There is no maximum dose"; elsewhere the text says none "is stated". Heart rate above 80 is the only rate endpoint given. | Dosing and endpoint wording, with poisons service and pharmacy review |
| C15 | Bilirubin is listed as falsely raised, most effects as lasting about 24 hours, and baseline bloods come before the dose. | Laboratory wording, and "do not delay treatment" |
| C16 | SOP 4 gives a cyanide antidote to "any smoke-exposed casualty" with the listed signs; other pages say "suspected smoke inhalation". | One agreed indication |
| C17 | The surge figure is labelled "regional guidance; no national source found". | Whether to cite the July 2026 NHS England document |
| C18 | The Oslo lesson reads as an instruction to restrict CT to suspected severe head injury. | Whether to reword it as what Oslo did |
| C21 | "Around 10% in infants for referral" sits beside the fluid thresholds. | Whether to separate discussion, referral and fluid thresholds |
| C22 | SOP 5 gives one 20-minute cooling rule, with no chemical-burn branch. | Whether to label it as thermal only and add a chemical route |
| C23 | SOP 3 goes from suspected haemorrhage to declaration without physiological prompts. | Whether to add local activation criteria |

### Low

| ID | Confirmed in the source | Decision needed |
|---|---|---|
| C19 | The Manchester injury text uses AIS ≥3 and notes that the abstract prints AIS >3. | Which threshold to quote |
| C20 | BRRT and BST are shown as WHO terms with no date, and there is no England-specific advice route. | Whether to update the terms and add that route |

### One further decision

- **Drill action key (from B01):** for each of the ten cards, a clinician needs to say which extra actions are acceptable, optional or inappropriate. Until then the drill reports them as "Not assessed".
