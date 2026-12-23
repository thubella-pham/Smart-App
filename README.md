# SMART Patient App

A patient-facing SMART on FHIR application that allows patients to access and review their health information in one place. The app connects to the SMART Health IT R4 sandbox, retrieves the signed-in patient's FHIR resources, and organizes them into an International Patient Summary (IPS). Patients can also create a SMART Health Link (SHL) with a QR code to share their summary.

## Links

- **Live application:** https://thubella-pham.github.io/Smart-App/
- **GitHub repository:** https://github.com/thubella-pham/Smart-App

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Main application. Completes SMART authorization, retrieves patient FHIR resources, displays the health summary, builds the IPS Bundle, and creates the SMART Health Link and QR code. |
| `launch.html` | Starts the patient standalone SMART on FHIR launch using `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting check to verify that GitHub Pages is working. |
| `.nojekyll` | Allows GitHub Pages to serve the files without Jekyll processing. |
| `README.md` | Documents the application, launch instructions, technical implementation, and limitations. |

## Requirement 1: Working app and clear purpose

**Who it is for:** Patients who want to access and review their health information in one place.

**Purpose:** Patient health information is often stored across different clinical systems and resources. This application brings selected health information together into a single patient-facing summary.

**What the user can do:**

- Sign in through the SMART Health IT R4 sandbox as a patient.
- View their demographics, including name, gender, birth date, and calculated age.
- Review recorded problems, allergies, medications, immunizations, and test results.
- Generate an International Patient Summary (IPS) using the patient's retrieved FHIR resources.
- Create a SMART Health Link (SHL) and QR code to share the encrypted summary.

**Application changes and features:** The application follows the patient-facing SMART on FHIR implementation from the course exercises. It uses SMART authorization to retrieve the signed-in patient's information and organizes the returned resources into a summary. It also includes IPS document generation and SMART Health Link sharing functionality.

## Launch Instructions

1. Open the [live application](https://thubella-pham.github.io/Smart-App/).
2. Select **Sign in as the patient**.
3. The app redirects to the SMART Health IT R4 sandbox.
4. Follow the sandbox prompts to select a patient and authorize access.
5. After authorization, the app returns to the application and loads the selected patient's health information.
6. Review the patient summary, including demographics, problems, allergies, medications, immunizations, and results.
7. To test sharing, select **Create health link**. The app generates a SMART Health Link and QR code for the patient's summary.

**Testing environment:** SMART Health IT R4 sandbox using synthetic patient data.

## Requirement 2: FHIR data and retrieval

The application connects to the SMART Health IT R4 sandbox and retrieves information for the patient who signs in.

It uses the following FHIR resources:

| FHIR Resource | How the application uses it |
| --- | --- |
| `Patient` | Retrieves patient demographics, including name, gender, and birth date. |
| `Condition` | Retrieves recorded health problems and conditions. |
| `AllergyIntolerance` | Retrieves recorded allergies and intolerances. |
| `MedicationRequest` | Retrieves medication requests. |
| `Immunization` | Retrieves immunization records. |
| `Observation` | Retrieves test results and other recorded observations. |

**How data is retrieved:**

- `client.patient.id` identifies the signed-in patient.
- `client.patient.read()` retrieves the patient's Patient resource.
- The application searches each of the other resource types using the patient's ID.
- Each search requests up to 20 records using the `_count=20` parameter.
- The results are loaded together and organized into the patient summary.

**How the data is used:** The retrieved resources are displayed in the application and used to build an International Patient Summary (IPS) Bundle. The IPS Bundle brings the selected patient information together into one document that can be shared through a SMART Health Link.

## Requirement 3: SMART on FHIR authorization

The application uses the SMART on FHIR authorization framework to securely connect to the SMART Health IT R4 sandbox.

**SMART configuration:**

| Setting | Configuration |
| --- | --- |
| Launch type | Standalone patient launch |
| FHIR version | R4 |
| Sandbox launch service | https://launch.smarthealthit.org/ |
| FHIR endpoint | Dynamically constructed SMART Health IT R4 simulator endpoint. |
| Client ID | `my_web_app` |
| Redirect URI | `https://thubella-pham.github.io/Smart-App/index.html` |
| Authorization library | `fhirclient.js` version 3.0.1 |

**Requested permissions (scopes):**

- `launch/patient` — allows the sandbox to identify the patient for the standalone launch.
- `openid` and `fhirUser` — request OpenID Connect identity information.
- `patient/Patient.read` — allows the app to read the Patient resource.
- `patient/AllergyIntolerance.read` — allows the app to read allergy information.
- `patient/Condition.read` — allows the app to read conditions.
- `patient/MedicationRequest.read` — allows the app to read medication requests.
- `patient/Immunization.read` — allows the app to read immunization records.
- `patient/Observation.read` — allows the app to read observations.

**Authorization process:**

1. `launch.html` starts the standalone SMART launch by calling `FHIR.oauth2.authorize()`.
2. The patient signs in through the sandbox and selects a patient.
3. The sandbox authorizes the requested access and redirects the patient to `index.html`.
4. `index.html` calls `FHIR.oauth2.ready()` to complete the authorization process and obtain the FHIR client.
5. The application uses the authorized client to retrieve the patient's FHIR resources.

The `fhirclient.js` library handles the SMART authorization flow, allowing the application to connect to the FHIR server without implementing the authorization process manually.

## Requirement 4: Missing data, errors, and limitations

The application displays information based on the records available in the SMART Health IT R4 sandbox.

**Missing data:**
- If a resource search returns no records, the application displays "None recorded" for that section.
- If a patient's record does not contain certain information, that information may not appear in the summary.
- An empty section does not necessarily mean the patient does not have that condition or information. It may simply not be recorded in the sandbox.

**Errors and limitations:**
- If a resource search fails, the application returns an empty list. As a result, a failed search may appear the same as a section with no recorded information.
- Each resource search requests up to 20 records. The application does not currently retrieve additional pages of results.
- The application depends on the sandbox being available and responding to requests.
- The application is an educational demonstration and is not intended for clinical decision-making or production use.

These limitations are important because the summary only reflects the information successfully retrieved from the available sandbox records.

## Requirement 5: Privacy and security

The application uses the SMART Health IT R4 sandbox, which provides synthetic patient data for testing and educational purposes.

**Privacy and security considerations:**

- The application is configured to connect to a test environment rather than a live clinical system.
- The application uses SMART on FHIR authorization to request permission before accessing patient resources.
- The application is a public client and does not contain a client secret in the GitHub repository.
- The application does not use a separate database to store patient records.
- When a SMART Health Link is created, the IPS document is encrypted before it is uploaded to the public SHL demo service.
- The SMART Health Link and QR code should be treated as private. Anyone who obtains the complete link may be able to access the shared information.

**Important limitation:** This application is intended for demonstration with synthetic data. It should not be used to store, share, or manage real patient health information.

## Requirement 6: Patient access and information sharing

This application supports patient access by bringing selected health information into one place and allowing patients to create a shareable summary.

- Patients can review their demographics, problems, allergies, medications, immunizations, and test results.
- The application organizes the retrieved FHIR resources into an International Patient Summary (IPS) document.
- Patients can generate a SMART Health Link (SHL) to share their summary.
- A QR code is generated so the link can be opened by scanning it.

This demonstrates how standardized health information can be organized into a portable summary and shared beyond the original application.

The IPS and SHL features are included as an educational demonstration and are not a replacement for a production patient portal or clinical record system.

## Application workflow

The diagram below shows how a patient signs in, retrieves their health information, and creates a shareable summary.

```mermaid
flowchart TD
    A[Patient opens the application] --> B[launch.html starts SMART authorization]
    B --> C[SMART Health IT R4 sandbox]
    C --> D[Patient signs in and selects a patient]
    D --> E[index.html completes authorization]
    E --> F[Retrieve Patient and related FHIR resources]
    F --> G[Display patient health summary]
    G --> H[Build International Patient Summary Bundle]
    H --> I[Encrypt IPS document]
    I --> J[Upload encrypted document to SHL demo service]
    J --> K[Generate SMART Health Link and QR code]
    K --> L[Patient can share the link or QR code]
```

## References

- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [HL7 FHIR R4](https://hl7.org/fhir/R4/)
- [HL7 International Patient Summary (IPS)](https://hl7.org/fhir/uv/ips/)
- [HL7 SMART Health Links Specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [SMART Health IT Sandbox](https://launch.smarthealthit.org/)
- [FHIR Client JavaScript Library](https://github.com/smart-on-fhir/client-js)

## Testing and verification

The application was tested using the SMART Health IT R4 sandbox and synthetic patient data.

The following functions were successfully verified:

- GitHub Pages deployment and application access.
- SMART patient authorization and patient selection.
- Retrieval and display of patient FHIR resources.
- Generation of the International Patient Summary (IPS).
- Creation and encryption of a SMART Health Link.
- Generation of a QR code.
- Successful opening of the shared summary in the external SMART Health Link viewer.

The testing confirmed that the application works from patient sign-in through generation and viewing of the shared health summary.

## Publishing

This application is hosted using GitHub Pages.

To publish the application:

1. Place the application files, including `.nojekyll`, in the root of the repository.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select the `main` branch and `/(root)` folder, then save.
5. After deployment, open the live application link listed above.

For more information, see the [GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
