# Daily Growth System (Android)

Capacitor wrapper around the tracker in `www/index.html`.
Push this folder to a GitHub repository (branch `main`); the workflow in
`.github/workflows/build-apk.yml` builds `app-debug.apk` and publishes it
under Actions > latest run > Artifacts.

Local build (optional): `npm install && npx cap add android && npx cap sync android`,
then open the `android/` folder in Android Studio.
