# 🚑 Emergency & Urgent Care Health Summary (SMART on FHIR)

A patient-facing SMART on FHIR R4 web app that pulls a patient's clinical record from the SMART Health IT sandbox, highlights urgent triage risks, captures structured waiting-room check-in data, and generates an encrypted **SMART Health Link (SHL)** QR code for no-clipboard check-in.

- **🚀 Launch Live App (Patient Sign-In):** https://russodem.github.io/Smart-App-ED-Urgent-Care/launch.html
- **🎥 YouTube Demo Video (6–8 min):** *(Paste your YouTube link here before submitting)*
- **🩺 Hosting Health Check:** https://russodem.github.io/Smart-App-ED-Urgent-Care/health.html

## ⚡ Quick Start: How to Launch (Reviewer Guide)

1. Click **[Launch Live App](https://russodem.github.io/Smart-App-ED-Urgent-Care/launch.html)**.
2. You will be redirected to the **SMART Health IT R4 Sandbox**. Pick any synthetic patient (try both an **adult** and a **pediatric** patient to see the age-adaptive UI) and click **Login**.
3. On the authorization screen, click **Approve** to grant read-only access.
4. Once redirected to `index.html`, you can:
   - Review the **Triage Highlights Banner**, **Vital Signs**, **Recent Labs**, **Medications**, **Allergies**, **Social History**, **Family History**, and **Recent Visits**.
   - Test the **Waiting Room Check-In** chips (tap a pain score > 0 to reveal Pain Quality & Location, or toggle *"Request to speak with nurse alone"*).
   - Tap **Confirm All Meds Accurate** or **Confirm Allergies Accurate**, or add a patient-reported allergy, OTC medication, social history, or family history item.
   - Scroll to the bottom, choose which sections to share, and click **Create SMART Health Link QR** to generate the QR code and inspect the discrete FHIR IPS Bundle JSON.
5. Click **Sign out** in the top-right corner when finished to clear the session.

## 🌟 Highlights

- **Standalone SMART on FHIR R4 Launch:** Sign in as a patient against the SMART Health IT R4 sandbox with read-only scopes—zero manual chart entry.
- **Triage Highlights Banner:** Automatically flags high-criticality allergies, high-alert medications (anticoagulants, insulins, opioids) including patient-reported stops, recent ED visits (within 14 days), critical vitals (Stage 2 BP, low SpO₂, fever), and outdated pediatric weights.
- **Waiting Room Check-In ("Kill the Clipboard"):** Captures chief complaint, symptom onset, NPO status, discrete pain score/quality/location, pregnancy possibility, preferred pharmacy, and medical interpreter requests.
- **Pediatric Adaptations (Age < 18):** Automatically switches to a visual **Wong-Baker FACES** emoji pain scale, converts weights to kilograms with a 30-day recency check, and reveals pediatric triage fields (accompanied by, last fever/pain med PTA, and hydration/wet diapers for age < 5).
- **Discreet Safety Screening:** Includes a low-profile *"Request to speak with nurse alone"* toggle that never prints on paper and transmits silently inside the encrypted SMART Health Link as a FHIR `Flag` for private 1:1 triage screening.
- **One-Tap Verification & Quick-Add:** Patients can confirm all active meds at once (or flag individual meds as *Still taking / Stopped*), verify pertinent negatives (No Known Allergies, No Active Meds/Conditions), and add missing allergies, OTCs, social history, and ED-pertinent family history.
- **Selective Sharing & Encrypted SMART Health Link:** Patients choose exactly which sections to share before generating an AES-256-GCM encrypted International Patient Summary (IPS) QR code and link.
- **Plain Static Files & Privacy-First:** No framework, no build step, no backend, and zero `localStorage` caching. Runs directly on GitHub Pages and clears all session data on sign-out.

## ℹ️ Overview

Emergency Department and Urgent Care check-ins often require patients to repeatedly fill out paper clipboards while acutely ill or in pain. This app demonstrates a patient-centered, interoperable alternative: the patient authenticates with their health record in the waiting room, verifies their chart in seconds, adds structured intake details, and hands triage a single scannable **SMART Health Link** QR code (or clean printed summary).

### How it works

- **Sign-in (`launch.html`):** Starts a patient standalone OAuth2 launch using `fhirclient` (`FHIR.oauth2.authorize()`) against the SMART Health IT R4 sandbox with read-only scopes for `Patient`, `AllergyIntolerance`, `Condition`, `MedicationRequest`, `Immunization`, `Observation`, `Encounter`, and `FamilyMemberHistory`.
- **Clinical Dashboard (`index.html`):** Fetches live FHIR R4 resources in parallel, deduplicates repeated allergy entries, surfaces plain-language context notes for common meds/conditions/labs, masks sensitive identifiers (SSN, Driver's License, Passport) until unmasked, and tucks records older than 2 years into expandable drawers.
- **Browser-Assembled IPS:** Because the sandbox does not implement `Patient/$summary`, `index.html` assembles a FHIR Document `Bundle` (International Patient Summary) directly in the browser, filtered by the patient's **Choose what to share** checkboxes.
- **Encrypted SMART Health Link:** Encrypts the IPS bundle client-side using the Web Crypto API (`AES-256-GCM` JWE), uploads the encrypted payload to the public SHL demo server, and renders a scannable QR code and copyable `shlink:/` URI. The 256-bit decryption key stays inside the link/QR code—never stored unencrypted on the server.
- **Flowsheet-Ready Discrete Mapping:** Every patient-entered waiting-room response is emitted both as human-readable narrative (for standard SHL viewers) and as discrete, LOINC/SNOMED-coded FHIR resources tagged `PATIENT-ENTERED` so a receiving EHR can map them into triage flowsheets as pending nursing verification.

## 🗺️ Discrete FHIR Mapping (Flowsheet-Ready)

| Check-In Field | FHIR Resource | Standard Code (LOINC / SNOMED / RoleCode) |
|---|---|---|
| **Chief Complaint** | `Observation` | LOINC `10154-3` (Chief complaint narrative) |
| **Symptom Onset** | `Observation` | LOINC `85585-8` (Symptom onset) |
| **Last Ate / Drank (NPO)** | `Observation` | LOINC `75275-8` (Last oral intake) |
| **Adult Pain Score (0–10)** | `Observation` | LOINC `72514-3` (Pain severity 0–10 NRS) |
| **Pediatric Pain Score (FACES)** | `Observation` | LOINC `38221-8` (Wong-Baker FACES pain rating scale) |
| **Pain Quality & Location** | `Observation.component` / `bodySite` | LOINC `38214-3` (Pain quality) + `bodySite` |
| **Pregnancy Possibility** | `Observation` | LOINC `82810-3` + SNOMED CT (`77386006`, `60001007`, `102874004`) |
| **Interpreter Needed** | `Observation` | LOINC `54588-9` (`valueBoolean`) |
| **Preferred Pharmacy** | `Organization` | `type: prov` (Preferred Pharmacy) |
| **Discreet 1:1 Safety Request** | `Flag` | Category `safety` (non-printing silent triage alert) |
| **Peds: Accompanied By** | `Observation` | LOINC `75274-1` (Accompanied by) |
| **Peds: Last Fever/Pain Med PTA** | `MedicationStatement` | Status `completed` + dose/time note |
| **Peds: Wet Diapers / Hydration** | `Observation` | LOINC `80317-1` (Urine output / hydration) |
| **Social History (Patient-Entered)** | `Observation` (`social-history`) | LOINC `72166-2` (Tobacco), `11331-6` (Alcohol), `11343-1` (Substances), `71802-3` (Housing) |
| **Family History (Patient-Entered)** | `FamilyMemberHistory` | HL7 `v3-RoleCode` (`MTH`, `FTH`, `SIB`, `CHILD`) |

## 📁 Files

| File | Purpose |
|---|---|
| `index.html` | App dashboard, OAuth2 redirect target, waiting-room check-in form, IPS bundle builder, and SMART Health Link QR generator. |
| `launch.html` | Patient standalone SMART on FHIR launch page. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check to verify GitHub Pages deployment. |
| `.nojekyll` | Tells GitHub Pages to serve all static files as-is without Jekyll processing. |
| `README.md` | Project documentation, reviewer launch guide, and FHIR mapping reference. |

## ⬇️ Installation

This app is 100% static HTML/CSS/JavaScript with no build step or backend required. To host your own copy:

1. Fork or clone this repository with `index.html`, `launch.html`, `health.html`, and `.nojekyll` at the root.
2. In GitHub, go to **Settings → Pages → Build and deployment**, select **Deploy from a branch**, choose `main` and `/(root)`, and click **Save**.
3. Once deployed, open `https://<owner>.github.io/<repo>/health.html` to confirm hosting works, then open `launch.html` to sign in.

**Requirements:**
- A modern web browser with Web Crypto API support over HTTPS (GitHub Pages provides HTTPS automatically) or `localhost`.
- Network access to the SMART Health IT R4 sandbox (`launch.smarthealthit.org`), jsDelivr CDN (`fhirclient`, `qrcodejs`), and the public SHL demo server.

## ✍️ Author

Built by **@russodem** to explore patient-centered interoperability, clinical triage workflows, and "Kill the Clipboard" check-in experiences using SMART on FHIR, IPS, and SMART Health Links.

## ⚠️ Disclaimer & Contributing

This is an educational and prototyping demo connected to public synthetic sandbox data (**Synthea / SMART Health IT**). **Do not enter real patient information (PHI).** Suggestions, clinical workflow feedback, and pull requests are welcome!
