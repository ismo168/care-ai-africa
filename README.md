# CARE-AI Africa

**Digital Clinical Decision Support and Local-Language Health Literacy**

## 1. Project Overview

CARE-AI Africa is a multilingual, offline-capable digital health research application designed to support type 2 diabetes management, clinical decision-making workflows and health literacy in primary healthcare settings in Burkina Faso.

The application is designed for multiple healthcare facilities. An initial healthcare facility will be selected for feasibility assessment and pilot implementation.

## 2. Access the Application

**[Open CARE-AI Africa – Interactive Web Application](https://ismo168.github.io/care-ai-africa/)**

**[GitHub Repository](https://github.com/ismo168/care-ai-africa)**

The web application is intended for collaborative review by researchers, healthcare professionals, software developers and language specialists.

The online interface will be accessible once GitHub Pages deployment is completed.

Alternatively, download the repository and open `index.html` using Chrome, Firefox or Edge on a computer, smartphone or tablet.

**Current status:** Research and collaborative review version. Use fictional patient data only. The application does not generate clinical diagnoses, prescriptions, risk estimates or therapeutic recommendations.

## 3. Application Interfaces

### Healthcare Professional Space

- Healthcare facility selection.
- Patient registration and identification.
- Electronic patient records.
- Structured diabetes consultation.
- Documentation of clinician decisions.
- Patient education and comprehension assessment.
- Follow-up planning.
- Simulated DHIS2 synchronization queue.
- Clinical reference library.

The consultation workflow includes six steps:

1. Medical history.
2. Clinical measurements.
3. Assessment of complications.
4. Documentation of clinical decisions.
5. Patient education and comprehension.
6. Follow-up planning.

### Patient Space

- Diabetes awareness and education.
- Local-language audio catalogue.
- Personal follow-up information.
- Language selection.
- Accessible interface for users with limited literacy.

The current patient interface uses a fixed fictional patient, CA-001. Separation between the professional and patient spaces represents the intended workflow, not a validated authentication or access-control system.

## 4. Local-Language Health Literacy

The application is designed to support three languages:

| Language | Interface | Prerecorded audio |
|---|---|---|
| French | Available | Import supported |
| Dioula | Selectable; translation pending | Import supported |
| Mooré | Selectable; translation pending | Import supported |

French is currently used as the default language when validated translations are unavailable.

### Prerecorded Audio

Healthcare professionals and authorized project contributors can import prerecorded audio through:

**Paramètres → Enregistrements audio**

Supported formats include MP3, WAV, OGG and M4A, depending on browser compatibility.

Planned educational topics include:

- Understanding diabetes.
- Healthy nutrition.
- Physical activity.
- Treatment adherence.
- Recognition of warning signs.
- Follow-up and prevention of complications.

Audio recordings must be reviewed by clinical experts and local-language speakers before implementation.

No prerecorded language content is included in the current package. Imported audio remains available during the current browser session only.

### Translation Resources

The repository includes `translation-template.json`, which provides an initial dictionary for interface localization.

Validated translations can be imported through:

**Paramètres → Traduction de l’interface**

Complete linguistic and cultural validation remains necessary.

## 5. Clinical Reference Framework

The proposed clinical decision support component will be informed by international and national clinical guidelines.

### World Health Organization

WHO. HEARTS-D: Diagnosis and management of type 2 diabetes (2020).

https://www.who.int/publications/i/item/WHO-UCN-NCD-20.1

### Burkina Faso National Guidelines

Ministry of Health. Protocoles de prise en charge des maladies non transmissibles pour les médecins non spécialistes au niveau périphérique. Module 2: Diabète sucré.

[Access the national clinical guidelines](https://anrp.info/wp-content/uploads/2024/12/Protocoles-de-prise-en-charge-des-maladies-non-transmissibles-pour-les-medecins-non-specialistes-au-niveau-peripherique.pdf)

These references inform the proposed clinical documentation workflow.

Explicit clinical decision rules, treatment algorithms, contraindications and safety mechanisms must be reviewed and validated before implementation.

The current application does not provide automated therapeutic recommendations. Reference to these guidelines does not imply institutional endorsement.

## 6. DHIS2 Interoperability

CARE-AI Africa is designed to support future interoperability with national health information systems, particularly DHIS2 Tracker.

The proposed integration includes:

- Tracked entities for patient registration.
- Diabetes programme enrollment.
- Consultation and follow-up events.
- Organisation unit mapping.
- Data element and option set mapping.
- Offline data collection.
- Secure synchronization when connectivity becomes available.

The current version provides a simulated synchronization queue and fictional JSON export.

Live DHIS2 API integration, authentication, metadata mapping and data synchronization have not yet been implemented.

## 7. Application Screenshots

### Access Interface

![Access Interface](screenshots/01-access-desktop.png)

### Healthcare Professional Dashboard

![Healthcare Professional Dashboard](screenshots/02-provider-desktop.png)

### Patient Audio and Health Education

![Patient Audio Interface](screenshots/08-patient-audio-desktop.png)

Additional desktop and mobile screenshots, including the six consultation steps, are available in the [screenshots directory](screenshots/).

These screenshots represent actual browser renders of the web application, not an Android APK.

## 8. Technical Architecture

### Current implementation

- HTML5.
- CSS.
- JavaScript.
- Responsive desktop and mobile interfaces.
- Offline-capable, self-contained web application.
- Temporary in-memory data management.
- JSON import and export.
- Local audio playback.

### Planned implementation

- Android mobile application.
- Secure local database.
- Offline data persistence.
- Authentication and role-based access.
- Validated clinical decision support engine.
- DHIS2 REST API integration.
- Secure data synchronization.
- Audit logs and data protection mechanisms.

## 9. Development Roadmap

### Phase 1 — Collaborative Review

- [x] Web application interface.
- [x] Healthcare professional space.
- [x] Patient space.
- [x] Structured consultation workflow.
- [x] Audio import functionality.
- [x] Translation import functionality.
- [x] Simulated DHIS2 workflow.
- [ ] Collaborative usability review.

### Phase 2 — Clinical and Linguistic Validation

- [ ] Review of national and WHO guidelines.
- [ ] Clinical decision rules development.
- [ ] Clinical safety assessment.
- [ ] Dioula translation and validation.
- [ ] Mooré translation and validation.
- [ ] Prerecorded audio production and validation.

### Phase 3 — Technical Development

- [ ] Secure local database.
- [ ] Authentication and access control.
- [ ] DHIS2 interoperability.
- [ ] Android application development.
- [ ] APK generation and testing.

### Phase 4 — Research and Field Evaluation

- [ ] Ethics and regulatory approvals.
- [ ] Healthcare facility selection.
- [ ] Healthcare professional training.
- [ ] Feasibility assessment.
- [ ] Usability and acceptability evaluation.
- [ ] Clinical safety and implementation evaluation.

## 10. Collaborative Review

Contributors are invited to review:

- Clinical workflow and consultation steps.
- Relevance of collected clinical information.
- User interface and navigation.
- Patient education content.
- Local-language accessibility.
- Clinical safety requirements.
- DHIS2 interoperability requirements.
- Feasibility in primary healthcare settings.

Feedback can be submitted through [GitHub Issues](https://github.com/ismo168/care-ai-africa/issues).

Additional review documents:

- [Review Checklist](REVIEW_CHECKLIST.md)
- [Test Report](TEST_REPORT.md)
- [Translation Template](translation-template.json)

## 11. Data Protection and Clinical Safety

The current application is intended exclusively for research preparation and collaborative review.

- Use fictional patient data only.
- No patient data are transmitted to a server.
- Records are temporarily held in browser memory.
- Closing the application resets the session.
- No production authentication or secure data persistence is implemented.
- No automated clinical diagnosis or treatment recommendation is generated.

The application is not an authorized medical device or production clinical system.

Clinical validation, security assessment, ethical approval and applicable regulatory authorization are required before real-world clinical implementation.

## 12. Android Application

The current web interface will inform the development of a future Android application.

An Android APK corresponding to this updated interface has not yet been generated. The earlier v0.1 APK is a separate development artifact.

## 13. Research and Collaboration

CARE-AI Africa is a proposed interdisciplinary research initiative combining:

- Health informatics.
- Digital health.
- Artificial intelligence.
- Clinical epidemiology.
- Digital health literacy.
- Local-language technologies.
- Implementation research.
- Health information systems.

## 14. Project Initiator

**Ismaila OUEDRAOGO, PhD**

Researcher in Medical Informatics and Digital Health

Université Nazi Boni, Burkina Faso

Research profile, publications and datasets:

https://ismo168.github.io/blog/

## 15. License

Apache License 2.0.

Third-party clinical references, audio recordings and translation resources remain subject to their respective licensing and authorization requirements.

No institutional endorsement or formal research partnership is implied. Partner authorizations and applicable licensing requirements must be confirmed before public release.
