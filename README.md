# Android (Capacitor) – Expense Tracker

This project is a Next.js web app. To run it as an Android app, we use Capacitor to wrap the web experience in a native Android WebView.

## Prerequisites

- Node.js 18+
- Android Studio (with Android SDK and emulator)
- Java 17 (JDK)
- USB debugging enabled for physical device (optional)

## One‑Time Setup

1. Install dependencies:

```bash
npm install
```

2. Initialize Capacitor and add Android (creates `android/` and config):

```bash
npm run android:setup
```

This runs:
- `cap init expense-tracker com.expensetracker.app`
- `cap add android`

3. Configure the development server URL:

Edit the generated `capacitor.config.ts` and set:

```ts
server: {
  url: "http://10.0.2.2:3000",
  cleartext: true
}
```

- `10.0.2.2` points from the Android emulator to your host machine at `localhost`.
- For a physical device, replace with your machine’s LAN IP (e.g. `http://192.168.1.50:3000`).

If you already have `capacitor.config.ts`, just update the `server` block as above.

4. Allow cleartext for local HTTP in development:

In `android/app/src/main/AndroidManifest.xml`, add `android:usesCleartextTraffic="true"` to the `<application ...>` tag. Remove or set to `false` for production over HTTPS.

## Run in Development

1. Start the Next.js dev server on your host:

```bash
npm run dev
```

2. Sync web assets and open Android Studio:

```bash
npm run android:sync
npm run android:open
```

3. In Android Studio, select a device/emulator and click Run.

The app will load the Next.js app from `http://10.0.2.2:3000` inside the WebView.

## Production Options

Next.js App Router with API routes requires a Node.js runtime and cannot be fully exported as static files. For production:

- Deploy the Next.js app to a server (VPS, Vercel, etc.).
- Set `server.url` in `capacitor.config.ts` to your HTTPS domain:

```ts
server: {
  url: "https://your-domain.com"
}
```

Then rebuild and ship the Android app.

## Useful Scripts

- `npm run android:setup` – Initialize Capacitor and add Android.
- `npm run android:sync` – Copy/sync web assets and Capacitor config to `android/`.
- `npm run android:open` – Open the Android project in Android Studio.
- `npm run android:copy` – Copy the current web build to Android.

## Notes

- When using the emulator, always use `http://10.0.2.2:<port>` to reach your host.
- For cookies/auth, ensure your server sets cookies over the same domain/protocol you load in the WebView.
- To connect to a LAN server from a physical device, ensure both are on the same network and use the host machine’s LAN IP.

