# Metroflow — Aqua Line

A responsive, crowd-sourced coach-crowding experience for riders of the Noida Metro Aqua Line.

> **Project status:** Community prototype. Crowd levels can be shared through Firebase when configured. Train movement, route presentation and the sample timetable are illustrative—not an official NMRC feed or guaranteed timetable.

## Features

- Rider-submitted Low, Moderate and Packed coach reports for eight coaches.
- Recency-weighted aggregation over the latest 15 minutes.
- Station selector and Aqua Line station exploration.
- Opt-in browser geolocation for nearest-station assistance and a configurable 400 m verification radius.
- Interactive Leaflet route map using OpenStreetMap tiles.
- Weekday/weekend sample schedule interface.
- Responsive layout, keyboard focus styles and reduced-motion support.

## Run locally

This is a static single-page application; no build step is required. JavaScript modules are best tested through a local server.

```bash
git clone https://github.com/anshpandey701/METROFLOW.git
cd METROFLOW
python3 -m http.server 8000
```

Open http://localhost:8000. Geolocation normally requires HTTPS or localhost.

## Firebase setup

The app uses Firebase Web SDK 10.12.2 and Cloud Firestore for shared reports. Register a Firebase Web app, enable Cloud Firestore, configure Firebase App Check with reCAPTCHA v3, then add the matching web configuration and site key in `index.html`. See [docs/FIREBASE_SETUP.md](docs/FIREBASE_SETUP.md).

### Firestore collections

- `coachReports/{stationIndex}/entries/{reportId}` — individual coach reports.
- `reportLog/{reportId}` — daily report log.

Every report stores coach index, crowd level, GPS verification flag, anonymous browser identifier and server timestamp.

**Security:** Firebase web configuration values are identifiers, not authorization controls. App Check does not replace Firestore Security Rules. Restrict reads/writes, validate allowed fields and values, and add abuse controls before public production deployment. Browser-generated anonymous IDs are not authentication.

## Accuracy and limitations

- Crowd status depends on recent community submissions and may not represent every coach.
- GPS verification only means the browser location was within the configured radius of a listed station; it does not prove the user is on a platform.
- The animated train marker is illustrative and does not track a real train.
- Timetable values are sample interface data. Confirm current operations with official NMRC channels.
- Some intermediate route coordinates are approximate.

## Stack

HTML5, CSS, Tailwind CSS CDN, vanilla JavaScript modules, Firebase Web SDK/Cloud Firestore, Firebase App Check, Leaflet, OpenStreetMap tiles, Remix Icon and Google Fonts.

## License

Apache License 2.0. See [LICENSE](LICENSE).

## Attribution

Repository maintained by **Ansh Pandey**. The application file was supplied for inclusion and enhancement in this repository. Third-party services and libraries retain their own terms and licenses.