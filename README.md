# Provider Pre-Visit Overview

A static SMART on FHIR app for providers preparing for an appointment. It opens after provider and patient selection in the SMART sandbox and shows recorded chart context, recent measurements, measurement history, immunizations, and prescription records.

The app is an overview, not clinical decision support. Confirm chart details and medication use with the patient.

## Set up GitHub Pages

The app is made from static files and has no build step or backend.

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for GitHub Pages to publish the site.

The published app launch page is:

`https://misterharout01.github.io/Smart-App/launch.html`

## Launch the app

1. Open `https://misterharout01.github.io/Smart-App/launch.html`.
2. The app sends you to the SMART Health IT R4 sandbox.
3. Choose a synthetic provider from the provider list.
4. Choose a synthetic patient from the patient list.
5. Review and approve the app's read-access request.
6. Confirm that the patient name in the overview matches the patient you selected.

A successful launch shows the selected patient's identity, recent results, measurement charts and tables, chart context, and prescription record timeline. To switch patients, use **Sign out and choose another patient**; the sandbox will show the provider and patient choices again. There is also the option to find a patient file by searching for their name using the search box in the top left corner.

## Use the overview

- **Recent results** shows the latest available height, blood pressure, HDL, and LDL values with units and dates.
- **Measurements over time** shows recorded values by date. Use the time-range menu to filter the chart and table. Exact values are listed beneath each chart.
- **Chart context** shows recorded problems, allergies, medications, and immunizations.
- **Prescription record timeline** shows MedicationRequest records and statuses. These are prescription records; they do not confirm what the patient currently takes.
- **Create secure link** lets you check which result types and chart sections to include, then encrypts only those selections and makes a QR code. Name, gender, and birth date are always included so the shared record is identifiable.
- Use **Sign out and choose another patient** to return to the SMART sandbox and select a provider and patient again. Use the section links near the patient banner to jump through the overview.

## Sandbox and access settings

The app uses the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/), which supplies synthetic records. The issuer is set in `launch.html` to the SMART Health IT R4 sandbox. The standalone provider launch presents the provider and patient choices in the sandbox; the app does not contain a hard-coded patient ID.

The app includes fhirclient 3.0.1 from jsDelivr. In `launch.html`, `FHIR.oauth2.authorize()` starts the SMART authorization-code flow. `launch.html` sets `iss` to the SMART Health IT R4 sandbox and calls `FHIR.oauth2.authorize()` with the standalone provider and patient scopes. The sandbox displays provider selection, patient selection, and its authorization screen, then returns the browser to `index.html`. There, `FHIR.oauth2.ready()` prepares the authorized client for FHIR requests.

The public client ID is `my_web_app`. It identifies the app to the sandbox; it is not a client secret or access token. There is no client secret in this static app. The redirect URI is `index.html`, resolved relative to the launch page.

Requested scopes are:

- `launch/patient` asks the sandbox to present patient selection during the standalone provider launch.
- `openid fhirUser` for signed-in provider identity.
- `patient/Patient.read`
- `patient/AllergyIntolerance.read`
- `patient/Condition.read`
- `patient/MedicationRequest.read`
- `patient/Immunization.read`
- `patient/Observation.read`

The app requests read access only. Patient-context scopes limit clinical reads to the patient chosen during sign-in. No FHIR resources are created or updated.

## Data shown and limitations

The app reads Patient, Condition, AllergyIntolerance, MedicationRequest, Immunization, and Observation resources for the selected patient. For Observation history, it requests height (LOINC `8302-2`), blood pressure panel (`85354-9`) and systolic/diastolic components (`8480-6`, `8462-4`), HDL (`2085-9`), and LDL (`13457-7`). Searches use the selected patient ID and follow FHIR Bundle pagination. To switch patients, start a new standalone SMART sign-in, or enter the new patient's name into the search box on the upper left-hand corner of the current patient profile. The sandbox asks for provider and patient selection before returning to the app.

Values are displayed with units and two decimal places. Observation timestamps are formatted in the America/Chicago time zone. Charts describe recorded data; they do not label measurements healthy, risky, improving, or worsening.

“Not available in this record” means that value was not returned in the available data. “No allergy information available in this record” does not mean the patient has no allergies. A load error is shown separately. Records in the sandbox can be incomplete, stale, or sparse. MedicationRequest records cannot establish medication adherence.

## Privacy and sharing

No real patient data should be entered or used with this demo. The app has no backend and does not include a client secret. SMART authorization state is handled in the browser and cleared when the record page is left or signed out.

The secure-link feature includes only the checked result types and chart sections. Patient identity is reduced to name, gender, and birth date; other Patient fields such as addresses, contact details, and identifiers are left out. The app encrypts the selected summary in the browser and uploads the encrypted file to the public SHL demo API at `api.vaxx.link`. The generated link and QR payload include the decryption key. Treat the link as sensitive: anyone who obtains it can open the shared summary. Use this feature only with synthetic sandbox data.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Receives the EHR launch context and starts SMART authorization. |
| `index.html` | Shows the provider overview and handles authorized FHIR reads. |
| `health.html` | Checks that static GitHub Pages hosting is working. |
| `.nojekyll` | Lets GitHub Pages serve the files as-is. |
