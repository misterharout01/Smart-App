# Provider Pre-Visit Overview

A static SMART on FHIR app for providers preparing for an appointment. It opens with the patient selected in the EHR or SMART App Launcher and shows recorded chart context, recent measurements, measurement history, and prescription records.

The app is an overview, not clinical decision support. Confirm chart details and medication use with the patient.

## Set up GitHub Pages

The app is made from static files and has no build step or backend.

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for GitHub Pages to publish the site.

The published app launch page is:

`https://misterharout01.github.io/Smart-App/launch.html`

## Launch the app with a patient

Use the SMART App Launcher so the app receives an EHR launch context. Opening `index.html` or `launch.html` directly does not select a patient.

1. Open the [SMART App Launcher](https://launch.smarthealthit.org/).
2. Select **R4** as the FHIR version.
3. Select **Provider EHR Launch**.
4. Choose a synthetic patient and a synthetic provider from the selectors.
5. Enter this value in **App Launch URL**:
   `https://misterharout01.github.io/Smart-App/launch.html`
6. Start the launch. Continue through any sandbox authorization screen.
7. Confirm that the patient name in the overview matches the patient selected in the launcher.

A successful launch shows the selected patient's identity, recent results, measurement charts and tables, chart context, and prescription record timeline. If the app says it did not receive a selected patient, return to the launcher, select a patient, and start a new launch.

## Use the overview

- **Recent results** shows the latest available height, blood pressure, HDL, and LDL values with units and dates.
- **Measurements over time** shows recorded values by date. Use the time-range menu to filter the chart and table. Exact values are listed beneath each chart.
- **Chart context** shows recorded problems, allergies, medications, and immunizations.
- **Prescription record timeline** shows MedicationRequest records and statuses. These are prescription records; they do not confirm what the patient currently takes.
- **Create secure link** encrypts a patient summary and makes a QR code. Open the secure link or scan the QR code to view it.
- Use **Choose another patient** to open a dropdown of the provider's available records and switch charts without signing out or relaunching. Chart access depends on the sandbox granting the provider-level read scopes. Use the section links near the patient banner to jump through the overview.

## Sandbox and access settings

The app uses the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/), which supplies synthetic records. The selected patient context comes from the EHR launch; the app does not contain a hard-coded patient ID.

The app includes fhirclient 3.0.1 from jsDelivr. In `launch.html`, `FHIR.oauth2.authorize()` starts the SMART authorization-code flow. The launcher provides the FHIR server issuer (`iss`) and an opaque `launch` value. The library discovers the server's authorization configuration and handles the return to `index.html`. There, `FHIR.oauth2.ready()` prepares the authorized client for FHIR requests.

The public client ID is `my_web_app`. It identifies the app to the sandbox; it is not a client secret or access token. There is no client secret in this static app. The redirect URI is `index.html`, resolved relative to the launch page.

Requested scopes are:

- `launch` for EHR launch context.
- `openid fhirUser` for signed-in user identity.
- `user/Patient.read` for searching and opening patients available to the signed-in provider.
- `user/AllergyIntolerance.read`
- `user/Condition.read`
- `user/MedicationRequest.read`
- `user/Immunization.read`
- `user/Observation.read`

The app requests read access only. User-level scopes allow the app to search provider-accessible patient records and read the selected chart; they are broader than patient-context scopes. The authorization server must support and grant them. If the sandbox rejects those scopes, the in-app patient search will report that it is unavailable and a new EHR launch may be needed. No FHIR resources are created or updated.

## Data shown and limitations

The app reads Patient, Condition, AllergyIntolerance, MedicationRequest, Immunization, and Observation resources for the selected patient. For Observation history, it requests height (LOINC `8302-2`), blood pressure panel (`85354-9`) and systolic/diastolic components (`8480-6`, `8462-4`), HDL (`2085-9`), and LDL (`13457-7`). Searches use the selected patient ID and follow FHIR Bundle pagination. The in-app patient dropdown loads available Patient records and opens the selected chart using the current SMART authorization.

Values are displayed with units and two decimal places. Observation timestamps are formatted in the America/Chicago time zone. Charts describe recorded data; they do not label measurements healthy, risky, improving, or worsening.

“Not available in this record” means that value was not returned in the available data. “No allergy information available in this record” does not mean the patient has no allergies. A load error is shown separately. Records in the sandbox can be incomplete, stale, or sparse. MedicationRequest records cannot establish medication adherence.

## Privacy and sharing

No real patient data should be entered or used with this demo. The app has no backend and does not include a client secret. SMART authorization state is handled in the browser and cleared when the record page is left or signed out.

The secure-link feature encrypts the summary in the browser and uploads the encrypted file to the public SHL demo API at `api.vaxx.link`. The generated link and QR payload include the decryption key. Treat the link as sensitive: anyone who obtains it can open the shared summary. Use this feature only with synthetic sandbox data.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Receives the EHR launch context and starts SMART authorization. |
| `index.html` | Shows the provider overview and handles authorized FHIR reads. |
| `health.html` | Checks that static GitHub Pages hosting is working. |
| `.nojekyll` | Lets GitHub Pages serve the files as-is. |
