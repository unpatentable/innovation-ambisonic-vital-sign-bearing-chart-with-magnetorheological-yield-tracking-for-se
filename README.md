# Ambisonic Vital-Sign Bearing Chart with Magnetorheological Yield Tracking for Sepsis Onset

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Predictive Analytics](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=predictive-analytics)

---

### Why We Invented This Technology
Sepsis strikes roughly 49 million people and kills about 11 million a year (GBD 2017 estimate), with around 85% of the burden in low- and middle-income countries, and every hour of delayed treatment raises the risk of death. Early-warning prediction is enclosed by proprietary EHR-bundled models (the Epic Sepsis Model runs in 800+ US hospitals), trade secrecy and vendor patents on ML sepsis-onset prediction; the search I ran confirmed the proprietary status and weak external performance but not specific patents or licence prices, so the patent share of this enclosure is unquantified. The closed models cannot be audited or cheaply recalibrated (external AUCs of 0.47-0.83, and only 7.6% of alerts true positives in one county emergency-department study), and they assume EHR infrastructure that district hospitals lack, so if nothing changes the best-resourced hospitals get mediocre black boxes and the hospitals carrying most sepsis deaths get nothing.

### The Innovation
## Abstract
This concept predicts sepsis onset hours ahead from charted vital signs and optional cheap labs, with no EHR. Each observation set is encoded like a first-order ambisonic sound field: deranged vitals act as virtual sources at fixed directions, giving a total level, a bearing and a diffuseness value. A patient state then follows this vector through a simulated magnetorheological (MR) damper. Its yield radius is set by a "field" computed from diffuseness, missing data and infection evidence. The state's position, flow rate and dissipated work drive a calibrated risk estimate. The same law runs on a printed hex chart with acetate discs, in offline integer code, or in an optional MR puck. Predictive performance is unvalidated.

## Background & Prior Work
Aggregate scores (NEWS2, qSOFA, MEWS, the UVA score for sub-Saharan Africa) sum banded derangements. They are memoryless, ignore which vitals moved together, and discriminate sepsis poorly from all-cause deterioration ([Chua 2024](https://onlinelibrary.wiley.com/doi/10.1111/jocn.17061)). Machine-learning systems (TREWScore, InSight, the Epic Sepsis Model) need dense EHR streams and are largely proprietary. Vital-sign-only ML reports lead times up to 6 h in ICU data ([Vital-SEP](https://pmc.ncbi.nlm.nih.gov/articles/PMC9566305/)), but still needs computing and gives no hand-auditable state. Critical-transition analyses of sepsis exist ([arXiv 1902.05764](https://arxiv.org/pdf/1902.05764)), as do alarm deadbands in process control.

This concept differs in three ways. It represents a patient as a directional field with an explicit coherence measure. It filters that field with a vector yield-hysteresis law whose yield is controlled by the coherence. And every step is a geometric operation a nurse can perform and an auditor can replay on paper.

## Competitive Landscape & Strategic Edge
Epic, Bayesian Health (TREWS), Dascena (InSight) and Prenosis (Sepsis ImmunoScore) compete on model capacity and EHR integration. Paper track-and-trigger charts compete on simplicity. Neither camp treats pattern direction and pattern coherence as first-class, hand-computable quantities. Neither offers a stateful trend filter that works at four-hourly sampling without electronics. Published critiques of point summation cite alarm fatigue ([SEWS vs NEWS](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12005320/)). The strategic edge here is a parameter set of about 30 numbers that fits on one printed card and can be recalibrated locally. The runtime uses no trained classifier beyond a five-term logistic readout and requires no EHR. This is a design difference, not a freedom-to-operate opinion.

## Core Concept
**Architecture.** There are three layers: (1) sound-field encoding of each observation set, (2) an MR yield tracker that carries state between observations, and (3) a calibrated readout. Inputs are HR, RR, temperature, systolic BP, SpO2 and mentation (ACVPU). Optional inputs are urine output, capillary refill, WBC and point-of-care lactate.

**Layer 1, ambisonic encoding.** Each channel is banded to an amplitude a_k ∈ {0,1,2,3} using NEWS2-style bands. Two-sided channels (temperature, HR) have separate "high" and "low" arms. Each arm is a virtual source with gain g_k at a fixed unit direction u_k on a sphere. By analogy with B-format:
- Omnidirectional level: W = Σ g_k a_k.
- Velocity vector: v = Σ g_k a_k u_k.
- Bearing: d = v/|v|.
- Diffuseness, as in Directional Audio Coding: ψ = 1 − |v|/W.

ψ = 0 means every derangement pulls one way (a focused source). ψ near 1 means contradictory scatter (a diffuse field), which is typical of artefact or unrelated isolated abnormalities. Missing channels are simply omitted. The aperture α = Σ_observed g_k / Σ_all g_k records how much of the array was heard. Summed scores retain only W. The bearing separates syndromes, for example septic patterns from haemorrhage or pain.

**Layer 2, field-controlled yield.** A scalar field is computed as B = clip(β0 + β1ψ + β2(1−α) + β3T − β4I, 0, 1).
- T = 1 when a transient confounder is flagged: exertion or a procedure within 30 min, or the first 6 h after surgery.
- I ∈ {0,1,2} counts cheap infection evidence: a suspected source, and abnormal WBC or lactate ≥ 2 mmol/L.
- Starting values, to be fitted: β = (0.3, 0.5, 0.3, 0.2, 0.15).

The yield radius copies the sub-saturation MR law (yield stress ∝ H^1.5, then saturating): ρ(B) = ρ0 + ρ1·tanh[(B/Bs)^1.5]. Starting values are ρ0 = 0.5 and ρ1 = 2.5 band-units, with Bs = 0.6. Incoherent, sparse or confounded observations therefore "magnetise" the damper and lock the state. Infection evidence demagnetises it.

Yield is anisotropic, like the compression/rebound asymmetry of a shock absorber. Let e = v_n − s be the error from the current state s, ê = e/|e|, and b the fitted sepsis bearing.
- When I ≥ 1, ρ_eff = ρ(B)[1 − κ·max(0, ê·b)], with κ = 0.4. This eases motion toward the sepsis bearing.
- When the motion retreats toward the origin (ê·s < 0), ρ_eff = ρ(B)(1 + κr), with κr = 0.5. This rule takes precedence and prevents alarm chatter.

**Tracking law.** The state s starts at the origin on admission. At observation n (time t_n):
- If |e| ≤ ρ_eff, the state is locked (pre-yield).
- Otherwise, until the next observation, s(t) = s(t_n) + [1 − exp(−(t − t_n)/τ_v)]·(|e| − ρ_eff)·ê.
- τ_v = 2 h (range 1–6 h).

This is the exact solution for a spring k in series with a Bingham element (yield force F_y, viscosity c) under a held input. In that model ρ = F_y/k and τ_v = c/k. In the limit τ_v → 0 it becomes a vector play (Prandtl–Ishlinskii) operator.

Two by-products are accumulated:
- Dissipated yield work: D ← D + ρ_eff·|Δs|. This is a monotone index of sustained, coherent derangement absorbed.
- Flow rate toward the sepsis bearing: q = (Δs·b)/Δt.

**Layer 3, readout and fitting.**
- Risk: logit P(onset within h) = θ0 + θ1(s·b) + θ2q + θ3D + θ4W, with h = 6 h (range 4–12 h).
- Time to boundary: t* = (R_a − s·b)/q for q > 0, where R_a is the alarm radius.
- Layout fit: the directions and gains (u_k, g_k) are fitted on open datasets (MIMIC-IV, eICU-CRD, PhysioNet/CinC 2019). The objective maximises the mean resultant length of bearings in the 12 h before Sepsis-3 onset, minus the mean resultant length for non-septic deteriorations (haemorrhage, cardiac, non-infective respiratory).
- Remaining scalars are fitted by penalised likelihood under an alert-rate constraint.
- Local recalibration refits only b (two angles) and θ (five numbers). An estimated 200–500 abstracted charts would suffice; this is an estimate.

**Embodiments.**
- *Paper (primary):* the horizontal (W, X, Y) projection is printed on a 5 mm hex grid, with the layout snapped to lattice vectors. Each band is a printed move, for example "RR 21–24: two cells along spoke 3". Moves are chained head-to-tail. The end cell is v, the number of cells moved is W, and ψ is read from a lookup table. One of three acetate discs (for example 5, 10 and 15 mm radius) is chosen by a B checklist and centred on the previous state mark. If v lies inside the disc, nothing moves. Otherwise the disc slides straight toward v until v touches the rim, and the centre is marked. A printed sector with amber and red arcs gives the alarm.
- *Software:* the same law in fixed-point arithmetic, offline, on a feature phone or microcontroller.
- *Optional physical MR puck:* a sealed ball-brake. A 12 mm steel ball sits in a socket with a 0.5–1 mm gap filled with MR fluid (1–10 µm carbonyl iron, 30–40 vol% in silicone oil). A dial-positioned NdFeB magnet sets the gap flux at 0–0.3 T. An elastic tether (k ≈ 0.5 N/cm) links the puck to a pin at v. Slip stops when k|e| = τ_y(B)·A_eff. With A_eff ≈ 1 cm² and τ_y ≈ 5–20 kPa, ρ ≈ 1–4 cm (an estimate from typical datasheet magnitudes). Yield is continuously variable and needs no power. Risks are sedimentation, a zero-field offset from seal friction, and temperature drift. It is therefore optional and must be calibrated against the discs.

## Physics & Logical Feasibility
The triangle inequality gives |v| ≤ W, so ψ ∈ [0,1]. The tracker is passive: a damper only dissipates energy. The state therefore never overshoots v, cannot oscillate, and ends each relaxation with |v − s| ≥ ρ_eff. D never decreases. Computation is O(K) additions per observation. The spring–Bingham equivalence makes the paper, software and puck embodiments implement one constitutive law.

Critical assumptions:
- Pre-septic derangements share a bearing that is separable from other deteriorations. This is a testable hypothesis, not an established fact.
- Charts are recorded honestly at least every 4–6 h. Deterioration that occurs entirely between observations is invisible to any chart-based method, which bounds achievable lead time.
- Sepsis-3 labels from ICU datasets may transfer imperfectly to ward and low-resource populations.

## Implementation Readiness & Key Constraints
All components are mature.
- **Year 1:** fit the layout and parameters on open datasets, downsampled to four-hourly manual-style observations. Benchmark against NEWS2, qSOFA and the UVA score on discrimination, alerts per true positive and lead time. Publish code and parameter cards.
- **Years 2–3:** run nurse usability and inter-rater studies of the hex chart. Retrospectively abstract paper charts at several low-resource hospitals.
- **Years 3–5:** run prospective silent-mode validation, then stepped-wedge evaluation.

The estimated cost is US$5–15 million, mostly for prospective studies. This is far below the ceiling.

Constraints are chart-completion time (target under 90 s, an estimate that must be measured), outcome labelling where cultures and lactate are scarce, and regulatory classification as decision support.

## Utility & Purpose
Sepsis causes roughly 49 million cases and 11 million deaths a year (Rudd et al., Lancet 2020), mostly where EHR-based prediction is unavailable. This method gives district hospitals, maternity and paediatric wards, and field clinics a stateful, pattern-aware warning for the cost of a printed sheet and three plastic discs per ward. Every alert can be replayed by hand. Clinicians see why the state moved, including which spokes contributed and whether the field locked or released it. Regulators and researchers can validate it independently. Hospitals can recalibrate it locally without a vendor.

## Potential Applications & Impact
Immediate uses are adult ward surveillance, emergency triage follow-up, postpartum and post-operative monitoring, and nurse training. Fitted variants could cover neonatal and paediatric bands. Other bearings on the same chart could flag haemorrhage or respiratory failure, turning one chart into a multi-syndrome compass.

Where earphones or a station speaker exist, bed states could be rendered as spatialised audio cues whose direction and level mirror ward position and risk. This is an optional extension.

More broadly, the diffuseness-gated yield tracker is a generic, auditable filter for sparse multichannel monitoring. Candidate domains include livestock health, water-quality surveillance and industrial condition monitoring. It also offers a transparent baseline against which opaque predictive models can be judged.

## Market/Adoption Feasibility (If Applicable)
Marginal cost per patient is the printed chart, at cents. Discs are reusable. The software has no licence or connectivity requirement. The optional puck is estimated at tens of dollars in materials.

Adoption barriers:
- Added nursing workload compared with a simple sum.
- Training.
- Ministry-level endorsement.
- The need for prospective evidence before guideline inclusion.

Enablers are existing NEWS-style banding habits, open datasets for fitting, and WHO and national sepsis initiatives seeking EHR-independent tools. Open publication of the constitutive law, layout-fitting procedure and embodiments is intended to keep the approach in the public domain.

## Risk & Counterarguments
- The bearing hypothesis may fail. Septic presentations are heterogeneous (hypothermic, afebrile, elderly, immunosuppressed), and bearings may overlap with other shock states.
- A rank-3 projection discards information that richer models exploit, so accuracy may trail ML on dense data.
- The yield lock could delay alerts when early signs are incoherent. The infection-evidence release and a hard override for any single red-band value mitigate this but do not eliminate it.
- Manual vector chaining invites arithmetic errors.
- Flags for transient confounders are subjective.
- Fitted parameters may encode biases of high-income ICU datasets.
- Freedom to operate against existing sepsis-prediction claims requires professional review.

## Open Questions & Future Research Directions
- Does a three-dimensional layout outperform the planar paper projection enough to justify two linked charts?
- Should a precedence-effect weighting be added, favouring the earliest-deranged channels when assigning bearing?
- Can second-order encoding resolve two simultaneous syndromes?
- How do τ_v and ρ interact with observation frequency, and can the field set the next observation interval?
- What is the minimal channel set (aperture) that retains useful discrimination?
- Does dissipated work D carry prognostic value independent of position?
- Can the puck's pole shape physically implement the anisotropic yield?

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art found is vital-sign-only ML with delta and cumulative-change features ([Vital-SEP](https://pmc.ncbi.nlm.nih.gov/articles/PMC9566305/)), aggregate paper scores, and critical-transition analysis of sepsis ([arXiv 1902.05764](https://arxiv.org/pdf/1902.05764)). Ambisonic/DirAC parameters and play-operator hysteresis are each established in their home fields. The three searches returned no clinical use of either. The new element is the combination: a DirAC-style diffuseness of a vital-sign field controls the yield of a vector Bingham tracker, which is executable as a disc-drag on paper. Search coverage was limited, so undiscovered overlap is possible.

## References & Prior Art Checks
Recalled, not re-verified by search:
- NEWS2 (Royal College of Physicians, 2017).
- Seymour et al., JAMA 2016 (qSOFA).
- Moore et al., BMJ Global Health 2017 (UVA score).
- Henry et al., Sci Transl Med 2015 (TREWScore).
- Wong et al., JAMA Intern Med 2021 (Epic Sepsis Model validation).
- Reyna et al., Crit Care Med 2020 (PhysioNet/CinC 2019).
- Rudd et al., Lancet 2020.
- Pulkki, J. Audio Eng. Soc. 2007 (DirAC).
- Spencer et al., J. Eng. Mech. 1997 (MR damper model).
- Ginder et al., 1996 (MR yield law).
- Brokate & Sprekels, 1996 (play operators).

**Prior art searched:**
1. Query: `sepsis early warning score hysteresis "play operator" OR "Bouc-Wen" OR "Bingham" OR "yield" filter vital signs deterioration trajectory alarm`. No hysteresis or yield-filter hits. Used:
   - [Vital-SEP](https://pmc.ncbi.nlm.nih.gov/articles/PMC9566305/)
   - [SEWS vs NEWS](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12005320/)
   - [Chua 2024](https://onlinelibrary.wiley.com/doi/10.1111/jocn.17061)
   - [JMIR 2021 review](https://www.jmir.org/2021/2/e25187/PDF)
2. Query: `ambisonic OR "directional audio coding" OR "spherical harmonic" encoding of vital signs diffuseness direction-of-arrival patient deterioration prediction`. Audio-coding results only, no clinical application. Used: [DirAC-based coder, arXiv 2503.23586](https://arxiv.org/pdf/2503.23586).
3. Query: `paper-based graphical vector polar chart vital signs trajectory sepsis early warning low-resource hospital without EHR`. No graphical vector chart found. Used:
   - [arXiv 1902.05764](https://arxiv.org/pdf/1902.05764)
   - [admission vital-sign index, PMC4360926](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4360926/)
   - [SepAl](https://arxiv.org/pdf/2408.08316)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/ambisonic-vital-sign-bearing-chart-with-magnetorheological-yield-tracking-for-sepsis-onset)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-ambisonic-vital-sign-bearing-chart-with-magnetorheological-yield-tracking-for-sepsis-onset)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-ambisonic-vital-sign-bearing-chart-with-magnetorheological-yield-tracking-for-sepsis-onset)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Ambisonic-Vital-Sign-Bearing-Chart-with-Magnetorheological-Yield-Tracking-for-Sepsis-Onset.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Ambisonic-Vital-Sign-Bearing-Chart-with-Magnetorheological-Yield-Track.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Ambisonic-Vital-Sign-Bearing-Chart-with-Magnetorheological-Yield-Tra.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/0r0eaQ6fL-cjX1zr8C1vDATofdqsZYxdJW8h4zrnCfU)
- [View Implementation Guide on Arweave](https://arweave.net/njF1ohDBDqEGHVk19pAsXAzfrRZCKvngk9TBeuv-db8)

**Suggested Citation:**
> Unpatentable.org (2026). *Ambisonic Vital-Sign Bearing Chart with Magnetorheological Yield Tracking for Sepsis Onset.* Defensive Publication Series.
> https://unpatentable.org/innovation/ambisonic-vital-sign-bearing-chart-with-magnetorheological-yield-tracking-for-sepsis-onset

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Predictive Analytics",
  "published": "2026-12-05",
  "arweave_main_tx": "0r0eaQ6fL-cjX1zr8C1vDATofdqsZYxdJW8h4zrnCfU",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "njF1ohDBDqEGHVk19pAsXAzfrRZCKvngk9TBeuv-db8",
  "value_unlocked": "$35B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
