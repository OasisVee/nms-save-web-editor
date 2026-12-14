# NMS Save Editor

A Vue save editor for No Man's Sky, available as both a web app and an Android app.

## Android

Prerequisites:

- Android Studio or the Android SDK
- JDK 17 or newer
- Node.js 20 or newer

Build the web app and sync it into the Android project:

```bash
npm install
npm run android:build
```

Open the project in Android Studio:

```bash
npm run android:open
```

From Android Studio, run the app on an emulator or connected device, or select **Build > Build APK(s)**.

To generate a debug APK from the command line:

```bash
npm run android:apk
```

The APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`.

## Web development

```bash
npm install
npm run dev
```

Create a production build with:

```bash
npm run build
```
