# Commander Lab

An MTG Commander deck analyser: mana curve, land maths, mana base builder, cut planner, bracket estimator and EDHREC/Scryfall suggestions.
The app is a single HTML file (`index.html`) wrapped as an Android app with [Capacitor](https://capacitorjs.com/).
Decks are stored on the device (WebView local storage).

## Get the APK (no Android Studio needed)

1. Push this repo to GitHub (branch `main`).
2. Open the **Actions** tab. The **Build Android APK** workflow runs on every push. You can also run it with **Run workflow**.
3. Open the finished run and download `commander-lab-apk` from **Artifacts**. Unzip it to get `commander-lab.apk`.
4. Copy the APK to your phone and open it. Allow "install unknown apps" for your file manager or browser when asked.

To publish a downloadable release: `git tag v1.0.0 && git push origin v1.0.0`. The APK is attached to a GitHub release.

## Changing the app

Edit `index.html` and push. The workflow rebuilds the APK.

## Building locally (optional)

Needs Node 20+, JDK 17 and the Android SDK (Android Studio).

```
npm install
npx cap add android
npx cap sync android
npx cap open android   # then Run, or: cd android && ./gradlew assembleDebug
```

Before syncing, copy `index.html` into a `www` folder (`mkdir www && cp index.html www/`).

## Notes

- The APK is a debug build, signed with the debug key. That is fine for installing on your own devices. Google Play needs a signed release build.
- `CapacitorHttp` is enabled so network requests (Scryfall, EDHREC, Commander Spellbook) go through Android's native HTTP stack. This avoids browser CORS limits.
- Card data comes from Scryfall and EDHREC, so the app needs an internet connection.
- Not affiliated with Wizards of the Coast, Scryfall or EDHREC.
