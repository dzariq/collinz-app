# Collinz School — Mobile Wrapper

Minimal Capacitor native wrapper that loads [https://collinz.app](https://collinz.app)
inside a native Android WebView. Zero application code, no Vite, no React,
no env vars baked in — just icons, a splash image, and a one-line redirect.

## What this repo contains

| Path | Purpose |
|---|---|
| `capacitor.config.json` | Tells Capacitor `appId`, `webDir`, and the live `server.url` |
| `dist/index.html` | Fallback redirect page (only used if `server.url` ever fails) |
| `resources/icon.png` | Collinz crest (1024×1024) — Android launcher icon source |
| `resources/splash.png` | Collinz crest (2732×2732) — Android splash source |
| `.github/workflows/build-android.yml` | CI workflow that builds the APK |
| `package.json` | Capacitor CLI + Android + assets only — no app dependencies |

The `android/` and `ios/` folders are **gitignored**. Every CI run regenerates
them from scratch via `npx cap add android`, so the repo stays clean.

## Build the APK

### Via GitHub Actions (recommended)

1. Push this repo to GitHub.
2. Go to **Actions → Build Android APK → Run workflow**.
3. After ~5 minutes, download the `collinz-wrapper-debug-apk` artifact.
4. Unzip → install `app-debug.apk` on your phone.

### Locally (requires Node 22, JDK 21, Android Studio SDK)

```sh
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
cd android
./gradlew assembleDebug
# APK at android/app/build/outputs/apk/debug/app-debug.apk
```

## What this does NOT do

- Disable WebView caching
- Override the User-Agent
- Add debug overlays
- Strip cookies / DOM storage / Service Workers
- Bundle any React / Vite output

This is the **vanilla** Capacitor wrapper — useful as a control to compare
against a customised wrapper. If this APK shows different behaviour than
the customised one, the customisations are what caused the difference.
