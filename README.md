# Savadhan

**Mobile-first industrial safety training with interactive 3D and AR-style hazard simulations.**

Savadhan is a safety-training platform for industrial and mining workers. It combines scenario-based learning with mobile-friendly hazard demonstrations so learners can practise safety decisions without specialist VR equipment.

## Android release: v1.0.0

- [Download the Savdhaan AR Android APK](https://github.com/adithya6845/Savadhan--SIH26041/releases/latest/download/Savdhaan_AR_v1.0.0.apk)
- [Download the matching WebAR and Android source bundle](https://github.com/adithya6845/Savadhan--SIH26041/releases/latest/download/Savdhaan_AR_Android_WebAR_Source.zip)
- [View release notes and checksums](https://github.com/adithya6845/Savadhan--SIH26041/releases/latest)

The APK is a Chrome-backed **Trusted Web Activity (TWA)** for the WebAR app included in the release source bundle. It has application ID `com.savdhaan.safety`, requires Android 10 or later, and opens the hosted app at `https://savdhaan-gca5m6wv.manus.space/?app=1`. The hosted site must remain publicly reachable. For tracked AR, use a current compatible Chrome browser and an ARCore-supported phone; device compatibility is not guaranteed by Android version alone. The app offers 3D practice and a manual camera overlay as alternatives when tracked AR is unavailable.

> **Training-simulation notice:** The fire, gas, machinery, camera, and AR content is simulated. It does not detect real hazards, control physical equipment, authorize hazardous work, or provide statutory certification or proof of practical competence. Follow site procedures and qualified safety personnel.

### Install

1. Download the APK on an Android 10+ phone.
2. Open the downloaded file and allow installation from that download source if Android prompts you. Keep Play Protect enabled and install only software you trust.
3. Open **Savdhaan AR**. An internet connection is needed to load the hosted WebAR app. Keep Chrome and Google Play Services for AR up to date for the best chance of tracked AR support.

**APK SHA-256:** `e7f1f3fa2b5d23124bff7cd65a01bd30c85c2f32955d473763aad817a1918c78`
**Source ZIP SHA-256:** `1b3bf02c44996e951c6957e8754efde880ac8ad8b394d6e84e723c6b87b97bbe`

The APK digest was checked against the checksum included in the source bundle. Both original files are attached to the [v1.0.0 GitHub Release](https://github.com/adithya6845/Savadhan--SIH26041/releases/latest).
The same hashes are checked in at [`checksums/release-v1.0.0.SHA256SUMS`](checksums/release-v1.0.0.SHA256SUMS).

## About the repository source

The repository root contains a separate React/Vite/Capacitor application with Android application ID `com.savadhan.app`. The supplied v1.0.0 APK and source bundle are the **Savdhaan AR TWA** application (`com.savdhaan.safety`), built from the WebAR source packaged in the release ZIP. The projects are related, but they are not interchangeable; the TWA bundle is kept as a release asset rather than merged over the existing Capacitor source.

## Features

- **Interactive safety scenarios** for industrial hazards and emergency response.
- **3D and camera-based AR-style demonstrations** with hazard overlays and training HUD components.
- **Savadhan Mitra safety assistant** and a local safety knowledge base.
- **Multilingual and accessibility support** for a more inclusive learning experience.
- **Offline-friendly learning** with locally stored progress and data support.
- **Certificates and verification** for completed training in the repository app.
- **Admin and compliance views** for managing trainees and monitoring training activity.

## Technology in the repository app

- React 18 and Vite
- Capacitor Android shell (`com.savadhan.app`)
- Three.js, React Three Fiber, and WebXR-related components
- Supabase integration points and local IndexedDB storage
- Cloudflare Worker-based AI/chat integrations

## Run the repository app locally

### Requirements

- Node.js 20 or later and npm
- For Android builds: JDK 21, Android SDK Platform 35, and Android Build Tools 35.0.0

### Setup

```bash
git clone https://github.com/adithya6845/Savadhan--SIH26041.git
cd Savadhan--SIH26041
npm ci --legacy-peer-deps
cp .env.example .env
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5174`). Environment values are optional for the local/demo experience; configure the appropriate service values in `.env` when using connected Supabase or AI services. Never commit `.env` or production credentials.

### Web build and checks

```bash
npm run build
npm run lint
```

The production site is generated in `dist/`.

### Build the repository app's Android debug APK

From the repository root:

```bash
npm ci --legacy-peer-deps
npm run build
npx cap sync android
cd android
./gradlew assembleDebug
```

The installable debug APK is generated at `android/app/build/outputs/apk/debug/app-debug.apk`. The [Android APK workflow](.github/workflows/android-apk.yml) also builds this repository app on pushes to `main`, pull requests, and manual runs; GitHub Actions stores the APK as a downloadable workflow artifact. This CI APK is separate from the v1.0.0 TWA release above.

For a production release of the repository app, create a **new private signing key** and supply its location and credentials outside the repository as environment variables: `SAVADHAN_KEYSTORE_PATH`, `SAVADHAN_KEYSTORE_PASSWORD`, `SAVADHAN_KEY_ALIAS`, and `SAVADHAN_KEY_PASSWORD`. The Gradle build uses those values for a signed release; without them, the release build is unsigned. Never commit a keystore, signing password, `.env` file, or `google-services.json`.

**Signing-key security:** A release-signing keystore was present in an earlier revision of this repository. Treat that key as compromised and do not use it for releases. Use a new key for future production signing. The key has been removed from the current source tree; full removal from older Git history requires a history rewrite.

## Repository layout

```text
src/                   React app, pages, UI components, and AR overlays
public/models/         3D training assets
android/               Capacitor Android project
worker/                Cloudflare Worker and AI provider integrations
server/                Local chat server
supabase/              Database schema and seed data
tests/                 Project tests
```

## License

The repository source is MIT licensed; see [LICENSE](LICENSE). The separately attached WebAR/TWA source bundle may contain assets or dependencies with their own terms; review its included documentation and dependency licenses before reuse.
