# Tax Coach – Android app

Income-tax Act, 2025 coach: 80 lessons that unlock one by one, with progress saved on the phone. Runs fully offline; no account needed.

## Build the APK on GitHub
1. Create a new repository on github.com (Private is fine).
2. Add file > Upload files: drag in everything inside this TaxCoach folder (the `app` folder, `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`, `README.md`). Commit.
3. Add file > Create new file, name it `.github/workflows/build-apk.yml`, paste the contents of the build-apk.yml file from this folder, and commit.
4. Open the Actions tab and wait for "Build APK" to show a green tick (about 5 minutes).
5. Open the run, download "TaxCoach-apk" under Artifacts, unzip it to get app-debug.apk.

## Install on the phone
Copy app-debug.apk to the phone and tap it. Allow installs from that source when Android asks.
