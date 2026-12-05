# NERAM Industry Project Report — extracted text

Text extracted with pdftotext -layout from NERAM_Industry_Project_Report.pdf (revision 3, 5 Dec 2026). Images are described at the end.

```
    NERAM
    Forecasting each patient’s intraoperative temperature signal with a thermal digital twin, linked to a
    proposed clinician-supervised, four-channel warming system
    Project report for the Digital Twin Challenge partner booklet · December 2026 · Proof-of-concept, not a medical device


Team: Saiyugan Jegan, Suchita Venkatesh, Neharikaa M, Shreehan S Nayak · College of Engineering Guindy, Anna University, Chennai

   From watching a patient’s temperature to anticipating where it is heading. NERAM aims to give the anaesthesia
   team an earlier, patient-specific view of thermal risk, with the clinician always in charge.
The clinical problem
General anaesthesia blunts the body’s ability to regulate its own
temperature. Heat that is normally held in the core spreads out
towards the arms and legs, and the cool operating room keeps
drawing heat away. Without active warming, a fall of one to two
degrees Celsius is common, and perioperative hypothermia is
associated with complications such as wound infection, impaired
clotting and a greater need for transfusion [1].
The fall is gradual and differs between patients, so it is often
noticed only once a low reading has appeared, and warming is                          CAD of the hand and foot warming modules and the bedside
adjusted in response to what has already been measured.                               controller, placed in the NERAM Unity viewer. The mannequin, room
                                                                                      and surgeon are illustrative stand-ins; nothing has been
NERAM asks a focused question: could a model that learns from                         manufactured.
one patient’s own readings point to a likely decline early enough
to act on it? So far the answer is an engineering one, not a clinical
one.
How NERAM works: three connected layers




Figure: the NERAM chain. Chips show each layer’s maturity today; all layers share one replay format that the viewer plays back.
Inside the twin. A patient-specific state-space model is updated                      Why look 20–60 minutes ahead? Temperature drifts
as each one-minute reading arrives, tracking a smooth trend plus                      slowly. A forecast that carries honest uncertainty opens
a level that can occasionally jump. Each minute it reports an                         a window to consider warming before the next readings
estimate with its uncertainty, forecasts at +20, +30 and +60                          confirm a decline. The forecast is a prediction, not a
minutes with 80 % and 95 % intervals, the probability of falling                      measurement.
below a threshold, and flags for likely artefacts. It also says when                  A note on the signal. We call the input a patient
it should not be trusted.                                                             temperature signal because the probe site in the
Inside the controller. A sustained forecast risk can open a capped                    development data is not established; we do not treat it
predictive-warming state, but the heat each channel receives is                       as core temperature.
set from the current estimate, never from the forecast. An
unreliable twin stops automatic warming.


References: [1] Sessler DI. Perioperative thermoregulation and heat balance. Lancet. 2016;387:2655–64. [2] Lee H-C, Park Y, Yoon SB, et al. VitalDB, a high-
fidelity multi-parameter vital signs database in surgical patients. Sci Data. 2022;9:279.
What makes the approach interesting
• Forecasting for one patient, not a population curve. The model learns from that patient’s own readings, attaches
  uncertainty to every forecast and separates probable artefacts from real change.
• Forecasts that agree with themselves. Intervals and threshold probabilities come from one predictive distribution; on
  synthetic data the probabilities match a 200,000-draw Monte Carlo check.
• Forecast to trigger, feedback to dose. The forecast can only open a capped warming state; the dose comes from the
  current estimate and module limits.
• Safety designed in layers. A proposed firmware-free hardware cutoff, MCU firmware limits with a watchdog, and
  supervisory fault handling; each lower layer is designed to cut power without the layers above. None is built yet.
• One view of the whole chain. The Unity viewer lines up signal, forecast, controller decisions and channel commands on a
  3D model, so anyone can see why the system acted as it did.
Where the work stands
 Component                 What exists today                                                                         Maturity
 Digital twin              Robust state-space filter (Gaussian-sum, GPB2) in Python with a per-minute                Verified on synthetic data. The real-
                           export. Checks pass on synthetic data: closed-form limit, Monte Carlo agreement,          data fit has not yet succeeded, so no
                           no use of future data.                                                                    real-data accuracy is claimed.
 Data pipeline             VitalDB [2]: 4,456 development and 1,100 frozen, untouched held-out cases;                Development stage. An earlier
                           final-test protocol still a draft. The first real-data fit failed: 0.1 °C rounding        model did worse than carrying the
                           collapsed the noise estimates and 161 training cases were empty after excluding           last value forward and was replaced.
                           each case’s last 30 min. A fix is written, not yet approved or run.
 Controller                Python version (MATLAB/Simulink unavailable): 7 states, 14 transitions, latched           Simulated, with hardware stand-ins
                           faults. 18 simulated test cases pass; a 19th awaits a real-data twin file.                and an assumed warming response.
 Hardware                  Paper design: STM32 Nucleo-G474RE, 24 V heater bus with separate 5 V logic,               Not built. Heater power, trip
                           PWM drivers, current sensing, two NTC sensors per module, three safety layers,            thresholds and cost are still to be
                           one-channel KiCad schematic.                                                              sourced.
 CAD                       Hand and foot modules (liner, heater film, insulation, shell, sensor pockets,             Designed and rendered; not
                           straps), wrist display concept, bedside controller.                                       manufactured.
 Viewer                    Unity 6 project and standalone Windows app; project checks 94 pass, 0 fail, 13            Software verified. Replays synthetic
                           warnings (11 CAD stand-ins, 2 pending CSV files); off-Unity tests 79 pass, 1              scenarios; not a live monitor.
                           ignored; Unity Test Runner not run.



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


Potential applications                                                Where a collaboration could take NERAM next
After further engineering, clinical review, validation                 • Prototyping: bench-test one supervised channel, then four.
and regulatory assessment, NERAM could support:                        • Embedded electronics: sensors, drivers, current sense, cutoff.
 • temperature-risk forecasting as decision support;                   • Thermal testing: heater-to-skin lag, sensor accuracy, limits.
 • research on personalised thermal management;                        • Clinical expertise: thresholds, workflow, where forecasts help.
 • testing of modular, zone-wise warming;                              • Data and evaluation: datasets, protocols, monitor links.
 • integration studies with theatre monitors.                          • Regulatory guidance: a path towards a medical device.
The aim is earlier awareness and one patient-specific
view for the team; none of this is demonstrated yet.


Team and roles: Saiyugan Jegan (lead; digital twin, integration, Unity viewer) · Suchita Venkatesh (supervisory controller) · Neharikaa M (CAD) · Shreehan S
Nayak (hardware architecture). College of Engineering Guindy, Anna University, Chennai.
Project repository: github.com/shreehannayak/neram-thermal-digital-twin · Contact: Saiyugan Jegan, 9a34saiyuganjegan@gmail.com
```

## Images in the PDF (not captured by text extraction)

- **Page 1, right of "The clinical problem":** CAD render of a patient mannequin wearing hand and foot warming modules, with the bedside controller, shown in the NERAM Unity viewer.
- **Page 1, full-width diagram:** [Input: patient temperature signal from the monitor, 1/min — chip "synthetic demo"] → [1 Digital twin: estimate ± uncertainty; forecasts +20/30/60 min; 80 % and 95 % intervals; P(below threshold); artefact flags, validity — chip "verified (synthetic)"] → [2 Controller: 7 states, latched faults; forecast can trigger, estimate sets the dose; clinician start, stop and reset override — chip "simulated"] ⇄ commands / telemetry ⇄ [3 Warming: CH1 L hand · CH2 R hand · CH3 L foot · CH4 R foot; 2 sensors per module; 24 V bus, PWM drive; 3 safety layers — chip "paper design + CAD"]. Below: band "Unity replay viewer — replays every layer in 3D · visualisation only".
- **Page 2, bottom left:** screenshot of the Unity viewer replaying a simulated controller test case.

Layout: A4, exactly 2 pages, white background, navy headings, teal accents, Calibri body text.
