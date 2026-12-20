# 🚑 Emergency & Urgent Care Health Summary (SMART on FHIR)

A patient-facing SMART on FHIR R4 web app that helps Emergency Department and Urgent Care patients retrieve their clinical record, review urgent triage risks, complete structured waiting-room check-in, and share an encrypted **International Patient Summary (IPS)** via a **SMART Health Link (SHL)** QR code. It runs as static files on GitHub Pages against the SMART Health IT R4 sandbox, which holds synthetic patients only.

- **App (Launch):** https://russodem.github.io/Smart-App-ED-Urgent-Care/launch.html
- **Repository:** https://github.com/russodem/Smart-App-ED-Urgent-Care

---

## Launch instructions

| Item | Value |
|---|---|
| **First URL to open** | https://russodem.github.io/Smart-App-ED-Urgent-Care/launch.html |
| **Sandbox** | SMART Health IT R4 sandbox (`launch.smarthealthit.org`). No external launcher setup is needed: `launch.html` already contains the sandbox settings. |
| **Launch mode** | Patient standalone launch (sandbox launch type `3`). |
| **Settings to enter** | None. All configuration is public and already in `launch.html` (see Requirement 3). |

### Steps

1. Open the first URL above (`launch.html`). The page displays `"Starting patient sign-in…"` and redirects to the SMART Health IT R4 sandbox.
2. On **Patient Login**, choose any synthetic patient (try both an **adult** and a **pediatric** patient to see the age-adaptive UI) and select **Login**.
3. On **Authorize App Launch**, review the requested read-only permissions and select **Approve**.
4. The browser returns to `index.html`. **Success:** the page titled **Emergency & Urgent Care Summary** displays the patient's name, **Patient Identity**, **Waiting Room Check-In**, clinical cards (Allergies, Active Medications, Problems, Social History, Family History, Immunizations, Recent Visits, Vital Signs, Recent Labs), and **Sign out** in the top right.
5. Test the waiting-room check-in: enter a chief complaint, tap symptom onset/NPO chips, tap a pain score (or switch between **Numbers 0–10** and **Visual Faces**, or toggle **Non-verbal / Unable to self-report** to trigger the FLACC alert), and tap **Confirm All Meds Accurate** or **Confirm Allergies Accurate**.
6. Scroll to the bottom, choose which sections to include under **Share Emergency & Urgent Care Summary**, and select **Create SMART Health Link QR**. You can scan the QR code, copy the `shlink:/` link, or expand **Inspect generated IPS FHIR Document Bundle (JSON)** to view the discrete FHIR resources.
7. Select **Sign out** in the top-right corner to clear `sessionStorage` and reset the page.

`health.html` (`https://russodem.github.io/Smart-App-ED-Urgent-Care/health.html`) confirms the static site is being served. If sign-in shows an error, close the tab and start again from Step 1.

---

## Requirement 1: Working app and clear purpose

- **Who it is for:** Patients checking into an Emergency Department (ED) or Urgent Care clinic (and parents/guardians checking in pediatric patients), as well as the triage nurses who receive their summary.
- **What problem it addresses:** Acutely ill or injured patients are routinely handed paper clipboards and asked to recall complex medication lists, allergies, recent visits, and medical history from memory—information that already exists electronically in their health record.
- **What the user can do:**
  - View a **Triage Highlights Banner** that automatically surfaces high-criticality allergies, high-alert medications (from a curated keyword list that includes anticoagulants and antiplatelets, insulin and metformin, opioids, digoxin, amiodarone, epinephrine, and nitroglycerin) including patient-reported stops, recent ED visits (within 14 days), critical vitals (Stage 2 BP, low SpO₂, fever), outdated pediatric weights (> 30 days), and FLACC pain assessment flags.
  - Complete a structured **Waiting Room Check-In** (chief complaint, symptom onset, NPO status, age-adaptive pain assessment with custom clinical SVG **Visual Faces** or **0–10 NRS** + Pain Quality & Location, pregnancy possibility, preferred pharmacy, medical interpreter request, and pediatric check-in fields for age < 18).
  - Use a discreet, non-printing **"Request to speak with nurse alone"** toggle for private 1:1 safety/abuse/trafficking screening.
  - Verify active medications with one tap (**Confirm All Meds Accurate**, or individual *Still taking / Stopped* buttons), confirm pertinent negatives (*No Known Allergies*, *No Active Meds*, *No Active Conditions*), and add missing allergies, OTCs, social history, and ED-pertinent family history.
  - Selectively choose which clinical sections to share and generate an encrypted **SMART Health Link (SHL)** QR code and International Patient Summary (IPS) JSON bundle, without creating unencrypted local downloads or printouts.
- **Changes from the starter app:** The starter app retrieved a patient's problems, allergies, medications, and results and displayed them as an unformatted list with no formatting or design. This version adds a responsive clinical triage dashboard, eight FHIR resource types, automatic allergy deduplication, 2-year history drawers, plain-language context notes, masked sensitive IDs, age-adaptive pediatric/adult pain scales (FLACC / Visual Faces / NRS), one-tap medication and allergy verification, discreet safety flagging, selective SHL sharing, and discrete flowsheet-ready FHIR output. A raw list is hard for a stressed patient or a nurse with limited time to use, so these changes let the patient verify their own record and hand triage one summary, turning the app from a chart viewer into a triage handoff tool.

---

## Requirement 2: FHIR data retrieval and use

**Sandbox:** `https://launch.smarthealthit.org/v/r4/sim/…/fhir` (FHIR R4, synthetic data).

| Resource | Requests (all `GET`) | Used for |
|---|---|---|
| `Patient` | `client.patient.read()` (`Patient/{id}`) | Identity header, age/pediatric logic, preferred language, emergency contacts, masked sensitive IDs, and deceased status |
| `Observation` (Vitals) | `Observation?patient={id}&category=vital-signs&_sort=-date&_count=100` | Vital Signs table (BP, HR, RR, Temp, SpO₂, Height, Weight with automatic kg conversion, BMI) and triage alerts |
| `Observation` (Labs) | `Observation?patient={id}&category=laboratory&_sort=-date&_count=100` | Recent Labs table (last 2 years) and expandable Older Labs drawer |
| `Observation` (Social) | `Observation?category=social-history&_sort=-date&_count=50` | Social History card (smoking status, lifestyle, SDOH) |
| `AllergyIntolerance` | `AllergyIntolerance?_count=100` (with `patient={id}` fallback) | Deduplicated Allergies card, criticality/reaction badges, and triage alerts |
| `MedicationRequest` | `MedicationRequest?patient={id}&_count=100` | Active Medications card, dosing instructions, triage-banner flags for high-alert medications, and patient verification |
| `Condition` | `Condition?patient={id}&_count=100` | Problems & Active Conditions card with plain-language patient notes |
| `FamilyMemberHistory` | `FamilyMemberHistory?_count=100` (with `patient={id}` fallback) | Pertinent Family History card |
| `Encounter` | `Encounter?_sort=-date&_count=100` (with `patient={id}` fallback) | Recent Visits card (last 2 years), Older Visits drawer, and 14-day recent ED visit alert |
| `Immunization` | `Immunization?patient={id}&_count=100` | Immunizations card (last 2 years) and Older Immunizations drawer |

- **How the resources relate:** Every clinical resource links back to the authorized patient via its `patient` or `subject` reference (`Patient/{id}`). After `client.patient.read()` returns the active `Patient` resource, `fetchAllClinicalData(client, patientId)` executes all clinical queries in parallel using that exact patient ID so only that patient's data is retrieved and displayed.
- **Code:** All FHIR requests and rendering live in `index.html`: `fetchAllClinicalData()`, `fetchWithFallback()`, `fetchResourceArray()`, `extractBundleResources()`, `renderObservations()`, `renderAllRecentLabs()`, `renderAllergies()`, `renderMedications()`, `renderConditions()`, `renderSocialHistory()`, `renderFamilyHistory()`, `renderEncounters()`, `renderImmunizations()`, and `renderTriageHighlights()`.

---

## Requirement 3: SMART workflow and settings

**Library:** `fhirclient.js` v3.0.1, loaded from jsDelivr (`https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js`).

| Component | In this app |
|---|---|
| **Launch type** | **Patient standalone launch**, started by opening `launch.html`. Launch type `3` (patient standalone) is encoded in `launchOptions` inside `sandboxIss`. Because `launch/patient` is requested, the sandbox prompts the user to select a patient during login and returns that patient context with the token. |
| **FHIR server base URL (`iss`)** | `sandboxIss`, constructed as `https://launch.smarthealthit.org/v/r4/sim/{base64url(launchOptions)}/fhir`. `FHIR.oauth2.authorize()` fetches `{iss}/.well-known/smart-configuration` to discover the server's authorization and token endpoints automatically. |
| **Client ID** | `ed-urgent-care-summary` — publicly identifies this application to the authorization server. It is not a secret. Because this is a browser-based public client with no client secret, **PKCE** (set to `pkceMode: "required"` in `launch.html`) protects the authorization code exchange. An **access token** is separate: a short-lived credential issued only after user sign-in and approval. |
| **Scopes** | `launch/patient` requests patient context at login. `openid fhirUser` identifies the signed-in user. `patient/Patient.read`, `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Immunization.read`, `patient/Observation.read`, `patient/Encounter.read`, and `patient/FamilyMemberHistory.read` grant read-only access to the signed-in patient's clinical sections. The server may grant fewer scopes than requested; a denied or failed resource does not stop the rest of the dashboard from loading. Allergies, medications, and conditions then show a message asking the patient to tell the triage nurse; vitals, social history, family history, and visits show an error banner. Immunizations and labs do not show a separate error and fall back to their "none recorded" message. |
| **Redirect URI** | `index.html`, resolved by `fhirclient` to `https://russodem.github.io/Smart-App-ED-Urgent-Care/index.html`. The authorization server redirects the browser here with `?code=…&state=…`; it must match the registered redirect URI so authorization codes are never sent to an untrusted URL. |
| **Starting authorization** | `launch.html` clears `sessionStorage` and calls `FHIR.oauth2.authorize({ clientId, scope, pkceMode, redirectUri, iss })`. The library performs SMART discovery, generates the PKCE `code_verifier`/`code_challenge` and `state`, stores them in `sessionStorage`, and redirects the browser to the authorization endpoint. |
| **Completing authorization** | `index.html` calls `FHIR.oauth2.ready()`. It validates `state`, exchanges the authorization `code` + PKCE `code_verifier` at the token endpoint for an access token, and returns an authorized `client`. Every subsequent `client.patient.read()` and `client.request()` automatically sends `Authorization: Bearer {access_token}` to the FHIR server. |

**Flow:** `launch.html` → SMART discovery & redirect → Sandbox patient login & scope approval → Redirect to `index.html?code=…&state=…` → `FHIR.oauth2.ready()` exchanges code for access token → Authorized FHIR `GET` requests → Dashboard render. See the [Diagram](#diagram) below.

---

## Requirement 4: Accurate and understandable information

- **Plain-language presentation:** Clinical terms for common medications, conditions, and labs include brief, plain-language subnotes (e.g., *"Blood thinner (anticoagulant) to prevent blood clots"*, *"3-month average blood sugar level"*). Vitals and labs display color-coded status badges (*Normal*, *Elevated*, *High*, *Low*, *Fever*).
- **Safe handling of missing data (pertinent negatives):** An empty allergy, medication, or condition list is **never** automatically labeled "No Known Allergies" or "No Active Meds." Instead, it displays an unverified dashed box stating *"No allergies listed in this record — tap 'Confirm No Allergies' if accurate, or add one below."* The confirmation button is always shown on the Allergies card (**Confirm No Allergies** when none are listed, **Confirm Allergies Accurate** when entries exist). When the patient taps it, the button turns green and reads "✓ Confirmed at Check-In," and an empty list is then labeled "Patient-Verified at Check-In: No Known Allergies (NKA)." Only when the chart contains an explicit SNOMED NKA code or the patient actively taps the confirmation button does it show as verified. The one exception is a failed allergy load: the card says allergies could not be loaded, hides the button, and asks the patient to tell the triage nurse.
- **Graceful error & empty states:** Missing individual fields display `"Not recorded"` or `"—"`. If a specific FHIR query fails or lacks scope (`401`/`403`), the rest of the summary remains usable. For allergies, medications, and conditions, a failed load is never shown as "none on file": the card says the information could not be loaded and asks the patient to tell the triage nurse. Vitals, social history, family history, and visits show a plain-language error banner.
- **Data limitations:** Displayed records reflect only what exists in the connected FHIR server (sandbox synthetic data) and are not clinically verified until reviewed by a clinician. Queries are capped at the most recent 100 entries per resource type, and items older than 2 years are tucked into expandable drawers to keep triage scannable.

---

## Requirement 5: Responsible development

- **Synthetic data:** The app connects exclusively to the SMART Health IT R4 sandbox, which contains synthetic patient data only. **Do not enter real Protected Health Information (PHI).**
- **Secret protection:**
  - **No stored secrets:** This repository contains no passwords, API keys, client secrets, or tokens. The app operates as a public OAuth 2.0 client protected by PKCE.
  - **Ephemeral session storage:** Access tokens stay in `sessionStorage` (managed by `fhirclient.js`), are never written to `localStorage` or the repo, and are cleared on **Sign out**.
  - **Data minimization & masking:** Sensitive identifiers (SSN, Driver's License, Passport) are masked by default on screen and omitted from the shared summary (name, birth date, and contact details are still included), local Print/PDF export is omitted to avoid leaving unencrypted copies behind, and the SMART Health Link's 256-bit AES-GCM key stays in the `#shlink:/…` URL fragment rather than being sent to web servers.
  - **External lookups & runtime dependencies:** Optional **Find Nearby** pharmacy search (OpenStreetMap Overpass API, 15-mile radius), **RxTerms** / **Drug Ingredients** autocomplete (NLM Clinical Tables), and **Barcode Scanner** (OpenFDA NDC lookup plus a live `zxing-wasm` WebAssembly fallback loaded from jsDelivr CDN) run on demand; **Voice Dictation** uses the browser's native Web Speech API.
- **Limitations:**
  - Read-only against the FHIR server (patient-entered check-in updates are packaged into the SMART Health Link IPS bundle rather than written back to the EHR).
  - Uses the public SHL demonstration server (`api.vaxx.link`) without a passcode; a production deployment would host encrypted payloads on a HIPAA-compliant server with optional passcode protection and configurable expiration.
  - Plain-language medication/condition notes cover common high-frequency items and are not an exhaustive drug reference.
  - **Desktop barcode scanning:** Fixed-focus laptop webcams and glare can make thin 1D strips harder to read than mobile rear cameras; the scanner automatically falls back to `zxing-wasm` on a cropped horizontal strip and keeps manual NDC/UPC entry directly beneath the preview.

---

## Requirement 6: "Kill the Clipboard" feature

- **What information it uses and shares:** Combines the patient's FHIR R4 clinical summary (filtered by the patient's **Choose what to share** checkboxes) with their waiting-room check-in inputs, medication/allergy verifications, and patient-reported items.
- **How it works:** Because the SMART sandbox does not implement `Patient/$summary`, `buildIPSBundle()` assembles a FHIR Document `Bundle` (International Patient Summary) in the browser. `createHealthLink()` encrypts the JSON bundle client-side using the Web Crypto API (`AES-256-GCM` JWE), uploads the ciphertext to the SHL demo server, and renders a scannable QR code and copyable `shlink:/` link that opens in the SMART Health Link viewer (`viewer.tcpdev.org`).
- **How it reduces repeated data entry:** Instead of hand-writing medications, allergies, conditions, and intake questions on paper forms, the patient verifies their existing electronic record with a few taps and hands triage a single scannable QR code.
- **Discrete FHIR mapping for future EHR flowsheet ingestion:** Patient-entered check-in data is emitted both as human-readable narrative (for standard SHL viewers) and as discrete, coded FHIR resources tagged `PATIENT-ENTERED` (`status: preliminary`) so a receiving EHR can map them into triage flowsheets pending nursing verification:
  - **Pain:** Adult 0–10 NRS (`LOINC 72514-3`), Visual Faces (`LOINC 38221-8`), Pain Quality (`LOINC 32419-4`), Pain Location (`bodySite`), and Under Age 3 / Non-Verbal FLACC flag (`LOINC 38213-5`).
  - **Coded Patient-Added Meds & Allergies:** Patient-added medications map to discrete `MedicationRequest` resources with **RxNorm (`RXCUI`)** codes via NLM RxTerms or **NDC** (+ RxCUI) codes via OpenFDA barcode scanning; patient-added drug allergies map to `AllergyIntolerance` with **RxNorm (`RXCUI`)** codes via NLM Drug Ingredients.
  - **Intake:** Chief Complaint (`10154-3`, with optional browser Web Speech API voice dictation), Symptom Onset (`85585-8`), Last Oral Intake / NPO (`67517-3`), Pregnancy Status (`82810-3` + SNOMED CT), Interpreter Needed (`54588-9`), Preferred Pharmacy (discrete `Organization` with `name`, `address`, and `telecom` when geolocated), Pediatric Accompanied By (text-coded `Observation`), Last Fever/Pain Med PTA (`MedicationStatement`), and Hydration / Wet Diapers (text-coded `Observation`).
  - **Social & Family History:** Tobacco (`72166-2`), Alcohol (`11331-6`), Substance Use (`11343-1`), Housing (`71802-3`), and `FamilyMemberHistory` (`v3-RoleCode`).
  - **Discreet Safety Flag:** Non-printing `Flag` resource (`category: safety`) when the patient requests to speak with the nurse alone.
- **What currently works vs. planned improvements:** Currently works end-to-end for browser-side IPS assembly, selective sharing, AES-256-GCM encryption, QR generation, and JSON inspection (with a graceful fallback preview if the external demo SHL server is unavailable). Planned improvements include direct EHR flowsheet ingestion via SMART Health Link scanning, passcode-protected SHLs, and write-back support where EHRs permit patient-submitted `QuestionnaireResponse` or `Observation` resources.

---

## Files

| File | Purpose |
|---|---|
| `launch.html` | Starts patient standalone sign-in with `FHIR.oauth2.authorize()`. |
| `index.html` | OAuth redirect target and complete app: triage banner, identity, waiting-room check-in, clinical cards, IPS builder, and SMART Health Link QR generator. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Tells GitHub Pages to serve static files as-is. |
| `README.md` | Launch instructions and credential documentation (Requirements 1–6). |

## Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Patient
    participant Launch as launch.html (GitHub Pages)
    participant Auth as SMART sandbox (auth)
    participant App as index.html (GitHub Pages)
    participant FHIR as SMART Health IT R4 FHIR
    participant SHL as SHL server (api.vaxx.link)

    Note over Patient,FHIR: SMART on FHIR Sign-In
    Patient->>Launch: Open launch.html
    Launch->>Auth: FHIR.oauth2.authorize() (discovery + PKCE redirect)
    Patient->>Auth: Sign in (sandbox patient) & approve read-only scopes
    Auth-->>App: Redirect to index.html?code=...&state=...
    App->>Auth: FHIR.oauth2.ready() (exchange code + code_verifier)
    Auth-->>App: access_token + patient context

    Note over Patient,FHIR: Clinical Summary & Triage Dashboard
    App->>FHIR: GET Patient/{id} (Bearer token)
    FHIR-->>App: Patient resource
    App->>FHIR: Parallel GET: Observation (vitals/labs/social), AllergyIntolerance, MedicationRequest, Condition, FamilyMemberHistory, Encounter, Immunization
    FHIR-->>App: FHIR R4 Bundles
    App->>App: Deduplicate allergies, compute triage alerts & apply age-adaptive pain scale (FLACC / Faces / NRS)
    App-->>Patient: Render Triage Highlights, Check-In & Clinical Dashboard

    Note over Patient,SHL: Waiting Room Check-In & SMART Health Link
    Patient->>App: Complete check-in, verify meds/allergies, select sections & click Create SMART Health Link QR
    App->>App: Assemble IPS Document Bundle (with discrete LOINC/SNOMED check-in resources)
    App->>App: Encrypt Bundle via Web Crypto API (AES-256-GCM JWE + random 32-byte key)
    App->>SHL: POST /api/shl { passcode: "", exp }
    SHL-->>App: { id, url, managementToken }
    App->>SHL: POST /api/shl/{id}/file (Authorization: Bearer managementToken, body: JWE)
    SHL-->>App: 200 OK
    App->>App: Build SHL payload { url, key, v: 1, label } (key stays in # fragment)
    App-->>Patient: Viewer link, scannable QR code & IPS JSON preview
    Patient->>App: Click Sign out (wipes sessionStorage)
```

*Client-side barcode decoding (`BarcodeDetector` / `zxing-wasm` fallback) and OpenFDA NDC lookup run locally during check-in before IPS bundle assembly.*

## Publishing your own copy

1. Fork this repository, keeping `.nojekyll` at the root.
2. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, and save.
3. After 1–2 minutes, open `https://<owner>.github.io/<repo>/launch.html`.

*References: [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [International Patient Summary](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://docs.smarthealthit.org/smart-health-links/)*
