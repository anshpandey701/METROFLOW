# Firebase setup for Metroflow

Metroflow uses Firebase Web SDK 10.12.2 and Cloud Firestore for shared coach-crowding reports.

## Configure

1. Create a Firebase project and register a Web app.
2. Enable Cloud Firestore.
3. Register Firebase App Check for the web app and configure reCAPTCHA v3 for your deployment domain.
4. Replace the `firebaseConfig` object in `index.html` with the configuration for your own Firebase project.
5. Replace the App Check site key with the matching reCAPTCHA v3 site key.
6. Deploy over HTTPS (or test locally on localhost).

## Collections

- `coachReports/{stationIndex}/entries/{reportId}`: individual coach crowd reports.
- `reportLog/{reportId}`: daily report log used for the reports-today counter.

Reports contain a coach index, crowd level, GPS-verification flag, anonymous browser identifier and server timestamp.

## Production security

Do not enable public writes using permissive test rules. Design and test restrictive Firestore Security Rules, validate fields and allowed values, constrain writes, and monitor abuse. App Check is an additional control, not a replacement for Firestore authorization. A browser-generated anonymous identifier is not authentication. Never place service-account credentials in frontend code.

## Demo mode

If Firebase is not configured or cannot initialize, the app falls back to local demo mode. Reports are not shared between browsers.
