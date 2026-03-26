# Industry Addendum — Healthtech

## Who This Is For

Use this addendum alongside the core layer prompts when your idea operates in health, healthcare, medical, wellness, or life sciences — including digital health tools, clinical decision support, patient-facing apps, hospital or clinic software, pharmaceutical information, mental health tools, fitness and nutrition products that make health claims, or any product intended to influence health-related decisions.

Healthcare is the most safety-critical software category. Errors in financial software cost money. Errors in healthcare software can harm or kill people. The regulatory framework reflects this — and so does the liability exposure.

---

## Layer 01 — Policy Additions

**NHS supplier requirements**  
Any product sold to the NHS must comply with the NHS Data Security and Protection Toolkit (DSPT), complete a Data Security and Protection Assessment, and meet NHS Digital's Clinical Safety standards (DCB0129 for manufacturers, DCB0160 for deployers). These requirements take 3–12 months to satisfy and require dedicated clinical safety and information governance resource.

**App store health app policies**  
Apple and Google have specific policies for apps that qualify as medical devices, make health claims, or handle health data. Apps that make diagnostic claims, treatment recommendations, or that connect to medical devices must comply with additional review requirements. Apps that qualify as Software as a Medical Device (SaMD) may be rejected or removed if they haven't obtained the relevant regulatory approval.

**NHS app library**  
Listing on the NHS App Library requires passing the NHS Digital Assessment Questions (DAQ) — a rigorous review covering safety, clinical effectiveness, data protection, technical security, and usability. This is not a quick process, but it provides access to NHS staff and patient audiences.

---

## Layer 02 — Compliance & Legal Additions

**Medical Device Regulation**  
This is the most important question for any healthtech product to answer first: *Is this product a medical device?*

In the UK (post-Brexit), the MHRA regulates medical devices under the UK Medical Devices Regulations 2002 (as amended). In the EU, the EU Medical Device Regulation (EU MDR 2017/745) applies.

**Software as a Medical Device (SaMD)** is software that is intended to be used for a medical purpose without being part of a hardware medical device. The key test is *intended purpose* — if the product is intended to diagnose, prevent, monitor, treat, or alleviate disease, injury, or disability, it is likely a SaMD.

Examples that ARE likely medical devices:
- An app that analyses symptoms and suggests diagnoses
- Software that interprets ECG readings
- A tool that recommends medication dosages
- An app that helps clinicians identify deteriorating patients
- Mental health apps that diagnose or treat conditions (rather than just supporting wellbeing)

Examples that are likely NOT medical devices:
- General wellness apps (step counting, sleep tracking without clinical claims)
- Administrative software for healthcare organisations
- Communication tools used in healthcare settings
- Educational content about health topics

**If the product is a medical device:**  
- Requires UKCA marking (UK) and/or CE marking (EU)
- Requires registration with the MHRA
- Requires a Quality Management System (ISO 13485)
- Requires a Clinical Evaluation Report demonstrating safety and performance
- Higher risk classifications (Class IIa, IIb, III) require involvement of a UK Approved Body / EU Notified Body
- Clinical investigations may be required

This process takes 12–36 months and significant capital investment. Many healthtech ideas die here — not because the idea is wrong, but because the regulatory pathway is incompatible with available resources.

**NHS Data Standards — FHIR and HL7**  
Any product that exchanges clinical data with NHS systems must support NHS interoperability standards, particularly HL7 FHIR R4. Building FHIR-compliant data models from day one is significantly easier than retrofitting them later.

**Health Data — UK GDPR and the Data Security and Protection Toolkit**  
Health data is special category data under UK GDPR, requiring explicit consent or another specific lawful basis for processing. The NHS DSPT is an annual self-assessment framework that any organisation processing NHS patient data must complete. Failure to achieve the DSPT standard prevents access to NHS systems and data.

**Caldicott Principles**  
Any organisation handling patient data in the NHS context is expected to comply with the Caldicott Principles — a set of standards for handling patient information with confidentiality and respect. These are not statutory requirements in isolation but form the expected standard of care.

**Mental Health Act and Duty of Care**  
Products that interact with users who may be experiencing mental health crises must address duty of care obligations. If a product becomes aware that a user is at risk of harming themselves or others, what is the product's obligation? This is not just a legal question — it requires clinical governance, clear escalation pathways, and staff training. Failure to address it is both an ethical and legal risk.

**Clinical Safety Standards — DCB0129 / DCB0160**  
These MHRA-endorsed standards require manufacturers (DCB0129) and deployers (DCB0160) of health IT to conduct clinical risk assessments, identify hazards, and implement mitigations. Non-compliance is a barrier to NHS procurement and, increasingly, a liability risk in private healthcare.

---

## Layer 03 — Market Additions

**NHS procurement is unlike any other market**  
The NHS is the fifth-largest employer in the world and the largest in Europe. It is also one of the most complex procurement environments in the world. Key features:

- Procurement decisions are made at different levels (NHS England, Integrated Care Boards, individual Trusts) and the same product may require separate procurement processes at each level
- Framework agreements (NHS SBS, Crown Commercial Service, G-Cloud) provide preferred routes to market — products not on frameworks face longer procurement cycles
- NHS procurement is subject to public contract regulations — contracts above threshold values require competitive tender
- Clinical evidence requirements are high — procurement committees expect peer-reviewed evidence, not just customer testimonials
- Implementation timelines are long — 18–36 months from first contact to rollout at a significant Trust is not unusual

**Private healthcare market**  
The UK private healthcare market (BUPA, AXA, Nuffield, Spire, etc.) is smaller but faster to procure. Private hospitals and clinics operate on commercial timelines more similar to other B2B SaaS environments. However, they have high data security standards and often require clinical evidence before adoption.

**Direct-to-Consumer (DTC) health**  
DTC health products avoid NHS procurement but face different challenges: consumer willingness to pay for health management tools is lower than clinical willingness-to-pay, App Store health policies add review friction, and the line between wellness and medical device regulation is difficult to navigate without regulatory counsel.

---

## Layer 05 — Customer Additions

**The clinical champion vs the budget holder**  
In NHS and private hospital settings, the clinical champion (a doctor, nurse, or allied health professional who uses and advocates for the product) and the budget holder (typically a directorate manager, CIO, or CCIO) are almost always different people. The clinical champion's enthusiasm is necessary but not sufficient — they typically do not have budget authority.

The procurement pathway in a typical NHS Trust involves:
1. Clinical champion identifies and advocates for the product
2. IT/digital team conducts a technical security assessment
3. Information Governance team reviews data protection compliance
4. Clinical Safety Officer reviews DCB0129 documentation
5. Finance/procurement team evaluates commercial terms
6. Executive sign-off for contracts above a certain threshold

At each stage, the process can stall or fail for reasons unrelated to clinical value. Build this timeline into any NHS go-to-market plan.

**Clinical workflow integration**  
Healthcare professionals are among the most time-pressured professionals in any workforce. Any product that adds to their cognitive load, requires workflow changes, or isn't integrated into their existing systems faces high abandonment risk. The most successful clinical software either integrates directly into the Electronic Patient Record (EPR) systems clinicians already use (EMIS, SystmOne, Epic, Cerner) or is so clearly superior to the existing workflow that the friction is justified.

---

## Additional Kill Tests Specific to Healthtech

**The medical device test**  
*"Does this product diagnose, prevent, monitor, treat, or alleviate a disease, injury, or disability? If yes, the MHRA medical device regulatory pathway applies. Does the available timeline and capital cover that pathway?"*

This is the most important question in healthtech. If the answer is yes and the resources aren't available, the product cannot be built as described.

**The clinical safety test**  
*"What is the worst-case clinical harm if this product gives incorrect information or fails? Who bears liability for that harm? Is there a clinical safety management system in place that addresses this?"*

Products that influence clinical decisions without adequate safety management are not just regulatory non-compliant — they are ethically indefensible.

**The NHS procurement reality test**  
*"If this product is intended for NHS adoption, what is the realistic timeline from first engagement to signed contract at a single NHS Trust? Is that timeline compatible with the available runway?"*

If the honest answer is 18–24 months and the runway is 12 months, the GTM strategy is incompatible with the business timeline.
