# Provider Pre-Visit Overview

A static SMART on FHIR R4 app that helps a provider review a selected patient's recorded information before an appointment. It uses the SMART Health IT synthetic sandbox and GitHub Pages. The app is intended for demonstration and education. It does not make clinical decisions.

## Launch instructions

1. Open the [app home page](https://misterharout01.github.io/Smart-App/).
2. Select **Continue to SMART sign-in**. The [direct launch page](https://misterharout01.github.io/Smart-App/launch.html) also starts the flow.
3. The app uses the **SMART Health IT R4 sandbox** in **provider standalone** mode. Choose a synthetic provider and then a synthetic patient in the sandbox.
4. Review the requested access and approve it to continue. The app requests patient and user read scopes. User scopes support searching for another patient during the session.
5. The browser returns to the overview. Confirm the patient name and birth date match the selected patient. The page should show Conditions, Recent Results, Trends, Chart Review, and Medication Records.
6. To open another accessible patient, use **Find a Patient** in the left sidebar. Enter a name, select **Search Patients**, and choose a matching record. Use **Sign out and choose another patient** to restart the app's sign-in flow.

No settings need to be entered during the hosted launch. The app supplies the issuer, public client ID, scopes, and redirect URI in `launch.html`. If you have an older session, sign in again to request the current scopes.

### Hosting a copy

In the repository's **Settings → Pages**, select **Deploy from a branch**, branch **main**, and folder **/(root)**. After publication, open the repository's Pages URL. The app has no build step or backend. For a different Pages address, the SMART server's registered redirect must match the resolved `index.html` URL and the client ID must be accepted by that server.

### Reviewer launch checks

- Open the home page and confirm the sign-in link leads to the sandbox.
- Choose a synthetic provider and patient, approve access, and confirm the returned identity.
- Search for another accessible patient and confirm the chart changes to that patient.
- Check Recent Results, Trends, Chart Review, and Medication Records. Records with missing information should show an unavailable message or an empty state.
- If using the optional health link, select only the desired fields and confirm the link and QR code open the selected summary.

## Requirement 1 — Working app and clear purpose

The intended user is a provider preparing for a visit. The app brings together the selected patient's identity, conditions, measurements, allergies, immunizations, and prescription records. A sticky sidebar provides patient search and a quick view of height, body weight, and allergies.

Compared with a basic SMART starter page, the overview adds patient search, grouped conditions, dated results and trends, a medication record list, grouped immunization dates, and an optional shareable summary.

## Requirement 2 — FHIR data retrieval and use

The app connects to the SMART Health IT R4 simulator. `loadPatientRecord()` in [index.html](index.html) reads the launch patient or the patient selected from the sidebar. The sidebar uses `Patient?name=...` to find accessible patients. The selected patient ID is then included in searches for that patient's records.

| FHIR resource | How the app uses it |
| --- | --- |
| Patient | Name, gender, birth date, and calculated age |
| Condition | Groups recorded conditions by clinical status as current, past, or unavailable |
| AllergyIntolerance | Displays recorded allergies in Chart Review and the sidebar |
| Immunization | Groups records by vaccine code and shows the latest dose date with earlier dates available to expand |
| MedicationRequest | Lists prescription records with authored dates and record status |
| Observation | Shows recent values, dated history, and trends |

Observation searches use LOINC codes for height `8302-2`, body weight `29463-7`, blood pressure panel `85354-9`, systolic `8480-6`, diastolic `8462-4`, HDL `2085-9`, and LDL `13457-7`. The app reads blood pressure components or separate readings. HDL and LDL appear together under Cholesterol with separate labels.

The `search()` and `requestResourceHistory()` functions in [index.html](index.html) build patient-filtered searches and follow Bundle next links. `requestObservations()` retrieves the coded measurements, and `displayObservations()` and `renderObservationTrends()` prepare the results. The app uses FHIR reads and searches for chart data.

## Requirement 3 — SMART workflow and settings

[launch.html](launch.html) builds the issuer URL from the SMART Health IT R4 simulator settings. The public client ID is `my_web_app`, and the redirect URI is `index.html`, resolved relative to the launch page.

The app loads fhirclient 3.0.1 from jsDelivr. `FHIR.oauth2.authorize()` starts the standalone authorization flow using the issuer, client ID, scopes, and redirect URI. The SDK discovers the server's SMART configuration. After approval, the browser returns to `index.html`. `FHIR.oauth2.ready()` handles the authorization response and token exchange and provides the authorized client for FHIR requests.

The requested scopes include the following.

- `launch/patient` requests patient context during launch.
- `openid` and `fhirUser` request identity information for the signed-in user.
- `patient/Patient.read`, `patient/Condition.read`, `patient/AllergyIntolerance.read`, `patient/MedicationRequest.read`, `patient/Immunization.read`, and `patient/Observation.read` request access to the launch patient's records.
- The corresponding `user/...` read scopes request access on behalf of the signed-in provider. They support patient search and chart switching. The server determines which records and scopes are granted.

The app uses the patient ID from the launch context or the sidebar selection for each chart. The full scope string is in [launch.html](launch.html).

## Requirement 4 — Accurate and understandable information

Results show recorded values, units, and dates when available. Numeric values use two decimal places. Timestamp displays use America/Chicago time, including the applicable standard or daylight time abbreviation. Trends show recorded measurements and date ranges.

Missing values are described as unavailable in the record. Conditions with unclear status remain in a separate group. A missing allergy record does not establish that a patient has no allergies. Prescription status and authored date do not establish current medication use or a pharmacy fill date. Immunizations marked not done or entered in error are excluded from the latest dose calculation.

The sandbox may contain incomplete or outdated records. Confirm important details with the patient and the clinical record.

## Requirement 5 — Responsible development

Use synthetic sandbox data only. The app runs in the browser, and the public client ID is not a secret. The repository contains no client secret. The SMART SDK manages the authorization response in the browser. The app clears its saved browser session when leaving the record page or selecting its sign-out link.

The app has no backend, clinical validation, or decision support. Its display depends on the server's available records and granted access. External libraries and the optional sharing service are third-party dependencies. This demonstration is unsuitable for real patient data.

## Requirement 6 — Kill the Clipboard

This is not applicable as this application is not directly patient facing. The **SMART Health Link** section lets the user select result types and chart sections, then create a link and QR code for the selected summary. Name, gender, and birth date are always included. The browser creates the shared summary and uploads an encrypted file to the public SHL demo service at `api.vaxx.link`. The link opens the external viewer.

The generated link contains the key needed to open the summary. Anyone with the link can view its contents. Use synthetic data only. The feature demonstrates how a selected summary could reduce repeated entry during a visit.

## Files

| File | Purpose |
| --- | --- |
| [launch.html](launch.html) | Starts the standalone SMART launch |
| [index.html](index.html) | Displays the overview and requests FHIR data |
| [health.html](health.html) | Confirms that the static page is served |
| [.nojekyll](.nojekyll) | Configures static GitHub Pages publishing |
