# SMART Patient App

A patient-facing SMART on FHIR R4 dashboard hosted on GitHub Pages.

## Open the app

**[Open the live app](https://ramlamohamed722.github.io/Smart-App/)** — opens the fictional demo patient when no SMART session is active. No sign-in is needed to view the demo.

- [View the fictional demo patient](https://ramlamohamed722.github.io/Smart-App/index.html?demo=1)
- [Sign in to the SMART R4 sandbox](https://ramlamohamed722.github.io/Smart-App/launch.html)
- [Hosting health check](https://ramlamohamed722.github.io/Smart-App/health.html)

The dashboard displays patient demographics, height, blood pressure, HDL and LDL, and medication orders with recorded instructions, statuses and dates. Demo data is clearly labeled fictional and never mixed with signed-in patient data.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Dashboard, demo patient, and OAuth redirect target |
| `launch.html` | Read-only standalone SMART patient sign-in |
| `health.html` | Static hosting health check |
| `.nojekyll` | Serves files as-is on GitHub Pages |

## Publishing

In the repository, open **Settings → Pages** and deploy from the `main` branch at `/(root)`. The app uses static HTML and JavaScript and does not require a backend or build step.

The SMART sign-in requests read-only access to Patient, Observation and MedicationRequest resources.
