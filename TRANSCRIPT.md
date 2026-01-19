# CARDIOLOGICA Presentation Transcript
## Dr. Joseph Ornato Demo
**Presented by:** Troy Curry, BS, NRP, FP-C, TP-C  
**Date:** January 20, 2026

---

## SLIDE 1: Title

**Content:**
- Logo: Ø∆
- **CARDIOLOGICA**
- Tagline: Mechanistic. Deterministic.
- Presented by: Troy Curry, BS, NRP, FP-C, TP-C
- January 20, 2026

**Presenter Notes:**
Welcome. Clean introduction. No tagline clutter.

---

## SLIDE 2: The Problem

**Section:** The Problem

**Headline:** "SVT" is not a diagnosis

**Content:**
- Current systems output catch-all labels
- "Wide complex tachycardia" triggers coin-flip decisions
- AI trained on inconsistent labels learns inconsistency
- No existing taxonomy enforces electrophysiologic logic

**Presenter Notes:**
Every day, medics and residents face a wide complex tachycardia and guess. Adenosine into VT. Amiodarone into SVT. The problem isn't the clinician — it's that we never gave them a framework that makes the answer determinable.

---

## SLIDE 3: The Solution

**Section:** The Solution

**Headline:** Origin-First Classification

**Content:**
Three-column layout:

**RHYTHM TAXONOMY (ROCI)**
- 35 Canonical Identities
- Question: WHAT is driving the heart?

**INTRINSICS (F-Tree)**
- 18 Feature Branches
- Question: WHAT ELSE is happening?

**PATHOGNOMONICS**
- 7 Diagnostic Domains
- Question: WHAT is KILLING the patient?

**Subtext:** The RIPTriad: Rhythm → Intrinsics → Pathognomonics

**Presenter Notes:**
I built a taxonomy that enforces origin-first logic. 35 rhythms, not garbage bins. The system establishes WHERE the impulse originates before evaluating WHAT it looks like. Wide QRS doesn't automatically mean ventricular. That's the core innovation.

---

## SLIDE 4: ROCI Traversal

**Section:** The Solution

**Headline:** Region → Origin → Class → Identity

**Content:**
Four-tier flowchart:

**REGION:**
- Supraventricular Region (SVr)
- Ventricular Region (Vr)

**ORIGIN:**
- Sinoatrial Node (SAn)
- Supraventricular Ectopic (SAe)
- AV Node (AVn)
- AV Ectopic (AVe)
- Ventricular Native (Vn)
- Ventricular Ectopic (Ve)

**CLASS:**
- Regular Automaticity
- Irregular Automaticity
- Chaotic Automaticity
- Reentry
- Triggered Activity

**IDENTITY:**
- Sinus Rhythm (SR)
- Atrial Fibrillation (AF)
- AVNRT
- ... 35 total

**Subtext:** Region determined by AV relationship, NOT QRS width

**Presenter Notes:**
Every classification follows this path. Region first — is it supraventricular or ventricular? We determine that by AV relationship, not morphology. Then origin, class, identity. Same logic for the human, same logic for the machine.

---

## SLIDE 5: Two Products

**Section:** The Solution

**Headline:** DX + AI

**Content:**
Two product cards:

**CARDIOLOGICA-DX**
- Clinical Decision Support
- What you'll see today

**CARDIOLOGICA-AI**
- Training Data Infrastructure
- The business model

**Presenter Notes:**
The framework enables two products. DX is the clinical tool — deterministic, auditable interpretation. AI is the business — device manufacturers need clean training labels. I can provide ontology-constrained ground truth. That's the revenue path.

---

## SLIDE 6: LIVE DEMO — Record 01

**Section:** Live Demo

**Headline:** Sinus Rhythm + Inferoanterior STEMI

**Content:**
**Record 01**

**ROCI:** SVr → SAn → Regular Automaticity → SR

**PATHOGNOMONICS:** STEMI — Inferoanterior Territory

**EVIDENCE CHAIN:**
- ST elevation in II, III, aVF
- Reciprocal changes in I, aVL
- Territory mapping: RCA/LCx

**Presenter Notes:**
This is a sinus rhythm with inferoanterior STEMI. The rhythm layer correctly identifies sinus. The pathognomonics layer catches the STEMI and maps the territory. Two independent analyses — rhythm doesn't contaminate ischemia detection.

---

## SLIDE 7: LIVE DEMO — Record 02

**Section:** Live Demo

**Headline:** Sinus Rhythm + LBBB (No STEMI)

**Content:**
**Record 02**

**ROCI:** Sinus Rhythm

**INTRINSICS:** LBBB detected

**PATHOGNOMONICS:** STEMI = No (Sgarbossa gate applied)

**LOGIC:**
- Standard STEMI criteria disabled
- Sgarbossa criteria applied instead
- No false positive activation

**Presenter Notes:**
This patient has LBBB. Standard STEMI criteria don't apply — the system knows that. It applies Sgarbossa criteria instead. No false positive. This is the kind of clinical logic that prevents unnecessary cath lab activations.

---

## SLIDE 8: LIVE DEMO — Record 03

**Section:** Live Demo

**Headline:** Anterior STEMI + aVR Elevation

**Content:**
**Record 03**

**STEMI:** Anterior territory

**aVR:** Elevation >1mm flagged

**Pattern:** Proximal LAD / Left Main equivalent

**CLINICAL SIGNIFICANCE:**
- High-risk pattern identified
- Requires immediate intervention

**Presenter Notes:**
Anterior STEMI with aVR elevation over 1mm — that's proximal LAD or left main equivalent. The system identifies the territory and flags the high-risk pattern. This patient needs the cath lab now, not tomorrow.

---

## SLIDE 9: LIVE DEMO — Record 04 (THE MONEY SHOT)

**Section:** Live Demo

**Headline:** Polymorphic VT with Fusion Beats

**Content:**
**WIDE COMPLEX TACHYCARDIA — 202 BPM**

**Evidence:**
- ✓ Fusion beats detected (3 candidates: 56%, 56%, 79%)
- ✓ Microsignal: 10-20Hz power confirms Vr
- ✓ QRS 150ms — wide
- ✓ Brugada sign: 100-110ms

**CLASSIFICATION:** Vr → Ve → Polymorphic → PMVT

**DETERMINABILITY:** GREEN

**Quote:** "No commercial AED detects fusion beats."

**Presenter Notes:**
This is why I built Cardiologica. Single-lead recording, wide complex tachycardia at 202 BPM. The system identifies ventricular origin through two independent methods. First, it detected fusion beats — three beats where the amplitude was 56-79% of median. That's pathognomonic for VT. Second, microsignal analysis found characteristic 10-20Hz activity in the pre-QRS window — the signature of disorganized myocardial activation. No commercial AED detects fusion beats. This is evidence-based classification, not pattern matching.

---

## SLIDE 10: Validation Numbers

**Section:** Validation

**Headline:** Validated on 2,235 records

**Content:**
**Statistics:**
- Overall Rhythm: 87.9%
- VT/VF Detection: 97.1%
- STEMI Sensitivity: 98.2%
- STEMI Specificity: 93.8%
- Microsignal WCT AUC: 0.982

**Subtext:** PhysioNet, PTB-XL, CU Database, MIT-BIH

**Presenter Notes:**
These are benchmarks against public datasets — PhysioNet, PTB-XL, CU database. 97% VT/VF detection. 98% STEMI sensitivity. The microsignal discriminator achieves 0.98 AUC for wide complex tachycardia. Rules alone, fully explainable.

---

## SLIDE 11: What Makes This Different

**Section:** Validation

**Headline:** Glass Box, Not Black Box

**Content:**
Two-column comparison:

**TRADITIONAL / AI:**
- Pattern matching
- "SVT" garbage bin
- Black box
- Probabilistic
- Morphology-first

**CARDIOLOGICA:**
- Origin-first logic
- 35 canonical identities
- Full evidence chain
- Deterministic
- AV relationship first

**Presenter Notes:**
The difference is explainability. Current systems give you an answer. I give you the answer AND the reasoning. Every classification includes the evidence chain. For regulatory approval, for clinical trust, for teaching — that matters.

---

## SLIDE 12: Honest Limitations

**Section:** Limitations

**Headline:** When we don't know, we say so

**Content:**
**Three Badges:**

**HIGH CONFIDENCE (Green)**
- Surface ECG sufficient

**REVIEW RECOMMENDED (Yellow)**
- Consider additional testing

**EP REQUIRED (Red)**
- Cannot determine from surface

**Limitations:**
- AVNRT vs AVRT → RED (requires EP study)
- Fine AF vs sinus arrhythmia on single lead → YELLOW
- WPW without manifest preexcitation → Cannot detect

**Presenter Notes:**
I'm not claiming perfection. Some things require EP study — AVNRT versus AVRT, for example. The system flags uncertainty. A RED determinability means 'I can't answer this from surface ECG.' That honesty is a feature, not a limitation.

---

## SLIDE 13: The AI Opportunity

**Section:** The Opportunity

**Headline:** AI trained on "SVT" inherits the catch-all

**Content:**
Flow diagram:

**BAD LABELS IN** → **BAD MODEL**
- "SVT"
- "Tachy"
- "Wide complex"
- Ambiguity inherited

**vs.**

**ROCI LABELS** → **CLEAN MODEL**
- Ontology-constrained
- Mechanistic clarity

**Presenter Notes:**
Device manufacturers are spending millions on AI ECG interpretation. Their models are only as good as their training labels. I can provide ontology-constrained ground truth — one label, one meaning, every time. That's the business model.

---

## SLIDE 14: The Ask

**Section:** The Ask

**Headline:** Three things

**Content:**
1. **Your honest clinical feedback**
   - Where are the gaps? What would make you not trust this?

2. **IRB guidance**
   - I don't have academic affiliation. What's the path?

3. **If you believe it's worth pursuing**
   - Introductions to people who should see this.

**Subtext:** Only if you believe in it after today.

**Presenter Notes:**
I'm not here to sell you anything. I'm here because you taught me to think systematically, and I'd like your honest feedback. Where are the clinical gaps? What would make a cardiologist not trust this? And if you think it's worth pursuing — how do I get from here to clinical validation without academic affiliation?

---

## SLIDE 15: Thank You / Contact

**Section:** The Ask

**Content:**
- **CARDIOLOGICA**
- Symbol: ØΔ
- **Thank you, Dr. O**

**Contact:**
- TC
- tc@cardiologica.ai
- (757) 550-9999
- cardiologica.med

**Footer:** Three patents pending | SARC™ (SDVOSB)

**Presenter Notes:**
End with gratitude. Professional, concise.

---

## Navigation

**Keyboard Controls:**
- ← → Arrow keys or Spacebar: Navigate slides
- F: Toggle fullscreen
- N: Toggle presenter notes
- Home/End: Jump to first/last slide

**Sections:**
1. THE PROBLEM (Slides 1-2)
2. THE SOLUTION (Slides 3-5)
3. LIVE DEMO (Slides 6-9)
4. VALIDATION (Slides 10-11)
5. LIMITATIONS (Slide 12)
6. THE OPPORTUNITY (Slide 13)
7. THE ASK (Slides 14-15)
