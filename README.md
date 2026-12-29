# Loopbench
Open source music studio (MIT): drum and synth sequencers, audio recording, mixer, WAV export.

## Get the apps
1. Create a public GitHub repository and push these files (including `.github`) to the `main` branch.
2. Open the **Actions** tab and wait for **Build apps** to finish.
3. Open the run and download `Loopbench-exe` and `Loopbench-apk` under **Artifacts** (each is a ZIP).

The .exe is portable and unsigned, so Windows SmartScreen may warn. The APK is a debug build for sideloading, not for the Play Store.

## Run locally
    npm install
    npm start

## Contributing
The whole app is in `www/index.html`. Pull requests are welcome.
