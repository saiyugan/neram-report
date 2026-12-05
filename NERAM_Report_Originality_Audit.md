# NERAM report — originality, citation and writing audit (proposal, not applied)

Audited version: revision 5 (GitHub saiyugan/neram-report, commit ce82c8c). This audit was reviewed by the user's second reviewer (ChatGPT), who approved it in principle and asked for four corrections (see section 8). Revision 6 applies the audit's edits plus those corrections.

## 1. Audit table

| # | Location | Finding | Severity | Recommended action |
|---|---|---|---|---|
| 1 | P1, clinical problem, sentence 2: "Heat that is normally held in the core spreads out towards the arms and legs, and the cool operating room keeps drawing heat away." | Physiology is simplified to the point of losing the mechanism (anaesthetic vasodilation) and the order of events (redistribution first, then net heat loss). Its structure follows the cited source's abstract ("internal redistribution of body heat from the core to the periphery, followed by heat loss exceeding metabolic heat production"), which is acceptable only because it is cited. | Major | Rewrite in plain words with the mechanism and order, keep citation [1]. |
| 2 | P1: "Without active warming, a fall of one to two degrees Celsius is common" | Correct and cited (unwarmed anaesthetised patients typically become hypothermic by 1–2 °C). Wording is loose. | Minor | "Unwarmed patients typically cool by 1–2 °C". |
| 3 | P1: "wound infection, impaired clotting and a greater need for transfusion [1]" | Supported by [1], whose abstract lists coagulopathy, increased transfusion requirement and surgical site infection. Use the source's clinical terms. | Minor | "surgical site infection, impaired blood clotting and increased transfusion requirement [1]". |
| 4 | P1: "so it is often noticed only once a low reading has appeared" | Uncited claim about clinical practice. Nothing in the report or the repository supports "often". | Major | Replace with a neutral statement that needs no citation: "Monitoring shows the current reading, so warming decisions respond to what has already been measured." |
| 5 | P1 lead: "From watching a patient's temperature to anticipating where it is heading." | Slogan-like. Also says "temperature" where the report's own rule is "temperature signal". | Minor | "Aim. To give the anaesthesia team an earlier, patient-specific view of where a patient's temperature signal is likely to go next, with the clinician in charge." |
| 6 | P1: "could a model that learns from one patient's own readings … So far the answer is an engineering one, not a clinical one." | "learns" can read as demonstrated behaviour; "the answer is an engineering one" is a slightly clever turn of phrase. | Minor | "could a model fitted to one patient's own readings flag a likely decline early enough to act on? So far this has been studied only as an engineering problem, not a clinical one." |
| 7 | P1 figure caption: "Chips show each layer's maturity today" | "Chips" is UI jargon. | Minor | "Labels show each layer's current maturity". |
| 8 | P1 "Inside the twin": "It also says when it should not be trusted." | Anthropomorphic. | Minor | "It also flags when its output should not be used." |
| 9 | P1 "Why look 20–60 minutes ahead?": "A forecast that carries honest uncertainty opens a window to consider warming" | "Honest" is marketing language; "opens a window" asserts a benefit that is not demonstrated. | Minor | "A forecast with stated uncertainty could give time to consider warming". |
| 10 | P2 bullet heading: "Forecasts that agree with themselves." | Slogan-like. | Minor | "One consistent forecast distribution." |
| 11 | P2 bullet heading: "Forecast to trigger, feedback to dose." | Slogan-like; "dose" is ambiguous next to drug dosing. | Minor | "The forecast does not set the heat." Body: "the heat delivered is set from the current estimate and module limits." |
| 12 | P2 bullet heading: "One view of the whole chain." and "so anyone can see why the system acted as it did" | Slogan-like; "the system" can be read as a working device. | Minor | "Replayable decisions. … so a reviewer can trace why the simulated system acted." |
| 13 | P1 title: "Forecasting each patient's intraoperative temperature signal …" | Describes the project's purpose; the same title band states "Proof-of-concept, not a medical device". | No issue | Keep. |
| 14 | P1/P2 technical terms: state-space filter, Gaussian-sum, GPB2, predictive distribution, Monte Carlo | Standard terminology, not textual similarity. | No issue | Keep; no citation needed in a two-page partner report. |
| 15 | P2 table and bullets: 4,456 / 1,100 cases, 161 empty cases, 0.1 °C rounding, 7 states / 14 transitions, 18 tests, 94 / 13 / 0, 79 / 1, 200,000 draws | Project facts, sourced from the project repository linked in the footer: docs/RESULTS.md, docs/DATA_CARD.md, docs/PREREGISTRATION_final.md, controller/results/run_console.txt, docs/VERIFICATION_REPORT.md, hardware/README.md and hardware/docs/feasibility.md. | No issue | Keep. |
| 16 | References [1] and [2] | Verified: Sessler DI, Lancet 2016;387(10038):2655–64 (PMID 26775126); Lee H-C et al., Sci Data 2022;9:279 (VitalDB). | No issue | Keep. |
| 17 | P2 safety bullet, maturity box, applications, collaboration list, footer | Plain, specific and consistent with the locked facts. | No issue | Keep. |

## 2. Overall originality assessment

The report was written for this project from the NERAM repository's own documents; it is not adapted from another report. A web search of distinctive sentences found no verbatim matches. The only passage that closely follows a published source is the clinical background (items 1–3), which paraphrases the cited Sessler 2016 review and carries citation [1]; the proposed rewrite explains the mechanism in our own words and keeps the citation. This is not a plagiarism certificate: no Turnitin, iThenticate or private database was checked, and no similarity percentage is claimed.

## 3. Claims requiring citation or source verification

| Claim | Source | Status |
|---|---|---|
| Anaesthesia impairs thermoregulation; core-to-peripheral heat redistribution, then heat loss exceeding production | [1] Sessler 2016 | Verified against the abstract |
| Unwarmed patients typically cool by 1–2 °C | [1] | Verified (widely quoted from the same review) |
| Complications: surgical site infection, coagulopathy, increased transfusion requirement | [1] | Verified against the abstract |
| VitalDB as the data source | [2] | Verified |
| "Warming is often adjusted only after a low reading appears" | none | Removed (item 4) |
| "Temperature drifts slowly" | general | Acceptable as framing; no number attached |
| All project numbers | project repository | Verified against the repository files listed in item 15 |

## 4. Sentences recommended for humanising

Items 5–12 above. Everything else is left unchanged on purpose; rewriting it would only make it different, not better.

## 5. Complete revised report text (revision 6, as built)

```
NERAM

Forecasting each patient’s intraoperative temperature signal with a thermal digital twin, linked to a proposed
clinician-supervised, four-channel warming system
Project report for the Digital Twin Challenge partner booklet · December 2026 · Proof-of-concept, not a medical device

Authors: Saiyugan Jegan, Neharikaa M, Suchita Venkatesh and Shreehan S Nayak · College of Engineering Guindy, Anna
University, Chennai

Aim. To give the anaesthesia team an earlier, patient-specific view of where a patient’s temperature signal is likely to
go next, with the clinician in charge.

The clinical problem
General anaesthesia weakens the body’s normal temperature-control
responses. It reduces the vasoconstriction that normally limits blood flow to
the skin and limbs, allowing heat to redistribute from the core to peripheral
tissues. After this initial redistribution, heat loss to the operating-room
environment can exceed metabolic heat production. Unwarmed
anaesthetised patients typically become hypothermic by 1–2 °C, and
perioperative hypothermia is associated with surgical site infection,
impaired blood clotting and increased transfusion requirement [1].
Temperature changes during surgery vary between patients. A temperature
reading shows the measured state at that time; it does not, by itself,
indicate the subsequent trend.

CAD of the hand and foot warming modules and the
bedside controller, placed in the NERAM Unity viewer.
The mannequin, room and surgeon are illustrative stand-ins; nothing has been manufactured.

NERAM asks a simple question: could a model fitted to one patient’s own
readings flag a likely decline early enough to act on? So far this has been
studied only as an engineering problem, not a clinical one.

How NERAM works: three connected layers

Figure: the NERAM chain. Labels show each layer’s current maturity; all layers share one replay format that the viewer plays back.

Inside the twin. The implemented state-space filter updates with
each one-minute input, tracking a smooth trend plus a level that
can occasionally jump; so far it is verified only on synthetic data.
Each minute it reports an estimate with its uncertainty, forecasts
at +20, +30 and +60 minutes with 80 % and 95 % intervals, the
probability of falling below a threshold, and flags for likely
artefacts. It also flags when its output should not be used.
Inside the controller. A sustained forecast risk can open a capped
predictive-warming state, but the heat each channel receives is
set from the current estimate, never from the forecast. An
unreliable twin stops automatic warming.

Why look 20–60 minutes ahead? Temperature drifts
slowly. A forecast with stated uncertainty could give
time to consider warming before later readings confirm
a decline. The forecast is a prediction, not a
measurement.
A note on the signal. We call the input a patient
temperature signal because the probe site in the
development data is not established; we do not treat it
as core temperature.

References: [1] Sessler DI. Perioperative thermoregulation and heat balance. Lancet. 2016;387:2655–64. [2] Lee H-C, Park Y, Yoon SB, et al. VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients. Sci Data. 2022;9:279.


--- page break ---
What makes the approach interesting
• Designed for one patient, not a population curve. The model is intended to learn from that patient’s own readings,
attach uncertainty to every forecast and separate probable artefacts from real change.
• One consistent forecast distribution. Intervals and threshold probabilities come from the same predictive distribution; on
synthetic data they match a 200,000-draw Monte Carlo check.
• The forecast does not set the heat. It can only open a capped warming state; the heat delivered is set from the current
estimate and module limits.
• Safety designed in layers. A proposed firmware-free hardware cutoff, MCU firmware limits with a watchdog, and
supervisory fault handling; each lower layer is designed to cut power without the layers above. None is built yet.
• Replayable decisions. The Unity viewer shows signal, forecast, controller decisions and channel commands on a 3D
model, so a reviewer can trace why the simulated system acted.

Where the work stands
Component

What exists today

Maturity

Digital twin

Robust state-space filter (Gaussian-sum, GPB2) in Python with a per-minute
export. Checks pass on synthetic data: closed-form limit, Monte Carlo agreement,
no use of future data.

Verified on synthetic data. The real-data fit has not yet succeeded, so no
real-data accuracy is claimed.

Data pipeline

VitalDB [2]: 4,456 development and 1,100 frozen, untouched held-out cases;
final-test protocol still a draft. The first real-data fit failed: 0.1 °C rounding
collapsed the noise estimates and 161 training cases were empty after excluding
each case’s last 30 min. A fix is written, not yet approved or run.

Development stage. An earlier
model did worse than carrying the
last value forward and was replaced.

Controller

Python version (MATLAB/Simulink unavailable): 7 states, 14 transitions, latched
faults. 18 simulated test cases pass; a 19th awaits a real-data twin file.

Simulated, with hardware stand-ins
and an assumed warming response.

Hardware

Paper design: STM32 Nucleo-G474RE, 24 V heater bus with separate 5 V logic,
PWM drivers, current sensing, two NTC sensors per module, three safety layers,
one-channel KiCad schematic.

Not built. Heater power, trip
thresholds and cost are still to be
sourced.

CAD

Hand and foot modules (liner, heater film, insulation, shell, sensor pockets,
straps), wrist display concept, bedside controller.

Designed and rendered; not
manufactured.

Viewer

Unity 6 project and standalone Windows app; project checks 94 pass, 0 fail, 13
warnings (11 CAD stand-ins, 2 pending CSV files); off-Unity tests 79 pass, 1
ignored; Unity Test Runner not run.

Software verified. Replays synthetic
scenarios; not a live monitor.

Maturity today
NERAM is an integrated software and system-design proof-of-concept.
The forecasting core and the controller logic run and are verified in
simulation; the warming hardware exists as a documented design and
CAD.
It is not a medical device, it has not been tested on patients, and no
clinical benefit or standards compliance is claimed. The next stage is a
successful real-data fit, a bench prototype and clinical review.
NERAM viewer replaying a simulated controller test: an
over-temperature fault on one channel latches a safety
shutdown. All values shown are simulated.

Potential applications

Where a collaboration could take NERAM next

After further engineering, clinical review, validation
and regulatory assessment, NERAM could support:
• temperature-risk forecasting as decision support;
• research on personalised thermal management;
• testing of modular, zone-wise warming;
• integration studies with theatre monitors.
None of this is demonstrated yet.

• Prototyping: bench-test one supervised channel, then four.
• Embedded electronics: sensors, drivers, current sense, cutoff.
• Thermal testing: heater-to-skin lag, sensor accuracy, limits.
• Clinical expertise: thresholds, workflow, where forecasts help.
• Data and evaluation: datasets, protocols, monitor links.
• Regulatory guidance: a path towards a medical device.

Team and roles: Saiyugan Jegan (lead; digital twin, integration, viewer) · Neharikaa M (CAD) · Suchita Venkatesh (controller) · Shreehan S Nayak (hardware).
© 2026 the four authors named above. This report may be shared unchanged with attribution. Reuse of separately licensed project materials remains
subject to their respective licences.
Project repository: github.com/shreehannayak/neram-thermal-digital-twin · Contact: Saiyugan Jegan, 9a34saiyuganjegan@gmail.com


--- page break ---
```

Diagram (unchanged): Input (patient temperature signal, synthetic demo) → 1 Digital twin (verified, synthetic) → 2 Controller (simulated) ⇄ 3 Warming (paper design + CAD); Unity replay viewer band underneath, visualisation only.

## 6. Change log

| Location | Before | After | Reason |
|---|---|---|---|
| P1 lead | From watching a patient's temperature to anticipating where it is heading. NERAM aims to give … view of thermal risk, with the clinician always in charge. | Aim. To give the anaesthesia team an earlier, patient-specific view of where a patient's temperature signal is likely to go next, with the clinician in charge. | Removes slogan; uses "temperature signal" consistently |
| P1 clinical, sentences 1–3 (superseded by section 8, item 1) | General anaesthesia blunts … spreads out towards the arms and legs, and the cool operating room keeps drawing heat away. Without active warming, a fall of one to two degrees Celsius is common … wound infection, impaired clotting and a greater need for transfusion [1]. | General anaesthesia impairs temperature control. As skin blood vessels dilate, heat held in the body's core spreads to the arms and legs, and the patient then loses more heat to the cool operating room than the body produces. Unwarmed patients typically cool by 1–2 °C, and perioperative hypothermia is associated with surgical site infection, impaired blood clotting and increased transfusion requirement [1]. | Physiologically complete (mechanism and order); terms match the cited source |
| P1 clinical, paragraph 2 (superseded by section 8, item 2) | … so it is often noticed only once a low reading has appeared, and warming is adjusted in response to what has already been measured. | The fall is gradual and varies between patients. Monitoring shows the current reading, so warming decisions respond to what has already been measured. | Removes an uncited practice claim |
| P1 clinical, paragraph 3 | could a model that learns from … point to a likely decline … So far the answer is an engineering one, not a clinical one. | could a model fitted to … flag a likely decline … So far this has been studied only as an engineering problem, not a clinical one. | Avoids implying demonstrated learning; plainer |
| P1 caption | Chips show each layer's maturity today | Labels show each layer's current maturity | Removes jargon |
| P1 twin | It also says when it should not be trusted. | It also flags when its output should not be used. | Not anthropomorphic |
| P1 horizon | A forecast that carries honest uncertainty opens a window to consider warming before the next readings confirm a decline. | A forecast with stated uncertainty could give time to consider warming before later readings confirm a decline. | Removes marketing word; hedges an undemonstrated benefit |
| P2 bullet 2 | Forecasts that agree with themselves. … come from one predictive distribution; on synthetic data the probabilities match … | One consistent forecast distribution. … come from the same predictive distribution; on synthetic data they match … | Plain heading |
| P2 bullet 3 | Forecast to trigger, feedback to dose. The forecast can only open … the dose comes from … | The forecast does not set the heat. It can only open … the heat delivered is set from … | Plain heading; avoids "dose" |
| P2 bullet 5 | One view of the whole chain. … lines up signal … so anyone can see why the system acted as it did. | Replayable decisions. … shows signal … so a reviewer can trace why the simulated system acted. | Plain heading; makes clear it is the simulated system |

No other text, number, figure, table cell, author, role, reference, link or footer was changed.

## 7. Technical fact-check against the locked facts

| Locked fact | In proposed text |
|---|---|
| Proof-of-concept, not a medical device | Title band and maturity box ✔ |
| "Patient temperature signal", not core temperature | Lead, note on the signal ✔ |
| Filter verified only on synthetic data; no real-data fit | Inside the twin, table ✔ |
| Fit failure: 0.1 °C rounding and 161 empty cases after excluding the last 30 min | Table ✔ |
| Correction written, not approved or run | Table ✔ |
| 1,100-case holdout untouched; protocol a draft | Table ✔ |
| Earlier model worse than carrying the last value forward | Table ✔ |
| Python controller, 7 states, 14 transitions, simulated tests | Table, diagram ✔ |
| Hardware a paper design, not built or tested | Table, safety bullet, maturity box ✔ |
| CAD designed and rendered, not manufactured | Table, caption ✔ |
| Viewer replays synthetic scenarios; not a live monitor | Table, bullet 5 ("simulated system") ✔ |
| 94 pass / 0 fail / 13 warnings; 79 pass / 1 ignored; Test Runner not run | Table ✔ |
| Warming response assumed | Table ✔ |
| No patient testing, clinical benefit, certification or standards claim | Maturity box ✔ |
| Safety layers not demonstrated | Safety bullet ✔ |
| No new metrics, outcomes or capabilities added | ✔ |
| Two A4 pages; black/white/grey; four authors in order; roles, footer, references and link unchanged | ✔ (test build) |

## 8. Reviewer corrections applied in revision 6

| # | Correction requested | Applied |
|---|---|---|
| 1 | Clinical paragraph replaced with the reviewer's exact wording: "General anaesthesia weakens the body's normal temperature-control responses. It reduces the vasoconstriction that normally limits blood flow to the skin and limbs, allowing heat to redistribute from the core to peripheral tissues. After this initial redistribution, heat loss to the operating-room environment can exceed metabolic heat production. Unwarmed anaesthetised patients typically become hypothermic by 1–2 °C, and perioperative hypothermia is associated with surgical site infection, impaired blood clotting and increased transfusion requirement [1]." | Yes, verbatim; citation [1] kept |
| 2 | Monitoring paragraph replaced with: "Temperature changes during surgery vary between patients. A temperature reading shows the measured state at that time; it does not, by itself, indicate the subsequent trend." | Yes, verbatim |
| 3 | "realdata fit" → "real-data fit" | The PDF and DOCX always read "real-data" (5 occurrences in the DOCX). The error came from the text extractor dropping a hyphen at a line break when section 5 was generated. Section 5 and the extracted-text file are now produced with line-end hyphens restored and every word checked against the DOCX; "realdata", "highfidelity" and "standins" no longer appear. |
| 4 | Remove the reference to NERAM_Report_Source_Audit.md | Yes; item 15 and section 3 now name the repository files directly |

**One layout change was unavoidable.** Correction 1 is about 35 words longer than the paragraph it replaces, which pushed page 1 onto a third page. No wording was cut. Instead, the text column beside the CAD render on page 1 was widened (5,350 → 6,200 twentieths of a point), which makes that render slightly smaller. Font sizes, margins, spacing and every other element are unchanged. The PDF is two A4 pages; both pages were checked visually.
