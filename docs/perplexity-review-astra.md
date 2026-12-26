# EM Evidence | Mass Casualty Handbook review

| Type | Critical | High | Medium | Low | Total |
|---|---:|---:|---:|---:|---:|
| Clinical | 0 | 10 | 11 | 2 | 23 |
| Bug | 0 | 2 | 9 | 5 | 16 |
| **Total** | **0** | **12** | **20** | **7** | **39** |

26 December 2026 · Local revision `65cabed` · UK emergency medicine education, principally NHS England. **Hold the affected teaching and answer keys for clinical review**, particularly C01–C07 and B01–B02. No app changes were made.

Severity reflects the potential effect on learning or use, not a claim of observed patient harm. High confidence means a directly reproduced result or explicit source text; medium means the text or behaviour was checked but the implication depends on context. File references are to the editable sources, not duplicate lines in the generated file.

## What I tested

- **Existing suite:** `node src/test.js` exited 0, **357/357 passed**, with non-file requests blocked. Repeating the three substitutions in `src/build.py:4–9` in memory reproduced `index.html` byte for byte. No rebuild was written.
- **Additional checks:** Offline Playwright Chromium against the local file, including touch viewports of 320 × 568, 360 × 640 and 568 × 320 CSS pixels, keyboard focus, browser history, blocked storage, simulated time and A4 print output. All 20 top-level sections opened without whole-page horizontal overflow in the 320 px sweep. This does not show that all controls or content were visible.
- **Scoring and calculations:** Reviewed the eight modules (64 questions), both trainer trees, ten drill cards, surge, printables and their source data. All 20 stored trainer paths reached the category in the corresponding answer key. The GCS sums and NISS ≥ ISS checks passed for all ten records. These are consistency tests, not independent clinical validation.
- **Planning model:** Recalculated the 11 numerical outputs across 270 combinations: five incident types, 10/153/400 casualties, 1/2/6 receiving centres, both older-adult settings and 0/28.8/80% children. All matched the implemented assumptions. At defaults: 138 arrivals, 95 self-presenters, 21 P1, 6.8 P1 per centre per hour, 21 operations, 24 critical care admissions, 44 children; 210 units each of red cells and plasma, 42 cryoprecipitate pools and 21 platelet pools. These are teaching estimates, not validated stock requirements.

## Clinical findings

### C01. A naloxone-first sequence can delay treatment of a clear nerve-agent syndrome

**Clinical · High · Confidence: high** | `src/template.html:1375–1389,1842`; `src/learn_data.js:325–328,341–342`; `src/suite_data.js:218,411–427`.

SOP 6 puts decontamination, notifications and a naloxone trial before atropine and leaves ventilation until the end. SIM_09 has profuse secretions, RR 8, HR 42 and systolic BP 80. The [2018 suspected Novichok briefing, treatment section](https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/738497/ED_briefing_note_nerve_agents.pdf) explains the historic wording, but [UKHSA, Nerve agents, pp. 21–22](https://assets.publishing.service.gov.uk/media/670fd675e84ae1fd8592f503/Nerve_Agents_UKHSA_IM_.pdf) calls for airway support and immediate oxygen, atropine and pralidoxime with these features. [RCUK 2025, toxic agents](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/special-circumstances-guidelines) also prioritises responder safety and prompt antidotes in poisoning-related arrest.

**Fix:** Put protected airway and ventilatory support, suction as needed and urgent antidote treatment together. Run notifications and appropriate decontamination in parallel where safe. Keep opioid toxicity in the differential without making response to naloxone a prerequisite for treating overt cholinergic toxicity. Change the quiz and SIM_09 debrief together.

### C02. Casualty count can be read as permission to approach a hazardous scene

**Clinical · High · Confidence: high** | `src/template.html:1489–1498,1507–1513`; `src/learn_data.js:317–322,335–336,538`.

The flowchart sends one or two unexplained collapses back to standard or cautious approach. It lacks the overriding instruction for suspected contamination. [JESIP Initial Operational Response v2.0, December 2026, “Recognise, assess, react” and “Identification of a CBRN incident”](https://www.jesip.org.uk/wp-content/uploads/2026/12/JESIP-IOR-Brochure-2.0-December-2026-6-Final.pdf) says unprotected responders observing incapacitated casualties and suspecting a hazardous substance must not proceed closer. A third casualty is not required.

**Fix:** Put that stop rule before counting casualties. Teach recognition, risk assessment, reporting and remote instructions to people able to self-evacuate. Retain STEP 1-2-3 Plus as an explicitly historical prompt, not the sole decision rule.

### C03. One front door for every arrival omits the contamination exception

**Clinical · High · Confidence: high** | `src/template.html:1270–1276,1375–1377`; `src/learn_data.js:234,561`.

SOP 1 explicitly funnels all ambulance arrivals and self-presenters to the same point, including before declaration. SOP 6 mentions isolation but SOP 1 has no diversion step for contamination of any kind. [NHS England, management of self-presenters, §§2.4 and 4.1–4.4](https://www.england.nhs.uk/long-read/the-management-of-self-presenters-from-incidents-involving-hazardous-materials-or-chemical-biological-radiological-nuclear-cbrn-substances/) separates contaminated reception and decontamination from access for unaffected patients.

**Fix:** Add a hazard check before shared reception, with a branch to the trust’s protected isolation, escalation, urgent care and decontamination route. Test it in the tabletop exercise with a self-presenter arriving before any warning.

### C04. Decontamination advice selects the wrong method in both directions

**Clinical · High · Confidence: high** | `src/template.html:1376,1496–1502,1843`; `src/learn_data.js:322–325,337–340,532`; `src/suite_data.js:211`.

The hospital nerve-agent pathway goes straight from removing clothes to washing when time allows. [UKHSA, pp. 21–22](https://assets.publishing.service.gov.uk/media/670fd675e84ae1fd8592f503/Nerve_Agents_UKHSA_IM_.pdf) specifies gentle dry decontamination first unless corrosive exposure is suspected. Conversely, the general CBRN rule and quiz make itch, burning or pain the only exceptions to dry treatment. [JESIP IOR v2.0, “Improvised decontamination”](https://www.jesip.org.uk/wp-content/uploads/2026/12/JESIP-IOR-Brochure-2.0-December-2026-6-Final.pdf) and [NHS England §§5.1–5.2](https://www.england.nhs.uk/long-read/the-management-of-self-presenters-from-incidents-involving-hazardous-materials-or-chemical-biological-radiological-nuclear-cbrn-substances/) also distinguish caustic chemicals and biological or radiological material.

**Fix:** Separate the general hazard decision from the nerve-agent example. Show when to disrobe, contain clothing, blot gently or use wet decontamination, subject to agent-specific advice. Do not wait for painful skin if the hazard already indicates wet treatment.

### C05. Carbon monoxide teaching stops oxygen on a laboratory result alone

**Clinical · High · Confidence: high** | `src/template.html:1337–1338,1823–1825`; `src/learn_data.js:365–366,381–382,513`; `src/suite_data.js:202–203,403`.

The answer key makes COHb below 3% the endpoint, even if the patient remains symptomatic. Its own [FPHC/BBA consensus, “Breathing”, p. 9](https://fphc.rcsed.ac.uk/media/2957/2020-09-20-burns-consensus.pdf) requires normalisation **and resolution of presenting symptoms**. [UKHSA, Carbon monoxide, pp. 12–13](https://assets.publishing.service.gov.uk/media/628ba5ba8fa8f5561d40d588/UKHSA-incident-management-carbon-monoxide.pdf) gives 1–2% as normal and **30% or more** as severe exposure, not strictly above 30%; lower levels do not exclude significant poisoning.

**Fix:** Teach immediate high-concentration oxygen on suspicion regardless of SpO2, urgent blood COHb and clinical reassessment. Do not teach any one COHb value as a stand-alone stopping rule. Distinguish the two sources and include an exactly-30% case and a symptomatic patient with a falling level.

### C06. The hospital burns SOP starts with a pre-hospital fluid rule

**Clinical · High · Confidence: high** | `src/template.html:1264–1265,1355–1363,1829–1830`; `src/suite_data.js:204`; `src/learn_data.js:370,387–388`.

The first actionable ED instruction is above 20% TBSA in both age groups, using 0.9% saline for children if available. The later local caveat does not resolve what to do with a child at 12% or an adult at 18%. These thresholds, three broad bands and fluid choice come from a [pre-hospital consensus, “Circulation”, “Burn severity” and paediatrics](https://fphc.rcsed.ac.uk/media/2957/2020-09-20-burns-consensus.pdf). In contrast, the January 2026 Northern Burn Care Network guides use [above 15% in adults, p. 16](https://www.northern-burncare-network.nhs.uk/ext/d/75668) and [above 10% in children, “Fluid resuscitation”](https://www.northern-burncare-network.nhs.uk/ext/d/75669), with additional paediatric maintenance. [NHS England, SO/4A, “Management of burn shock”](https://www.england.nhs.uk/wp-content/uploads/2018/12/B0128-clinical-guidelines-for-use-in-a-major-incident-v2-2020.pdf) favours a crystalloid such as Hartmann’s over normal saline.

**Fix:** Lead the ED SOP with the receiving network’s adult and paediatric pathways, not a universal replacement threshold. Record actual percentage and depth excluding simple erythema, time of injury, weight, prior fluids and monitoring. Distinguish replacement from maintenance. Keep the correctly attributed pre-hospital quiz separate.

### C07. The all-age haemorrhage SOP has only a fixed-dose example

**Clinical · High · Confidence: high** | `src/template.html:1312–1326`; `src/suite_data.js:188,490`; `src/learn_data.js:242,373`.

The only worked example is 1 g TXA over 10 minutes and fixed adult-sized blood packs. There is no paediatric branch or check for a pre-hospital dose. The [London Code Red sheet, final TXA instructions](https://www.c4ts.qmul.ac.uk/downloads/code-red-algorithm2018.pdf) explicitly checks whether HEMS already gave the bolus. [RCUK 2025, paediatric life support, “Shock”](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/paediatric-basic-life-support-guidelines) specifies a weight-based loading dose of 15–20 mg/kg IV over 10 minutes, maximum 1 g, followed by a weight-based infusion for qualifying children. [NICE NG39 §§1.5.24–27](https://www.nice.org.uk/guidance/NG39/chapter/Recommendations) requires separate protocols and weight-based volumes under 16.

**Fix:** Add a prior-dose/time check, clearly label the historical example, and branch to local adult and paediatric protocols before showing any dose or pack. Retain the correct [NG39 §§1.5.4–5](https://www.nice.org.uk/guidance/NG39/chapter/Recommendations) timing and hyperfibrinolysis exception. Do not substitute the calculator’s stock assumptions for patient dosing.

### C08. The airway list gives stridor and singed nasal hairs the same urgency

**Clinical · High · Confidence: high** | `src/template.html:1346,1826`; `src/suite_data.js:388–403`; `src/learn_data.js:368`.

SOP 4 says to consider prophylactic intubation for a single list of signs. SIM_08 has inspiratory stridor, inability to speak and hypotension, yet the explanation still calls this prophylaxis. [NHS England major incident guidance, SO/4A, “Burn injury in a major incident”, airway](https://www.england.nhs.uk/wp-content/uploads/2018/12/B0128-clinical-guidelines-for-use-in-a-major-incident-v2-2020.pdf) distinguishes immediate intubation for inspiratory stridor or pharyngeal oedema from careful observation for isolated soot or singed nasal hairs.

**Fix:** Split impending or established obstruction requiring immediate expert airway intervention from exposure markers requiring serial assessment. Make that distinction explicit in SIM_08 and the answer feedback.

### C09. The abbreviated MITT can end at DEAD without the paediatric exception

**Clinical · High · Confidence: high** | `src/suite_data.js:475`; `src/template.html:1172–1175,1281,1709–1712`; `src/learn_data.js:178–181,204–205,461–465,516`.

Tier 2 and the glossary omit the exception altogether. Other versions put DEAD before the caveat or omit “if resources allow”. The [NHS England MITT card, p. 1](https://www.england.nhs.uk/wp-content/uploads/2023/04/PRN00365ii-nhs-major-incident-triage-tool-april-2023.pdf) includes consideration of five rescue breaths for a non-breathing child under 12 after submersion, immersion or smoke inhalation if resources allow. It also specifies bleeding control at the catastrophic bleeding branch; the stand-alone print and trainer versions give only P1 there.

**Fix:** Reproduce the card’s intervention prompts at the decision, before the terminal category, and reassess breathing after intervention. Keep rescue breaths conditional. Use one shared decision description for the trainer, print, curriculum and summary.

### C10. “Anyone walking is P3” drops the in-extremis exception

**Clinical · High · Confidence: high** | `src/template.html:1156,1190,1692`; `src/learn_data.js:137,150,277,445–446`; `src/suite_data.js:265,380`.

The ordinary TST branch is correct, but the handbook repeatedly says it always stops there. [NARU TST supplementary information, p. 9](https://www.england.nhs.uk/wp-content/uploads/2018/12/naru-tst-non-clinical-responders-supplementary-information.pdf) explicitly allows an obviously critically injured walker, such as one with catastrophic limb bleeding, to be directed to sit and assessed as not walking. This is discretionary and only in extremis.

**Fix:** Retain the simple flow, put the exception beside it and add one counterexample to teaching. Do not turn it into routine examination of every walker or change SIM_02 and SIM_07’s scene categories.

### C11. MITT age wording and the comparison table obscure branch order

**Clinical · Medium · Confidence: high for the discrepancy; medium for interpretation at exactly two** | `src/template.html:1173–1177,1207,1280–1284,1710–1714`; `src/learn_data.js:182,211,466`.

The table says both tools automatically make every under-two P1. [NARU’s TST supplement, “Children and walking”](https://www.england.nhs.uk/wp-content/uploads/2018/12/naru-tst-non-clinical-responders-supplementary-information.pdf) does give that override, but [NHS England MITT](https://www.england.nhs.uk/long-read/nhs-major-incident-triage-tool-mitt/) reaches age only after walking, breathing and voice. Its question is “Aged over 2 years?” with No leading to P1. Reversing this to “under 2?” changes the exact boundary. The [derivation paper](https://emj.bmj.com/content/39/11/800) does use “under 2”.

**Fix:** Mirror the published card’s question and direction. Distinguish the TST override from the MITT node and flag the wording difference for local clarification rather than inventing a new cut-off. Test a walking toddler and the exact boundary.

### C12. The heart-rate quiz has more than one possible outcome

**Clinical · Medium · Confidence: high** | `src/learn_data.js:200–201,551`.

Module 3 question 3 gives voice response, RR 18 and HR 100 but not walking status. I selected “It cannot be decided” and was marked wrong. A walking adult without catastrophic bleeding is P3 before pulse is considered; HR 100 gives P1 **if that node is reached** on the [NHS England card, p. 1](https://www.england.nhs.uk/wp-content/uploads/2023/04/PRN00365ii-nhs-major-incident-triage-tool-april-2023.pdf).

**Fix:** State “non-walking, no catastrophic bleeding” or “having reached the heart-rate step”. Keep the inclusive 100/min threshold and apply the same qualification to the huddle.

### C13. SIM_08’s burn distribution and GCS do not support the given values

**Clinical · Medium · Confidence: high** | `src/suite_data.js:388–404`; `src/learn_data.js:489–490`.

The only burns described are facial and anterior neck, yet the total is 25% TBSA. Even the entire adult head and neck are approximately 9% by the [UK rule of nines, §1.9](https://assets.publishing.service.gov.uk/media/5a7edd21ed915d74e6226f0e/burns.pdf). “Cannot speak” also conflicts with V3, which requires words, not sounds ([NHS England, GCS best verbal response](https://www.england.nhs.uk/london/wp-content/uploads/sites/8/2019/09/Brain-Anatomy-Physiology-Stroke-Neurological-Assessment.pdf)). The sum 11 and revised Baux calculation 31 + 25 + 17 = 73 are arithmetically correct for the supplied inputs.

**Fix:** Describe sufficient additional burned areas or recalculate TBSA, fluid teaching and Baux. Make the verbal response observable and consistent with the TST branch. If genuinely untestable, use NT without a total as advised in the [Glasgow Coma Scale FAQ, question 1](https://www.glasgowcomascale.org/faq/).

### C14. The handbook presents one atropine endpoint as settled UK guidance

**Clinical · Medium · Confidence: high for the conflict; no current dose adjudication** | `src/template.html:1381–1390,1842`; `src/learn_data.js:327,330,343–346`; `src/suite_data.js:218`.

The [2018 ED briefing](https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/738497/ED_briefing_note_nerve_agents.pdf) does specify HR above 80/min alongside respiratory and BP endpoints. [NHS England, “CBRN Guidelines: Nerve Agents”, Medical Therapies](https://www.england.nhs.uk/wp-content/uploads/2018/12/B0128-clinical-guidelines-for-use-in-a-major-incident-v2-2020.pdf) instead prints above 90 alongside reversal of bronchospasm and secretions. [UKHSA 2024, p. 22](https://assets.publishing.service.gov.uk/media/670fd675e84ae1fd8592f503/Nerve_Agents_UKHSA_IM_.pdf) refers detailed treatment to TOXBASE, not to the handbook’s numeric endpoint. “No maximum stated” is not evidence for the stronger “there is no maximum dose”.

**Fix:** Attribute the historical schedule to its specific briefing. Remove the implied UKHSA endorsement and unqualified ceiling statement. Require current poisons service and pharmacy review of dosing and clinical endpoints, rather than simply changing 80 to 90.

### C15. Hydroxocobalamin laboratory effects are too categorical

**Clinical · Medium · Confidence: high** | `src/template.html:1339–1348,1828`; `src/learn_data.js:372`.

The SOP says bilirubin is falsely raised and groups haemoglobin and MCHC under roughly 24 hours. The [Cyanokit SmPC §4.4, laboratory interference table and footnotes](https://www.medicines.org.uk/emc/product/4786/smpc) reports method-dependent results, including falsely **low** bilirubin with the diazo method and 12–16 hours for haematology after 5 g. Its “Effects on blood cyanide assay” paragraph says sampling must not delay treatment. The SOP’s later unconditional request for baseline bloods undermines its earlier no-wait instruction.

**Fix:** Say “sample first if feasible without delaying treatment”, alert the laboratory to dose and time, and distinguish assay groups and method dependence. Include the SmPC’s renal monitoring precaution for up to seven days in the hospital handover.

### C16. A smoke-exposure rule is broader than the licensed assessment

**Clinical · Medium · Confidence: medium** | `src/template.html:1333–1343,1828`; `src/learn_data.js:367,383–384`.

The ED instruction covers **any** smoke-exposed casualty with altered mental state or cardiovascular instability. The [FPHC/BBA pre-hospital recommendation](https://fphc.rcsed.ac.uk/media/2957/2020-09-20-burns-consensus.pdf) concerns burn patients with suspected smoke inhalation. The [Cyanokit SmPC §§4.1–4.4, “Smoke inhalation”](https://www.medicines.org.uk/emc/product/4786/smpc) advises assessing for suspected cyanide poisoning including enclosed-space exposure, soot and mental state. [RCEM/NPIS, Category A](https://www.npis.org/Download/RCEM_NPIS_Antidote_Guideline_List_2021_FINAL_V3.pdf) distinguishes antidote choice by source and severity.

**Fix:** Teach the clinical suspicion and severity assessment, not an automatic drug order for all smoke exposure. Do not require every sign or delay indicated treatment pending lactate or cyanide results. SIM_08 already provides a high-risk example.

### C17. The national critical care surge requirement is labelled regional only

**Clinical · Medium · Confidence: high** | `src/suite_data.js:506`; `src/template.html:1302–1307,1809`; `src/learn_data.js:240,257–258,570`.

“No national source found” is out of date. [NHS England, Concept of operations v4.0, 21 July 2026, §§3.3.1–3.3.3](https://www.england.nhs.uk/long-read/concept-of-operations-for-managing-mass-casualties/) says receiving hospitals with Level 3 capability should prepare to double normal ventilated capacity for at least 96 hours. It also specifies plans to free 10% of the total bed base in six hours and a further 10% within 12 hours.

**Fix:** Cite national planning expectations alongside Severn’s example and distinguish supporting hospitals. Keep the actual P1 capacity locally agreed: the same section requests capacity by time window, not a universal hourly cap.

### C18. The Oslo CT restriction reads as a general instruction

**Clinical · Medium · Confidence: medium** | `src/europe_data.js:270,291`; `src/template.html:1126–1128`.

The incident history uses past tense, but the teaching list says “restrict ED CT to suspected severe head injury”. [NHS England, “MI imaging (including CT whole body)”](https://www.england.nhs.uk/wp-content/uploads/2018/12/B0128-clinical-guidelines-for-use-in-a-major-incident-v2-2020.pdf) prioritises CT by urgency and surgical need across injury regions. [NICE NG39 §§1.5.29–36](https://www.nice.org.uk/guidance/NG39/chapter/Recommendations) also addresses suspected haemorrhage and adult blunt polytrauma, not just head injury.

**Fix:** Describe what Oslo did under its particular constraints. Ask learners how their local major incident imaging lead would prioritise competing needs; do not present head injury as the sole indication.

### C19. Manchester injury data use the wrong published AIS inequality

**Clinical · Low · Confidence: high for the published wording** | `src/suite_data.js:50,178`; `src/learn_data.js:508`.

The handbook distinguishes the abstract from the usual serious-injury convention but still attributes the distribution to AIS ≥3. Both the [Manchester paper’s results](https://emj.bmj.com/content/38/10/746) and [full text, Table 1, major injuries by body region](https://eprints.whiterose.ac.uk/id/eprint/174348/8/emermed-2019-208575.full.pdf) print AIS >3. Including AIS 3 changes the stated population.

**Fix:** Quote the published threshold for this study or omit it. Explain the general convention separately. The papers do not establish which records the authors actually included beyond what they report.

### C20. Burn team names are historical and the England advice route is missing

**Clinical · Low · Confidence: high** | `src/template.html:1365–1367,1835`; `src/learn_data.js:509–510`.

BRRT and the 6–12 hour figure reflect the [2020 recommendations](https://pmc.ncbi.nlm.nih.gov/articles/PMC7955277/), not the current [WHO standards, chapter 4](https://www.ncbi.nlm.nih.gov/books/n/who379543/ch4/), which describe Burn Assessment Teams and Burn Specialist Teams. SOP 5 correctly rejects importing WHO teams but does not distinguish local transfer coordination from specialist incident advice. The [NHS England burns annex, “Burns patient management”](https://www.england.nhs.uk/long-read/concept-of-operations-for-the-management-of-mass-casualties-burns-annex/) directs receiving hospitals to an out-of-region specialised service for advice from the on-call consultant or deployed Burns Incident Response Team.

**Fix:** Date the historical vocabulary, update the glossary and add an England-specific BIRT and out-of-region advice prompt alongside local transfer arrangements.

### C21. Infant burn discussion is confused with referral

**Clinical · Medium · Confidence: high** | `src/template.html:1829`.

The clinical guide puts “around 10% in infants for referral” beside fluid thresholds. Its own [Birmingham KIDS guidance, “Threshold to refer to Burns Centre”](https://kids.bwc.nhs.uk/wp-content/uploads/2025/12/Burns-short-guide-Dec-2025-edit.pdf) separates the under-one size criteria: **discuss at ≥10%**, **refer at ≥15%**. Any neonatal burn warrants discussion. These are local burn-centre criteria, not the minimum for seeking any burns advice.

**Fix:** Separate resuscitation, specialist discussion and centre referral in both the heading and the text. Preserve the age band, other referral criteria and the service name. Do not imply that a smaller burn needs no advice.

### C22. The thermal cooling rule is applied to any burn

**Clinical · Medium · Confidence: high** | `src/template.html:1354–1360,1831–1832`; `src/learn_data.js:369,389–390`.

SOP 5 covers any burn in a declared incident, yet gives one 20-minute cooling instruction and hydrogel fallback without identifying chemical exposure. The [NHS thermal burn advice](https://www.nhs.uk/conditions/burns-and-scalds/) is not a protocol for corrosives. The [NHS England burns annex, “Chemical injuries”](https://www.england.nhs.uk/long-read/concept-of-operations-for-the-management-of-mass-casualties-burns-annex/) refers significant chemical injury to the hazardous-materials pathway. [NHS acid and chemical burn guidance](https://www.nhs.uk/conditions/acid-and-chemical-burns/) distinguishes removal of dry chemicals and prolonged irrigation.

**Fix:** Label the 20-minute instruction as thermal first aid. Route suspected chemical burns immediately to responder protection, appropriate decontamination and agent-specific irrigation advice. Do not use the thermal duration or hydrogel as a generic chemical endpoint.

### C23. The hospital major haemorrhage trigger lacks a physiological assessment

**Clinical · Medium · Confidence: high for the omission; medium for its effect under a local protocol** | `src/template.html:1313–1318,1326–1328`.

SOP 3 moves from suspected major haemorrhage and a list of injury mechanisms directly to declaration. [NICE NG39 §§1.5.13–14](https://www.nice.org.uk/guidance/NG39/chapter/Recommendations) specifies physiological criteria including haemodynamic status and response to immediate volume resuscitation, not a single assessment of risk. The current draft references a local call name but does not prompt these criteria.

**Fix:** Distinguish mechanisms that raise suspicion from the local activation criteria. Include haemodynamics, ongoing bleeding and response to immediate resuscitation, with repeated assessment. Do not introduce a requirement to await tests or a fluid challenge before acting on catastrophic bleeding.

## Reproduced bugs

### B01. Selecting every intervention earns “All correct”

**Bug · High · Confidence: high** | `src/template.html:2027–2040,2864–2888,2895–2898`.

With the expected TST answer and all eight actions selected, **all ten cards** returned “All correct”. For example, SIM_02 accepts a tourniquet, chest decompression and both antidote options alongside re-triage. The code checks for required actions but never evaluates extra selections. After marking, selections can still be changed while the verdict stays fixed.

**Fix:** Distinguish required, acceptable alternative, optional, inappropriate and unassessed actions per case. Until clinicians have reviewed that key, report only “required actions present” and clearly label unassessed choices. Freeze the marked response or invalidate the verdict when it changes. Add negative tests, not just the positive keys used in `src/test.js:242–254`.

### B02. Site search strips the warning from rejected medicine doses

**Bug · High · Confidence: high** | `src/template.html:1599–1603,1848,2620–2628,2651–2654,2995`.

Search for `20 mg`. A standalone result headed “Sources & verification › Review findings” reproduces the rejected atropine schedule with a 20 mg ceiling, without “Problem in the original report” or its correction. The table is correct in context; indexing each cell independently removes that context. The separate “Not safe to teach” result does not protect the unlabelled one.

**Fix:** Exclude rejected cells from snippets or index each row as one result with a persistent “Rejected, do not use” label and the correction first. Test that truncation cannot hide the warning. The [original ED briefing, atropine section](https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/738497/ED_briefing_note_nerve_agents.pdf) does not specify that ceiling.

### B03. A timed casualty can start completely out of view on a small phone

**Bug · Medium · Confidence: high in Chromium emulation** | `src/template.html:417–418,429–432,2442–2447,2458–2465`.

On a fresh `#surge` load at 320 × 568, tap Start with default TST settings. In one unmodified run SIM_06’s description occupied y = −191 to −13 px: the entire case was above the screen while the timer ran. At 360 × 640 SIM_04 started at −34 px. At 568 × 320 the sticky answers started at y = 226 and covered the case beginning at y = 272. Scrolling can recover the case but costs decision time.

**Fix:** Render the case and controls before positioning the view. Fit a compact answer grid to the available height, reserve unobscured scroll space and position the first readable case line below the clock on each arrival. Assert visible case text using hit-testing, not just button and clock rectangles.

### B04. Skipping optional actions counts as a wrong answer

**Bug · Medium · Confidence: high** | `src/template.html:1249–1250,2862–2876,2881–2882`.

On SIM_01, choose TST P1 only and submit. TST is correctly marked, but the explicitly optional action exercise scores 0/1 and changes the headline to “Review the answer”. The actions denominator increases on every submission, even with no selection.

**Fix:** Exclude skipped actions from scoring, show “not attempted” and give the teaching points separately. If actions are intended to be mandatory, change the instructions and require an explicit response.

### B05. Drill decision time includes time spent elsewhere

**Bug · Medium · Confidence: high** | `src/template.html:2116–2129,2825,2835–2836,2863,2876,2901,3018`.

The first timer starts at site initialisation, while the drill is hidden. Advancing the browser clock on Home by 60 seconds before opening the drill and immediately submitting produced 65.1 seconds, including the clock setup interval. The same timer keeps running when leaving an unanswered card.

**Fix:** Start on first visible presentation, suspend on navigation or document hiding and resume only on return. Measure active decision time per attempt and test delayed entry with a controlled clock.

### B06. A failed retry is reported as passed

**Bug · Medium · Confidence: high** | `src/template.html:2195–2206,2297–2299,2324–2331`.

Pass module 1 with 8/8, select Retry and deliberately answer all eight incorrectly. The summary reads “Module passed: 0/8 this attempt (best 8/8)”. The previous pass is retained and reused as the verdict for the new attempt.

**Fix:** Calculate the current verdict from this attempt’s correct count and pass mark, separately from any retained best score or prior completion. Show both when they differ.

### B07. A failed storage write is reported as a successful save

**Bug · Medium · Confidence: high** | `src/template.html:2057–2060,2191–2193,2300,2328–2329`.

With local storage blocked, the offline module still works and a pass says “Your progress has been saved in this browser”. Reloading dropped the 8/8 pass and restored zero answers. The storage wrapper swallows the error and cannot report failure to the caller.

**Fix:** Return a success flag, retain in-memory progress and show a session-only warning instead of a save confirmation on failure. Test both denied access and write failure followed by reload.

### B08. Resetting modules silently deletes timed runs

**Bug · Medium · Confidence: high** | `src/template.html:972,2333,2491,2546–2548`.

The confirmation asks “Reset your saved progress for all modules?” Accepting on the learning page also reduced five saved surge runs to zero. The handler replaces the whole progress object.

**Fix:** Reset only the modules field. Offer a separate history reset, or explicitly name both sets of data in the confirmation if a full reset is intended.

### B09. Long debrief entries are cut off in print

**Bug · Medium · Confidence: high** | `src/template.html:447,486,1656–1666,2593–2604`.

I entered 30 uniquely numbered lines in “What happened?”, used the single-item print path and extracted text from Chromium’s A4 output in memory. Only lines 0–3 were present. Copying the string into another scrollable textarea preserves its value but not its full printed height.

**Fix:** Convert filled controls to labelled, wrapping text blocks in the print clone. Preserve line breaks and allow long answers to span pages. Test that both the first and last lines survive.

### B10. Keyboard focus escapes behind the mobile modal

**Bug · Medium · Confidence: high** | `src/template.html:281–286,2152–2161`.

At 320 × 568 open the menu and press Shift+Tab from Close. Focus moves to the obscured header menu button outside the still-open `aria-modal="true"` drawer. The page prevents scrolling but does not make the background inert.

**Fix:** Use a modal dialog with managed focus or make siblings inert and contain forward and reverse tabbing. Restore the invoking control when dismissed, or focus the destination heading after navigation. Test both Menu and Search entry points.

### B11. Back to the original unfragmented URL leaves the wrong section open

**Bug · Medium · Confidence: high** | `src/template.html:2138–2150,3021–3025`.

Start on a fresh bare `index.html` displaying Home, open Clinical guides, then use browser Back. The hash clears but `tab-clinical` remains active. The empty route returns false; only initialisation handles that return value. On a phone the first Back appears to do nothing.

**Fix:** Replace the original empty history entry with the resolved starting hash, or save and restore that entry’s initial section. Test Back and Forward from both a fresh and a remembered start page.

### B12. A glossary search result can lead to zero terms

**Bug · Low · Confidence: high** | `src/template.html:2579–2588,2611–2628,2645,2674–2684`.

Build site search once with the full glossary. Filter the glossary to `zzz`, then use site search for `acetylcholinesterase` and select its glossary hit. The page still says “0 of 36 terms”. The cached target was detached when the glossary was rebuilt; only incident targets are recovered.

**Fix:** Index the stable term ID and term name, reset a conflicting filter and resolve the target in the current DOM before scrolling and focusing it. Also test building search for the first time while filtered.

### B13. The module 4 MITT link opens TST

**Bug · Low · Confidence: high** | `src/learn_data.js:245`; `src/template.html:1022–1024,2142,2259,2438–2440`.

In a fresh context follow “Timed surge exercise (MITT mode)” from module 4 Teaching. The setup opens with TST selected. The link transmits the page name only.

**Fix:** Pass the intended mode to setup without changing an active run, or relabel the link and instruct the learner to select MITT.

### B14. The capacity comparison contradicts its rounded display and accepts invalid input

**Bug · Low · Confidence: high** | `src/template.html:1573–1575,2933,2940–2946,2951`.

With blast, 22 casualties, two MTCs, older-adult factor off and capacity 1, the tile says “1.0 / h” and “Below your figure of 1”. The actual estimate is 3 × 0.65 ÷ 2 = 0.975. Separately, entering 51 fails the control’s own validity check but still produces a comparison against 51.

**Fix:** Retain full precision for decisions and show extra digits or an inequality near the boundary. Suppress the comparison and show an accessible validation message for invalid inputs.

### B15. Surge timing accepts a late answer and reports a mean for no decisions

**Bug · Low · Confidence: high for logic; medium for frequency on real devices** | `src/template.html:2463–2479,2487–2492,2505,2548`.

With elapsed time set to 30.1 seconds before the next 200 ms timer check, a 30-second run accepted a correct click and recorded 30.0 seconds. The click handler clamps time but does not enforce expiry. Separately, letting the only presented case time out at 15 seconds and ending the run gave a mean and median of 0.0 seconds; there were no decisions to average.

**Fix:** Check the deadline in the submission handler, not just on polling. Store unavailable statistics as null and display “No decisions” in both the debrief and history.

### B16. Printed casualty cards omit the promised rationale and expose an answer

**Bug · Low · Confidence: high** | `src/template.html:1726–1728,2572–2577`; `src/suite_data.js:431–434`.

The instructions promise answers and rationale below the fold. None of the ten generated cards contains the rationale. SIM_10’s visible archetype already says “Not Breathing”, which remains in view even when the answer is folded away.

**Fix:** Put the explanation and any answer-bearing descriptors on the facilitator side, with a neutral learner heading. Check all ten print clones for a rationale and no category spoilers above the fold.

## Additional checks and their limits

- **Triage:** High confidence in the published RR 12–23 band, HR 100 inclusive, TST band colours, penetrating-injury search regions, ten-second breathing assessment and distinction between silver and DEAD ([MITT card](https://www.england.nhs.uk/wp-content/uploads/2023/04/PRN00365ii-nhs-major-incident-triage-tool-april-2023.pdf), [NARU supplement](https://www.england.nhs.uk/wp-content/uploads/2018/12/naru-tst-non-clinical-responders-supplementary-information.pdf), [NHS England labelling](https://www.england.nhs.uk/long-read/casualty-labelling-following-triage/)). I used the incident-specific recovery-position instructions, not the different [RCUK routine first-aid rule for trauma](https://www.resus.org.uk/professional-library/2025-resuscitation-guidelines/first-aid-guidelines). The timing and accuracy figures match the [Park simulation](https://link.springer.com/article/10.1186/s13049-026-01588-3); they are not competency standards.
- **Medicines:** High confidence that the stated adult hydroxocobalamin 5 g initial dose, 5 g possible repeat and 10 g maximum, and paediatric 70 mg/kg per dose capped at 5 g and 140 mg/kg total capped at 10 g, match the [UK SmPC §4.2](https://www.medicines.org.uk/emc/product/4786/smpc). The first infusion is over 15 minutes; a repeat is over 15 minutes to two hours according to condition. High confidence that the stated atropine routes, age split, adult 4.0–4.2 mg, under-12 50–75 micrograms/kg and five-minute interval reproduce the [2018 ED briefing](https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/738497/ED_briefing_note_nerve_agents.pdf). Eight 500-microgram or seven 600-microgram ampoules do give 4.0 or 4.2 mg respectively. That is a transcription and arithmetic check, not current prescribing clearance.
- **Burns and scores:** High confidence for thermal cooling, timing, warming, the two-stage surgical airway description and pre-hospital TBSA bands against the [FPHC/BBA consensus](https://fphc.rcsed.ac.uk/media/2957/2020-09-20-burns-consensus.pdf). The [Hostler study](https://researchconnect.buffalo.edu/en/publications/admission-temperature-and-survival-in-patients-admitted-to-burn-c/) supports the stated 36.5°C association, not a treatment target. The [revised Baux derivation](https://doi.org/10.1097/TA.0b013e3181c453b3) predicts mortality; 73 is a score, not 73% mortality. I checked the [TARN ISS definition](https://www.c4ts.qmul.ac.uk/downloads/procedures-manual-tarn-p13-iss.pdf), [original NISS definition](https://pubmed.ncbi.nlm.nih.gov/9420106/) and the [penetrating neck study’s 12.1% and 97.7% figures](https://pubmed.ncbi.nlm.nih.gov/31218447/).
- **Planning and practice:** High confidence in the quoted [Manchester outcome counts](https://emj.bmj.com/content/38/10/746), [paediatric missing-vitals proportion](https://www.medrxiv.org/content/10.1101/2021.12.10.21267587v1.full) and [London pack contents](https://www.c4ts.qmul.ac.uk/downloads/code-red-algorithm2018.pdf) as reported, not as universal rates. I checked [JESIP joint-working principles](https://www.jesip.org.uk/wp-content/uploads/2026/11/JESIP_Joint-Doctrine_Diagram_Principles.pdf), [M/ETHANE](https://jesip.org.uk/uploads/media/pdf/Aide_Memoires/JESIP_Aide_Memoire_2022.pdf), [CSCATTT](https://www.jesip.org.uk/wp-content/uploads/2024/05/CSCATTT.pdf) and [NHS England’s 2026 response arrangements](https://www.england.nhs.uk/long-read/concept-of-operations-for-managing-mass-casualties/). Local staffing, exercise targets and assumed demand multipliers are not national rules.

## Areas not checked or not independently verified

- **Restricted guidance:** The [BNF](https://bnf.nice.org.uk/drugs/atropine-sulfate/), [BNFc](https://bnfc.nice.org.uk/drugs/hydroxocobalamin/) and [NICE CKS](https://cks.nice.org.uk/topics/burns-scalds/) returned geographical restriction pages. [TOXBASE](https://www.toxbase.org/) required professional login. I did not access subscriber JRCALC, local formularies, antidote inventories or trust plans. No diabetes-specific dosing pathway was identified for JBDS comparison. This is not a complete formulary or clinical sign-off.
- **Unresolved clinical evidence:** I could not confirm an NHS civilian maintenance-infusion rate or the stated exposure-specific atropine durations from a current UK prescribing source. The [UK operational military guidance](https://cgo.mod.uk/clinical-guidelines-for-operations/treatment-guidelines/cbrn/nerve-agents/) is not an NHS ED protocol. I did not establish a single ageing half-time applicable to every A-series agent, or verify current vehicle stock and induction policy for every ambulance trust.
- **Clinical scope:** Exact fictional ISS/NISS values cannot be reconstructed without component AIS codes. I did not independently recode trauma, validate illustrative rates or audit every historical registry subgroup, foreign operative practice, incident count or reference. I did not verify the current local driver/attendant action cards, receiving thresholds, escalation contacts or staffing rules. No real patients or identifiable records were used.
- **Platforms:** No physical Android handset, TalkBack or other screen reader, iOS, Firefox, WebKit, native printer or production service was tested. Offline results concern the downloaded local HTML with networking blocked, not a previously visited hosted URL reopening without connectivity. I did not test production caching, third-party link availability in the app or real-world performance under incident load.
