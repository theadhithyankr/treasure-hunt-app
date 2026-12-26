# Treasure Hunt App

Firebase-backed treasure hunt web app with dedicated dashboards for players and event coordinators.

Players and event coordinators use separate dashboards. The React app integrates QR scanning and Firebase, and the repository includes Firestore rules and indexes.

## Run locally

```sh
npm ci
npm run dev
```

Use a development Firebase project when testing writes or changing the Firestore rules.
