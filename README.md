# Provider Pre-Visit Overview

A static, provider-facing SMART on FHIR app for reviewing a selected patient's chart before an appointment. It shows patient identity, recorded problems, allergies, medication requests, immunizations, and trends for selected observations. It is a read-only overview, not clinical decision support.

## Launch instructions

1. Open the [SMART App Launcher](https://launch.smarthealthit.org/).
2. Choose **R4** as the FHIR version.
3. Choose **Provider EHR Launch** (the launcher may describe this as opening the app within a simulated EHR).
4. Use the patient selector to choose a synthetic patient and the provider selector to choose a synthetic practitioner.
5. Set the App Launch URL to:
   `https://misterharout01.github.io/Smart-App/launch.html`
6. Start the launch. If the sandbox shows an authorization or scope screen, continue with the requested access.
7. The app should open the selected patient's pre-visit overview. Confirm that the Patient section matches the patient selected in the launcher, then review the record sections, observation charts, and prescription timeline.

Opening `index.html` directly does not provide EHR patient context. Start through the launcher so `launch.html` receives the EHR's `iss` and `launch` parameters.

## Requirement 1: Working app and clear purpose

The intended user is a healthcare provider preparing for an appointment. The app gives a high-level view of the patient record and shows selected measurements over time, so the provider can orient to recorded information before meeting the patient. It does not diagnose, recommend treatment, or replace review of the full EHR chart.

The app is static HTML, CSS, and JavaScript served by GitHub Pages. It adds a patient-specific overview, history charts, and a prescription record timeline beyond a basic SMART launch.

## Requirement 2: FHIR data retrieval and use

The app uses the SMART Health IT R4 sandbox at `launch.smarthealthit.org`. The sandbox supplies synthetic test records.

After authorization, `index.html` uses `client.patient.id` from the EHR launch context. It reads that Patient and searches the same patient for:

- `Condition` for recorded problems.
- `AllergyIntolerance` for recorded allergies.
- `MedicationRequest` for prescription records and their statuses.
- `Immunization` for recorded immunizations.
- `Observation` for height (LOINC `8302-2`), blood pressure panel (`85354-9`) and systolic/diastolic components (`8480-6`, `8462-4`), HDL (`2085-9`), and LDL (`13457-7`).

Each search includes the authorized patient ID. The app follows FHIR Bundle next links, then uses Observation `effectiveDateTime` or `issued` and `valueQuantity` to show recorded values, units, dates, and trends. It uses MedicationRequest `authoredOn`, medication details, and status for the prescription timeline.

## Requirement 3: SMART workflow and settings

The app uses the SMART JavaScript client library, fhirclient 3.0.1, from the jsDelivr CDN.

- **Launch type:** Provider EHR Launch. The SMART App Launcher opens `launch.html` with the selected patient and provider in context.
- **Issuer (`iss`):** The launcher supplies the FHIR server base URL in the `iss` query parameter. The SMART client discovers the server's authorization and token endpoints from that issuer. The app does not replace it with a hard-coded issuer.
- **Launch context:** The launcher also supplies an opaque `launch` value. The SMART client carries it into authorization so the returned token can be associated with the EHR session and selected patient.
- **Client ID:** `my_web_app` identifies this public app to the sandbox. It is not a client secret and it is not an access token. This static browser app has no client secret.
- **Scopes:** `launch` requests EHR launch context; `openid` and `fhirUser` request signed-in user identity; the `patient/Patient.read`, `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Immunization.read`, and `patient/Observation.read` scopes request read access to that patient's resources.
- **Authorization start:** `FHIR.oauth2.authorize()` in `launch.html` begins the SMART authorization-code flow. The sandbox returns the browser to the app after authorization.
- **Redirect URI:** `index.html`, resolved relative to `launch.html` on this GitHub Pages site. It is the page that receives the authorization return and starts the overview.
- **Authorization completion:** `FHIR.oauth2.ready()` in `index.html` completes the SDK-managed return and token handling, then prepares the authorized client for FHIR reads.

The server may grant a different scope set from the one requested. FHIR requests should succeed only for granted scopes.

## Requirement 4: Accurate and understandable information

The overview labels values with units and dates. It formats numeric quantities to two decimal places and observation timestamps in the America/Chicago time zone. Charts show the recorded points; they do not label a trend as healthy, risky, improving, or worsening.

Missing identity details and result values display as “Not available in this record.” Empty Problems, Allergies, Medication, and Immunization sections use section-specific wording such as “No allergy information available in this record.” This means the sandbox returned no entries; it does not establish that a patient has no allergies, problems, or immunizations. A failed load is shown separately as an error. MedicationRequest status describes a prescription record and does not prove that the patient took the medication.

## Requirement 5: Responsible development

The sandbox patient records are synthetic. No real patient data should be entered or used with this demo.

The app has no backend and does not include a client secret. SMART authorization and access are handled by the browser client. FHIR access is read-only. The app clears its browser session state when the record page is left or signed out.

The optional Health Link feature encrypts the summary in the browser, then uploads the encrypted file to the public SHL demo API at `api.vaxx.link`. The link and QR payload contain the decryption key. Treat the resulting link as sensitive: anyone who obtains it can open the shared summary. This demo service and workflow are for synthetic test data, not production patient information.

Limitations include incomplete or stale sandbox records, sparse observation histories, a fixed set of observation codes, and prescription records that cannot establish medication adherence. The app is an overview and does not replace the clinician's full chart review.

## Requirement 6: Not applicable

The primary app is provider-facing, not a patient-facing record-management app. It retains an optional clinician-to-patient Health Link control; demonstrate that the intended recipient can open the link before describing that optional workflow as complete.
