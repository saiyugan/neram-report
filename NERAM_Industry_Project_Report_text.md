# NERAM Industry Project Report — extracted text

Revision 6 (5 Dec 2026). Text extracted from NERAM_Industry_Project_Report.pdf in reading order with pdftotext; hyphens that the extractor drops at line ends were restored, and every word was checked against the DOCX source. Images are described at the end. Revision 5 (approved) remains in this repository's history at commit ce82c8c.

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

## Images in the PDF (not captured by text extraction)

- **Page 1, right of "The clinical problem":** CAD render of a patient mannequin wearing hand and foot warming modules, with the bedside controller, shown in the NERAM Unity viewer.
- **Page 1, full-width diagram:** [Input: patient temperature signal from the monitor, 1/min — chip "synthetic demo"] → [1 Digital twin: estimate ± uncertainty; forecasts +20/30/60 min; 80 % and 95 % intervals; P(below threshold); artefact flags, validity — chip "verified (synthetic)"] → [2 Controller: 7 states, latched faults; forecast can trigger, estimate sets the dose; clinician start, stop and reset override — chip "simulated"] ⇄ commands / telemetry ⇄ [3 Warming: CH1 L hand · CH2 R hand · CH3 L foot · CH4 R foot; 2 sensors per module; 24 V bus, PWM drive; 3 safety layers — chip "paper design + CAD"]. Below: band "Unity replay viewer — replays every layer in 3D · visualisation only".
- **Page 2, bottom left:** screenshot of the Unity viewer replaying a simulated controller test case.

Layout: A4, exactly 2 pages, white background, black-and-white design, Calibri body text.
