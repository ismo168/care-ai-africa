# CARE-AI Africa — Collaborative application review

A responsive, offline-capable web interface for the proposed type 2 diabetes research application in Burkina Faso. The system is designed for multiple healthcare facilities; the first prospective feasibility site will be selected separately.

**Review version only. Use fictional data.** No clinical diagnosis, prescribing, risk estimate or treatment recommendation is generated. No data are sent to a server. Not an authorized medical device or production clinical system.

## Open the application

Open `index.html` in a recent browser (Chrome, Firefox or Edge) on a computer, Android phone or tablet. This self-contained application has no external dependencies and works without an internet connection; external clinical-reference links require connectivity.

To share the running web interface, publish these files on a private authorized web server or GitHub Pages if public release is approved. On GitHub, upload the repository contents to the main branch and select Settings → Pages → Deploy from a branch → main → / (root). GitHub will show the URL when deployment completes. This package has not been published to an external site.

## Review the two user spaces

### Healthcare professional

1. Select a fictional facility and register a patient using the generated identifier.
2. Open the patient record and begin a consultation.
3. Complete six guided steps: history, measurements, complications, clinician decision, education/comprehension and follow-up.
4. Document a clinician's fictional decision and confirm review. Save the consultation.
5. View the consultation in the patient record and the simulated DHIS2 pending queue.
6. Open the guideline library and review the French-language clinical data fields.

### Patient

1. Change to the patient space.
2. Choose the education language (French, Dioula or Mooré).
3. Consult the audio catalogue and personal follow-up page.
4. The patient space displays a fixed fictional patient, CA-001; it cannot browse the professional registry. This separation models the workflow, **not an authentication or access-control mechanism**.

### Import prerecorded audio

In the healthcare professional space, open **Paramètres → Enregistrements audio**. Select a language and topic, then choose your own approved MP3, WAV, OGG or M4A file. The audio button now becomes available for that topic and language in both spaces, subject to the browser's supported codecs. Audio files stay in memory for the current session. This package contains no language recordings and does not fabricate translations. Recordings must be approved by local speakers and clinical reviewers before real use.

### Translation

The UI defaults to French. Dioula and Mooré are selectable language packs. The current fallback is French wherever reviewed translations are absent. A starter `translation-template.json` maps common French labels to French text. Replace its values with validated translations, then import it from **Paramètres → Traduction de l’interface**. The export button can export additional encountered interface labels. The template is an initial dictionary, not a complete certified translation of the application. Some clinical labels and explanatory strings remain French pending complete localization.

## Clinical reference sources

- WHO. *HEARTS-D: diagnosis and management of type 2 diabetes* (2020): https://www.who.int/publications/i/item/WHO-UCN-NCD-20.1
- Burkina Faso Ministry of Health. *Protocoles de prise en charge des maladies non transmissibles pour les médecins non spécialistes au niveau périphérique*, Module 2: Diabète sucré. https://anrp.info/wp-content/uploads/2024/12/Protocoles-de-prise-en-charge-des-maladies-non-transmissibles-pour-les-medecins-non-specialistes-au-niveau-peripherique.pdf

The references inform the proposed documentation workflow. The applicable national version, explicit decision rules, contraindications, treatment logic, safety and local validation must be confirmed before any clinical use. The app does not implement therapeutic recommendations or individual benefit–harm estimates. Neither institution nor WHO is represented as endorsing the software.

## DHIS2 pathway

Prepare future integration using the DHIS2 Tracker data model: tracked entity (patient), enrollment (diabetes programme), consultation and follow-up events, and mappings for organisation units, data elements and option sets. The review app only maintains a local in-memory queue and exports fictional JSON. It does not implement the DHIS2 API, authorization or metadata mapping, and cannot synchronize with any live DHIS2 instance.

## Screenshots

Actual browser renders, not Android screenshots. See `screenshots/` for 13 images, including the six consultation steps, desktop and mobile views.

| Access | Provider dashboard | Patient audio |
| --- | --- | --- |
| <img src="screenshots/01-access-desktop.png" width="300" alt="Access"> | <img src="screenshots/02-provider-desktop.png" width="300" alt="Dashboard"> | <img src="screenshots/08-patient-audio-desktop.png" width="300" alt="Audio"> |

## Implementation boundaries

The review application holds fictional records, the language dictionary, and selected audio files in browser memory only. Closing the tab resets the session. It has no backend, database, patient identity matching, real clinical decision engine, production access controls, audit logs, secure offline persistence, or data transfer. A local encrypted database, user management, reviewed translations, prerecorded audio packs, testable rules, valid security controls and approved clinical implementation are necessary before handling real data.

An Android build of this new interface has not been generated yet. The earlier v0.1 APK is a separate, older artifact. The web UI is intended for collaborator review before rebuilding the APK.

## Project

CARE-AI Africa — proposed collaboration in health informatics and clinical epidemiology. No publication or institutional approval is implied. Confirm licensing and partner authorizations before public repository release.
