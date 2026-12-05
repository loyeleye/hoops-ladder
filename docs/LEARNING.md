# How this app is built (and how to do it yourself)

This is a running guide to how the Hoops Ladder web prototype becomes an Android app on Google Play.
Each step says what was done, why, and the exact commands, so you can redo it on your own machine.
New steps get added as the app grows.

## What you need on your computer

| Tool | Why | Get it |
|---|---|---|
| Node.js 22 | Runs the Capacitor CLI and the import script | nodejs.org |
| Android Studio | Includes the Android SDK, an emulator, and a JDK | developer.android.com/studio |
| JDK 21 | Gradle (the Android build tool) runs on Java. Android Studio ships one | bundled |
| An Android phone with USB debugging on | Fastest way to try the camera and mic | Settings → About phone → tap Build number 7 times → Developer options → USB debugging |

Then, once:

```bash
git clone https://github.com/loyeleye/hoops-ladder && cd hoops-ladder
npm ci                 # installs exact versions from package-lock.json
npx cap sync android   # copies www/ into the Android project
npx cap open android   # opens Android Studio; press Run ▶ with your phone plugged in
```

---

## Step 1. Capacitor: a native shell around the web app

**The idea.** Capacitor generates a normal Android Studio project (`android/`). Its only screen,
`MainActivity`, is a full-screen **WebView**: Chrome's rendering engine without the browser UI.
Your HTML, JS, WASM and images ship *inside* the app under `android/app/src/main/assets/public/`
and are served from `https://localhost`. That address counts as a *secure context*, which is what
lets `getUserMedia()` (camera, mic) and WebAssembly work exactly like on a real website.

A **bridge** connects the two worlds: JavaScript can call Java/Kotlin code ("plugins"), and native
code can send events back to JavaScript. Anything the web can't do on its own (volume buttons,
lock-screen controls) goes through a plugin.

**What was run:**

```bash
npm init -y
npm i @capacitor/core @capacitor/android      # runtime pieces that ship in the app
npm i -D @capacitor/cli                        # the `cap` command, only used while building
npx cap add android                            # generates android/ from capacitor.config.json
```

`capacitor.config.json` holds the app's identity:

- `appId: com.ladioyeleye.hoopsladder`: the **application ID**. Google Play uses it as the app's
  permanent identity. It can never change after the first upload.
- `webDir: www`: the folder Capacitor copies into the app on every `npx cap sync`.
- `SystemBars.insetsHandling: native` with `viewport-fit=cover`: the page draws edge to edge,
  under the status bar and gesture bar. The CSS already pads itself with `env(safe-area-inset-*)`,
  and Capacitor makes sure those values are correct on older Android WebViews.

**What's committed and what isn't.** `android/` is committed, because you'll edit native files in it
(the manifest, `MainActivity`, Gradle). The copy of `www/` inside it
(`android/app/src/main/assets/public`) is *not* committed. `npx cap sync` regenerates it, and
`android/.gitignore` already excludes it.

## Step 2. Making the single-file prototype work offline

The prototype was built to run as a page hosted on claude.ai. Four things had to change for it to
run inside an app with no network. They're all done by one script, so the prototype can keep
evolving and be re-imported:

```bash
npm run import-prototype -- /path/to/hoops-app    # rebuilds www/ from scratch
```

[`tools/import_prototype.mjs`](../tools/import_prototype.mjs) does this:

1. **Document skeleton.** Claude pages add `<!doctype html>`, `<head>` and the viewport meta when
   they publish. A real app page needs its own. The script adds them, including
   `viewport-fit=cover` (see Step 1).
2. **Fonts.** Saira Condensed and Barlow were loaded from Google Fonts over the network. Now the
   `.woff2` files come from the `@fontsource` npm packages (SIL Open Font License, free to ship in
   an app), are copied into `www/fonts/`, and a generated `fonts.css` declares them with `@font-face`.
3. **Pose model.** MediaPipe's pose model was stored as base64 *text* (`pose_lite.b64.txt`, 7.3 MB)
   because Claude pages can only fetch text easily. The script decodes it back to the binary
   `pose_landmarker_lite.task` (5.8 MB). The page now fetches it as an `ArrayBuffer` and passes it to
   `PoseLandmarker.createFromOptions({ baseOptions: { modelAssetBuffer } })`. `FilesetResolver` still
   loads the WASM runtime from the local `wasm/` folder (two builds: with SIMD for modern phones,
   without SIMD as a fallback).
4. **Step GIFs.** The page loads drill images from `anim/`. The script copies only the GIFs the page
   actually references.

Each text patch must match **exactly once**, or the script stops with an error. That's deliberate:
if the prototype changes shape, you find out immediately instead of shipping a half-patched page.

**Features that only worked on claude.ai.** "Ask the coach" and cross-device sync use
`window.claude`, which only exists on Claude pages. The prototype already checks for it
(`if(!window.claude?.use)return`), so in the app the coach button stays hidden and progress is
saved on the phone only. Bringing either back needs a small server; that's a later decision.

**How it was checked.** `www/` was served locally and opened in headless Chromium at phone size.
No requests left `localhost`, all fonts loaded, and the pose model loaded and ran a detection.

## Step 3. Camera and mic permissions

Android needs two things before a WebView can use the camera or mic:

1. **Declared permissions** in `android/app/src/main/AndroidManifest.xml`:
   - `CAMERA`: live form analysis and recording clips.
   - `RECORD_AUDIO` + `MODIFY_AUDIO_SETTINGS`: voice commands and beat matching. Chromium's WebView
     needs both for audio capture.
   - `VIBRATE`: `navigator.vibrate()` silently does nothing in a WebView without it.
   - `uses-feature ... required="false"` for camera and mic, so Play still offers the app to devices
     without them.
2. **A runtime prompt.** Camera and mic are "dangerous" permissions, so the user must also approve
   them while the app runs. When the page calls `getUserMedia()`, the WebView asks its
   `WebChromeClient.onPermissionRequest()`. Capacitor's built-in `BridgeWebChromeClient` turns that
   into the standard Android "Allow Hoops Ladder to take pictures and record video?" dialog. No
   extra code is needed.

## Step 4. Building the app

Android apps are built by **Gradle**. `android/gradlew` is a wrapper script that downloads the right
Gradle version on first use.

```bash
cd android
./gradlew assembleDebug    # → app/build/outputs/apk/debug/app-debug.apk (install on any phone)
./gradlew bundleRelease    # → app/build/outputs/bundle/release/app-release.aab (for Google Play)
```

- An **APK** is an installable package. A **debug** APK is signed with a throwaway key that Android
  Studio generates, so you can sideload it, but Play won't accept it.
- An **AAB** (Android App Bundle) is what Play requires. Play splits it into small APKs per device.
- `versionCode` (an integer) must go up with every upload to Play. `versionName` is what users see.
  Both come from environment variables in `android/app/build.gradle`. CI sets them from the run number.
- `targetSdkVersion` is 36 (Android 16). Play requires new apps and updates to target a recent
  Android version and raises the bar every August, so check it each year.

## Step 5. Signing and the automatic build (GitHub Actions)

**Signing.** Every app on Play is signed. With **Play App Signing** (the default), Google keeps the
real *app signing key*, and you sign uploads with your own *upload key*. If you lose the upload key,
Google can reset it. You create the upload key once:

```bash
keytool -genkey -v -keystore upload.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```

On Windows, `keytool` isn't on the path by default. Use Android Studio's copy,
`& "C:\Program Files\Android\Android Studio\jbr\bin\keytool.exe" ...`, or install a JDK with
`winget install EclipseAdoptium.Temurin.21.JDK` and reopen PowerShell.

Keep `upload.jks` and its password somewhere safe, like a password manager. Never commit them;
`.gitignore` blocks `*.jks` as a guard.

**CI.** [`.github/workflows/android.yml`](../.github/workflows/android.yml) runs on every push and
pull request:

1. Checks out the code, sets up Node 22, Java 21 and Gradle (with caching).
2. `npm ci` then `npx cap sync android`.
3. Builds the debug APK and attaches it to the run. Open the run under the repo's **Actions** tab
   → **Artifacts** to download it and install it on your phone.
4. If the signing secrets exist, builds a **signed release AAB** and attaches it too.

To turn on step 4, add these under **Settings → Secrets and variables → Actions**:

| Secret | Value |
|---|---|
| `UPLOAD_KEYSTORE_BASE64` | output of `base64 -w0 upload.jks` (macOS: `base64 -i upload.jks`; Windows PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("$PWD\upload.jks")) \| Set-Clipboard`) |
| `UPLOAD_KEYSTORE_PASSWORD` | the keystore password |
| `UPLOAD_KEY_ALIAS` | `upload` |
| `UPLOAD_KEY_PASSWORD` | the key password (often the same as the keystore password) |

The workflow writes the keystore to a temp file only for that run, and Gradle reads the path and
passwords from environment variables (see `signingConfigs` in `android/app/build.gradle`).

## Step 6. Google Play tracks (coming up)

You'll move the same `.aab` through three tracks in the Play Console:

1. **Internal testing**: up to 100 testers, available within minutes, no review. Use it to check
   each build on real phones.
2. **Closed testing**: new personal developer accounts must have at least 12 testers opted in for
   14 days in a row before they can apply for production.
3. **Production**: the public listing, after Google's review.

Before any track will take a build, the listing and the **App content** forms (steps 8 to 10) must be
filled in.

## Step 7. The Coach tab: training videos, dictation, saving and sharing

The prototype gained a **Coach** tab: take-home drill lists from a trainer (typed or spoken, with
YouTube links) and personal training videos. Videos must stay on the phone, never on a server.
Three things a browser does for free had to be swapped for native plugins inside the app.

**What was run:**

```bash
npm i @capacitor/filesystem @capacitor/share @capacitor-community/speech-recognition   # all MIT licensed
npm run import-prototype -- /path/to/hoops-app    # pull in the new Coach tab (Step 2)
npx cap sync android                              # registers the plugins with Gradle
```

`cap sync` wrote the plugins into `android/capacitor.settings.gradle` and
`android/app/capacitor.build.gradle`. Those two files are generated, so never edit them by hand.

**Where the videos live.** Recordings go into IndexedDB (`hoopsLadder.videos`). That's the browser's
own database, kept inside the app's private storage. It's separate from the saved progress, so it is
never synced anywhere. Uninstalling the app deletes it, so the app offers **Save to phone**.

**1. Recording needs no plugin.** The page records with `getUserMedia()` and `MediaRecorder`, the same
web APIs as live form analysis. Camera and mic permissions are already in place (Step 3). If the
camera can't be opened, the page falls back to `<input type="file" accept="video/*" capture>`. That
opens the phone's own camera app, and Capacitor's WebView handles it too.

**2. Dictation needs a plugin.** Chrome on a phone has `webkitSpeechRecognition`, but Android's WebView
doesn't. `@capacitor-community/speech-recognition` calls Android's own speech recognizer instead. The
page checks for it in `window.Capacitor.Plugins.SpeechRecognition`, then:

- `requestPermissions()` shows the mic prompt.
- `start({ partialResults: true, popup: false })` listens without Google's popup.
- `partialResults` events give the words as they're heard.
- A `listeningState: stopped` event means Android ended the session after a pause. The page starts it
  again until the person taps Stop, so they can say a whole list.

The plugin's own manifest adds `RECORD_AUDIO` and a `<queries>` entry for
`android.speech.RecognitionService`. Since Android 11, an app can only see services it declares it
looks for. Gradle merges a plugin's manifest into the app's when it builds, so `AndroidManifest.xml`
didn't need editing.

**3. Saving and sharing need plugins.** A WebView ignores `<a download>` links, and it has no
`navigator.share()` for files. In the app:

- **Save to phone** writes the clip with `Filesystem.writeFile()` into `Documents/Hoops Ladder/`. If
  the phone refuses (Android 10 and older need a storage permission the app doesn't ask for), it
  opens the share sheet instead, so you can pick Files or Drive.
- **Send to coach** writes a copy into the app's cache folder and passes its `file://` address to
  `Share.share({ files: [uri] })`. Android's share sheet then lets you pick WhatsApp, Messages, Gmail
  and so on. Sharing a cache file to another app works through the `FileProvider` that's already in
  the manifest (`res/xml/file_paths.xml` allows the cache folder).

The bridge between JavaScript and Java passes text, not binary. So the clip is sent as base64, in
3 MB pieces (`writeFile` for the first, then `appendFile`), so a 5-minute video never becomes one
huge string in memory. Each piece is a multiple of 3 bytes, so the base64 pieces join without gaps.

**How the page tells where it's running.** `window.Capacitor.isNativePlatform()` is `true` only
inside the app. On claude.ai the same buttons use Claude's download prompt, and in a phone browser
they use a normal download link and the browser's share sheet. One page serves all three.

**How it was checked.** In headless Chromium with a fake camera, the page recorded clips, and the
plugins were stood in for by test doubles. A 7 MB clip was saved and shared in three pieces and came
back byte for byte. Dictated text landed in the drill box. The real plugins can only be tried on a
phone. With the debug APK from CI (Step 5), check these:

1. Coach → **Say them** asks for the mic, then types what you say.
2. **Record** asks for the camera, and the clip appears under My videos.
3. Open a clip → **Save to phone**, then look in the Files app under Documents › Hoops Ladder.
4. **Send to coach** opens the share sheet with the video attached.

## Step 8. A privacy policy, hosted on GitHub Pages

**Why.** Play requires a privacy policy URL for every app, and it matters more here because the app asks for the
camera and mic. It has to be a public web page (not a PDF or a Google Doc that needs sign-in) and it
has to match what the app really does. Reviewers compare it with the Data safety form.

**What it says.** [`site/privacy.html`](../site/privacy.html) is written from what the code actually does,
checked by searching `www/index.html` for anything that could send data:

```bash
grep -c "fetch(\|XMLHttpRequest\|WebSocket\|sendBeacon" www/index.html   # only fetch() is the local pose model
grep -n "localStorage" www/index.html                                     # progress is saved under "hoopsLadder.v1"
grep -n "window.claude" www/index.html                                    # sync and coach: hidden in the app
```

The page was also opened in headless Chromium with every request logged, and nothing left `localhost`.
The policy covers: what's stored on the phone, form checks (clips are read on-device, only the numbers
are kept), training videos (stored in the app, leaving only when you tap Save to phone or Send to coach),
the mic (video sound, plus voice commands and dictation through Android's speech recognizer, which is
Google's on most phones), the few outside links, Android backup, how to delete everything, and a promise
to update the page *before* releasing sync or an online coach.

**Hosting.** GitHub Pages serves static files from a repo for free, at
`https://<user>.github.io/<repo>/`. The site lives in `site/` and
[`.github/workflows/pages.yml`](../.github/workflows/pages.yml) publishes it whenever something in `site/`
changes on `main`:

1. `actions/upload-pages-artifact` packs `site/` into an archive.
2. `actions/deploy-pages` publishes it. It needs the `pages: write` and `id-token: write` permissions,
   which the workflow asks for.

**One-time setup (you do this once, in the browser):** repo **Settings → Pages → Build and deployment →
Source: GitHub Actions**. Then run the **Website** workflow from the **Actions** tab (or merge a change to
`site/`). The policy is then at https://loyeleye.github.io/hoops-ladder/privacy.html. Open it on your phone
to check, then paste that URL into Play Console.

## Step 9. Store listing, icon and screenshots

**Text.** [`store/listing.md`](../store/listing.md) has the app name (30 characters max), the short
description (80) and the full description (4,000), ready to paste. Everything in it is a feature the app
has today. Play rejects listings that promise features that aren't there, or that use other people's names
(real coaches, players, the NBA) to promote the app.

**Art.** One script renders all of it from the app itself, so it can be redone whenever the app changes:

```bash
npm i --no-save playwright && npx playwright install chromium   # once; not a project dependency
node tools/make_store_art.mjs
```

[`tools/make_store_art.mjs`](../tools/make_store_art.mjs):

1. Serves `www/` on a local port and opens it in headless Chromium at 360 × 740 CSS pixels with a
   `deviceScaleFactor` of 3, so screenshots come out 1080 × 2220, like a real phone.
2. Before the page loads, writes three weeks of **demo progress** into `localStorage`, so the screens show
   levels and a 3-point map instead of empty states.
3. Puts each screen inside a phone frame under a caption on a 1080 × 1920 canvas
   (`store/screenshots/phone-1..5.png`). Play wants 2 to 8 phone screenshots; 9:16 at 1080 px or more
   lets Play feature the app.
4. Draws the icon from [`store/art/icon.svg`](../store/art/icon.svg) (the ball inside the app's level ring)
   as the 512 × 512 Play icon and a 1024 × 500 feature graphic in `store/graphics/`.
5. Writes the **launcher icons** into `android/app/src/main/res/mipmap-*`, replacing Capacitor's default
   logo. Android has two kinds:
   - *Legacy* (Android 7 and older): `ic_launcher.png` and `ic_launcher_round.png`, the whole icon, at
     48 dp times each density (mdpi ×1 = 48 px up to xxxhdpi ×4 = 192 px).
   - *Adaptive* (Android 8+): `mipmap-anydpi-v26/ic_launcher.xml` stacks a background color
     (`values/ic_launcher_background.xml`, now the app's navy `#12203A`) under a transparent
     `ic_launcher_foreground.png` that's 108 dp square. Each launcher masks it to its own shape (circle,
     squircle, teardrop) and may move it for parallax, so only the middle 66 dp is guaranteed visible. The
     script scales the mark to fit inside that circle.

To change the icon, edit `store/art/icon.svg` and run the script again.

## Step 10. The App content forms

Under **Policy and programs → App content**, Play asks a set of questions about every app.
[`store/play_console_notes.md`](../store/play_console_notes.md) has the answer for each one and why:

- **Privacy policy**: the URL from step 8.
- **App access**: no login, everything is reachable.
- **Ads**: none.
- **Content rating**: the IARC questionnaire; all "No", which gives Everyone / PEGI 3.
- **Target audience**: 13 and up. Including under-13s brings in the Families policy and extra review.
- **Data safety**: "No data collected, no data shared". Data that's only processed on the phone doesn't
  count as collected. This answer has to change the day sync, the coach or crash reporting ships.
- **Health apps**: the fitness option; no Health Connect.

- **Foreground service permissions**: `mediaPlayback`, for logging reps with the volume buttons and the lock
  screen (step 11). Play asks for a sentence and a short video of it in use.

## Step 11. Hands-free logging: volume buttons, earbuds and the lock screen

**The problem.** Training alone, you can't keep walking back to the phone to tap. The web app already logs
quick-rep drills by the set, with a one-button map: **one press = miss, two presses (or a hold) = set done,
three presses = undo** (shot by shot it's one press = miss, two = make: one press always means something went wrong). A web page can't use the phone's
volume buttons or keep working with the screen locked, so this step adds a **custom native plugin**.

**The pieces** (all in `android/app/src/main/java/com/ladioyeleye/hoopsladder/remote/`):

| File | What it does |
|---|---|
| `HoopsRemotePlugin.java` | The plugin the page talks to: `start`, `update`, `stop`, and a `signal` event |
| `RemoteHub.java` | Where every button ends up. Only "armed" while the full-screen logger is open, so volume works normally everywhere else |
| `PressDecoder.java` | Turns presses into signals: waits 380 ms after a press to see if another follows, and treats a 600 ms hold as "set done" |
| `RepLoggerService.java` | A foreground service with a media session and the ongoing notification |
| `MainActivity.java` | `registerPlugin(...)` and `dispatchKeyEvent(...)` |

**How a button press travels.**

1. **Screen on, app in front.** Android hands every key to the activity first. `MainActivity.dispatchKeyEvent`
   gives volume and media keys to `RemoteHub`. Returning `true` means "handled", so the volume doesn't change.
2. **Screen locked.** The activity gets no keys, so `RepLoggerService` takes over. It owns a **MediaSession**,
   the same thing music apps use. Android sends earbud and Bluetooth media buttons to the active media session.
   The session also says its volume is controlled **remotely** (`setPlaybackToRemote`, the way a Chromecast
   works), so Android sends it the volume buttons too, even with the screen off, instead of changing the
   phone's volume. Each "volume up/down" request counts as one press.
3. **The notification and lock screen** show the drill, the set and the misses so far, with
   **Miss / Set done / Undo** buttons (**Make / Miss / Undo** shot by shot). Android 13 and newer build the
   lock-screen media card from the session's *custom actions*; older versions use the notification's actions.
   Both lead to the same `RemoteHub.emit(...)`.
4. The decoded signal goes to the page as a `signal` event. The page's existing `sig()` function does the rest.
   While the page can't be seen, the plugin also vibrates (two buzzes for a miss, one for set done, three for
   undo), so you can feel that it counted.

Decoding happens in Java, not in the page, because a page's timers slow down when the screen is off.

**Why a foreground service.** With the screen off, Android soon freezes apps that aren't doing anything
visible. A foreground service, which must show a notification, keeps the app running. Android 14 requires each
service to declare a **type**. This one is `mediaPlayback`, since it runs a media session and the app speaks
counts and beeps. Google Play asks you to explain each type in the Play Console (**App content → Foreground
service permissions**), usually with a short video. If Play rejects it, the fallback is the `specialUse` type
with a written reason.

**Permissions added to the manifest:** `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, and
`POST_NOTIFICATIONS`. On Android 13+ the app asks to show notifications the first time the logger opens. If you
say no, the volume buttons still work, but the notification and its lock-screen buttons stay hidden.

**Connecting it to the page without editing the prototype.** `www/index.html` is regenerated from the prototype,
so app-only code lives in [`native-web/native.js`](../native-web/native.js). The page's app code sits inside
one `(()=>{ ... })();` block, so its names (`S`, `R`, `openBig`, ...) are private to it. The import script pastes
`native.js` in just before that block's closing `})();`, where it can see those names. There it wraps four
functions: `openBig` (start the plugin), `closeBig` (stop it), `drawBig` (refresh the notification and reword the
hints) and `bigTop` (hide the web version's "Earbuds" toggle, since the buttons are always on in the app). In a
normal browser `Capacitor.isNativePlatform()` is false and the file does nothing.

**Calling a plugin from plain JavaScript.** Capacitor injects `window.Capacitor` into the WebView, and every
registered plugin appears under `Capacitor.Plugins`:

```js
const Remote = Capacitor.Plugins.HoopsRemote;
Remote.addListener("signal", e => sig(e.k));      // "a", "b" or "u"
await Remote.start({ mode: "sets", title: "Roll-Up Drill", text: "Set 1 · 0 missed" });
```

Plugins from npm (like Preferences in step 12) are registered by `npx cap sync`. A plugin that lives inside the
app must be registered by hand in `MainActivity.onCreate`, **before** `super.onCreate()`.

**Limits to know.**

- Hold to close a set only works with the screen on. With the screen locked Android reports volume presses with
  no "released" event, so use a double press there.
- Earbud buttons reach the app only while it's the last app that played sound. The app's beeps
  usually make that true; if another app played music since, start that set with a tap or the volume buttons.
- iPhone has no supported way to use the volume buttons. A $8 Bluetooth camera-shutter remote is the plan there.

**How it was checked.** `./gradlew assembleDebug lintDebug` builds with no lint issues. The page side was tested in
headless Chromium with a stand-in for the plugin: the logger starts it, signals log misses, undo and set done, the
notification text updates, and closing the logger stops it. It still needs a try on a real phone, with the screen
on and then locked.

## Step 12. Saving progress where the system won't clear it

The page saves your progress to `localStorage`. Capacitor recommends its
[Preferences plugin](https://capacitorjs.com/docs/apis/preferences) for anything you can't lose, because the
system can clear a WebView's storage to free space (mostly an iPhone problem, and the iPhone version will come
later). Preferences are stored in an ordinary app file (`SharedPreferences` on Android).

```bash
npm i @capacitor/preferences
npx cap sync android     # registers the plugin in the Android project
```

`native-web/native.js` wraps the page's `persist()` so every save also goes to Preferences. When the app starts,
the page loads `localStorage` straight away (so the first screen is instant), then reads Preferences and switches to
that copy if there is one. If you save something before Preferences answers, which takes a few milliseconds, the
newer in-memory progress wins. The first launch after this update copies existing progress into Preferences.

## Step 13. Automatic updates on your phone with Obtainium

[Obtainium](https://github.com/ImranR98/Obtainium) is an open-source Android app that watches a
GitHub repo's Releases and installs each new APK, so you get updates without Google Play.

**What CI does.** On every push to `main` (or a manual **Run workflow** on `main`), once the signing secrets from Step 5 exist,
[`android.yml`](../.github/workflows/android.yml) also builds a release APK signed with the upload
key and publishes it as a GitHub Release tagged `v0.1.<run number>` (matching the app's
`versionName`, so Obtainium reads the version correctly). Android only installs an update when it's
signed with the same key as the installed app. Debug APKs get a fresh random key on each CI
machine, which is why only the signed release APK is published.

**Set up the phone (once).**

1. Install Obtainium from its [GitHub Releases](https://github.com/ImranR98/Obtainium/releases) or
   F-Droid.
2. If you installed a debug APK from the Actions tab, uninstall it first: it has a different
   signature, so the release APK can't update it. This clears progress saved on the phone.
3. In Obtainium, tap **Add app**, paste `https://github.com/loyeleye/hoops-ladder`, then **Add**
   and **Install**. Or open `obtainium://add/https://github.com/loyeleye/hoops-ladder` on the phone.
4. Allow Obtainium to install apps when Android asks.
5. In Obtainium's **Settings**, turn on background update checks and pick how often to check.

**How automatic is it?** On Android 12 or newer, Obtainium installs updates in the background
without asking, as long as it installed the app itself (step 3) and the app targets a recent SDK
(ours targets 36). Some phones still show a prompt: Xiaomi/MIUI and a few others block silent
installs, and battery savers can delay the background check. On Android 11 or older, Obtainium
downloads the update and shows a notification you tap to install.

**Google Play later.** Play re-signs apps with Google's app signing key, so the Obtainium copy and
the Play copy have different signatures. Switching from one to the other means uninstalling first.
To keep both, give the Obtainium build its own `applicationId` (for example with a suffix).

## Step 14. Demo clips that play inside the app

The web version can't embed YouTube, so each drill part links to the right second of its source video and the
phone leaves the app. In the app, `native-web/native.js` catches a tap on any YouTube link (demo chips, drill
sources, links in your Coach lists) and opens a full-screen player sheet instead:

- **Starts at the clip's start and loops at its end.** The page's clip data (`CLIPS` and `STEP_CLIPS`) already
  has `[videoId, start, end, label]` for each part. The chips only carried the start (`&t=`), so `native.js`
  wraps `clipLinks()` to add a `data-end` attribute. Turn Loop off and the video plays on past the clip.
- **Half and three-quarter speed** through YouTube's own `setPlaybackRate`.
- **"YouTube app"** opens the full video outside the app, as before.
- **Offline**, the sheet says the clip needs a connection; the step animations still work.

**How it's built.** It uses YouTube's [IFrame Player API](https://developers.google.com/youtube/iframe_api_reference):
the first clip loads `https://www.youtube.com/iframe_api`, then each clip is a `YT.Player` on the
privacy-enhanced `youtube-nocookie.com` host. The loop is a 200 ms timer that seeks back to the start once
`getCurrentTime()` passes the end, so it also catches someone scrubbing past the end. A drill timer that's
running pauses when you open a clip, as it did for the old links.

**One Android change.** Capacitor sends any page load on another site out to the browser, which is right for the
app's own page but would break the YouTube iframe as it loads. `MainActivity` swaps in a `BridgeWebViewClient`
that lets loads *inside a frame* (`!request.isForMainFrame()`) stay put, and keeps the old behavior for the
page itself.

**Why no mirror button.** Mirroring would mean flipping the YouTube player with CSS, and YouTube's API terms
don't allow changing how the player shows a video. Mirror, frame-by-frame and offline playback wait for our own
recorded demos, which can ship inside the app as short MP4s.

**Privacy.** Playing a clip connects to YouTube, so the privacy policy (`site/privacy.html`) and the Data safety
notes (`store/play_console_notes.md`) say so. Nothing loads from YouTube until you open a clip.

## Step 15. Voice commands during drills and in the rep logger

Android's WebView has no `SpeechRecognition`, so the web version's Voice button was hidden in the app. Now the
app has its own small plugin, `HoopsVoice` (`android/.../voice/HoopsVoicePlugin.java`), and `native-web/native.js`
connects it to two screens:

| Screen | How to turn it on | Words |
|---|---|---|
| Drill timer (handling, body) | **Voice** button beside Pause / Skip / End. It stays on for later drills until you turn it off | "pause" (or "stop", "wait"), "go" (or "resume", "ready"), "lost it", "faster", "slower", "skip" |
| Rep logger (shooting, finishing) | The page's own **Voice** button | The web version's words: "miss", "done", the number made ("eight"), "undo", "short", "long left"... |

**How the plugin listens.** Android's `SpeechRecognizer` hears one phrase and stops, so the plugin starts it again
after every phrase or silence until the page calls `stop()`. It prefers the phone's **on-device** recognizer
(`createOnDeviceSpeechRecognizer`, Android 12+, when the English pack is downloaded), so audio stays on the phone,
and falls back to the regular recognizer with `EXTRA_PREFER_OFFLINE`. On Android 13+ it passes the command words as
`EXTRA_BIASING_STRINGS`, which helps short words like "miss" win over look-alikes. When the app goes to the
background or the screen locks it gives the mic back, and picks up again when you return.

**Fast but not jumpy.** The timer acts on *partial* results, so "lost it" lands mid-phrase, and only once per
phrase. The logger waits for the whole phrase, because there the count matters ("eight" vs. "eight... no, seven").

**Not hearing itself.** The app talks (tips, "Paused", the countdown's "Go"). Anything heard while it's speaking,
and for 0.3 s after, is ignored. Each word also only works when it makes sense: "go" does nothing while the clock
runs, "lost it" only counts during a dribbling part, "faster" only when there's a beat.

**Still to do.** A wake word ("Yo Ladder") and recording your own: try it in the gym first and see whether false
triggers happen. Listening with the screen locked needs a microphone foreground service, which Android 14 only
allows to start while the app is open.

The `<queries>` entry in `AndroidManifest.xml` lets Android 11+ show the app the phone's speech recognizer.

## Step 16. Live form check from the camera

The web version can only analyze a clip you filmed with the camera app, because Claude-hosted pages can't open
the camera. The app can, so the Form tab now has **Live form check (camera)**. Prop the phone up side-on, start
shooting, and after each shot the app says one short cue and shows the numbers.

**Same numbers as a clip check.** `native-web/native.js` doesn't have its own shot math. It keeps the last five
seconds of pose frames and, for each shot, hands the page's own `compute()` the 2.5 s before the shot plus the
follow-through, resampled to the 10 frames a second that `compute()` expects. So the Line Test drift, dip knee
angle, ball-leads timing, forearm at set point, arm extension, follow-through hold, tempo and stop-on-the-way-up
all mean exactly what they mean for a clip.

**Finding each shot.** A shot starts when the shooting wrist goes above the nose, and ends when it comes back
below the shoulder (the follow-through is over) or 1.8 s later. Ending at the nose cut shots short: a set point
at forehead height, or one jumpy pose frame, looked like the end. The next shot can start 0.8 s later at the
earliest, and only after the hand has come down. A raised hand with no dip or no long arm (knee angle over 165°,
arm under 120°) is a wave or a catch, not a shot, and is skipped.

**Checked on real clips.** Ladi's 13 phone clips (side-on from the floor, Pixel, 1 to 4 s) were played into the
live mode as a fake camera. 11 gave one shot each. The other two had the shooter too far away or the feet out of
frame, and got the "step back" message or nothing.

**The pose model in video mode.** The clip check uses MediaPipe's `PoseLandmarker` in `IMAGE` mode, one frame at a
time. Live uses a second landmarker in `VIDEO` mode (`detectForVideo`), which tracks between frames, so it's
steadier and faster. It runs at up to 15 frames a second on a 480 px copy of each frame, the same size the clip
check uses, so the thresholds match.

**Cues.** Only the biggest "Fix" on each shot is spoken, in this order: drift, ball-leads timing, set point, tempo,
extension, hold, dip. A clean shot gets "Good shot." Turn **Cues** off to read them instead. (They're spoken with
the phone's own voice, so voice commands from step 15 ignore them.)

**Saving.** When you tap Done, the session goes into your form history as one entry: the median of each number
across your shots, and each check's most common status. Like a clip check, it earns Shooting XP twice a day at most.

**Camera permission.** `getUserMedia()` asks Capacitor's WebView, which asks Android for the camera the first time,
the same way Coach recording does (step 7). Nothing is recorded or stored; only the numbers are.

**Next.** Ball tracking (make/miss, arc and entry angle, where the ball hits the glass) needs a ball detector on top
of the pose model. Takeoff foot and finishing hand for layups can come from the same pose frames.

## Step 17. Matching the beat to your real dribble

On any timer part with a beat (D2 Rep Count, volume drills), the player now has **Match my dribble** under the
beat slider. It pauses the beat, listens with the mic for 8 seconds while you dribble at your own pace, and offers
what it heard: "You: 120 per min · steady, high confidence", with **Use it**, **Again** or **Cancel**. Use it sets
the beat (rounded to the slider's 0.05 steps) and re-times the reps left, the same as moving the slider.

**How it hears a bounce.** `getUserMedia` with echo cancellation, noise suppression and auto gain off (they'd
smooth out the thuds), then a 220 Hz low-pass filter, because a bounce is mostly a low thud and squeaks and voices
are higher. Every animation frame it measures the loudness; a bounce is a jump to 3× the recent median and 1.3×
the previous frame, at least 0.18 s after the last bounce.

**From bounces to a speed.** The median gap between bounces gives the speed, so one missed or doubled bounce
doesn't throw it off. If fewer than 60% of the gaps are close to the median, it says it couldn't hear a steady
bounce. Steadiness comes from how much the gaps vary (coefficient of variation under 8% is "high confidence").

**Noisy gyms.** Put the phone on the floor close to you so your ball is the loudest. If voice commands (step 15)
are on, they pause while it listens, since Android lets only one thing use the mic.

**Not yet.** Counting real bounces during the whole set (instead of beat ticks), and treating a gap in the
bounces as a lost ball, need the mic to stay on during the set. That's the next step for this feature, along with
camera tracking of the dribbling hand to help in a noisy gym.

## Step 18. Your own music during drills

Start a playlist in Spotify, YouTube Music or any other music app, then open Hoops Ladder and run your drills. The
music keeps playing, and while the app talks ("Paused", the countdown, tips, "8 for 10") it dips and comes back up.

**How Android shares the speaker.** Apps ask for *audio focus* before they play. Asking for full focus
(`AUDIOFOCUS_GAIN`) tells a music app to pause. Asking for `AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK` says "I'll talk for
a moment, keep playing quietly", which is what navigation apps do for directions. Since Android 8 the system turns
the music down by itself and back up when the focus is given back, so it works with every music app, no account or
SDK needed. (A podcast or audiobook app may pause instead, because talking over speech is hard to follow.)

**The pieces.** `HoopsAudio` (`android/.../audio/HoopsAudioPlugin.java`) has `duck()` and `unduck()`. In
`native-web/native.js` (section 6) every `speechSynthesis.speak()` calls `duck()`, and once nothing has been spoken
for a second it calls `unduck()`. The second of slack keeps a "3, 2, 1, Go" countdown from pumping the music up and
down. If the page never says it's done (it froze, or the app went to the background mid-cue), the plugin brings the
music back on its own after 10 seconds. Beeps aren't ducked; they're too short.

**Things to know in the gym.**
- While the rep logger is open, the volume and earbud buttons log reps (step 11), so change the music's volume in
  the music app, its notification, or the lock screen.
- Music from the phone's speaker makes voice commands (step 15) and **Match my dribble** (step 17) harder to hear.
  With earbuds it's much better. Some phones' speech recognizers also dip or pause music while they listen.

**Ideas for later.** Play / pause / skip buttons for whatever is playing, inside the app (any music app, but needs
the "notification access" permission to see other apps' media sessions). Or a Spotify integration to pick a
playlist from the app (Spotify's App Remote SDK: needs a Spotify developer app, their approval for more than 25
users, and the Spotify app on the phone). YouTube Music has no public API for this.

## Step 19. Music controls inside the app

Back, play/pause and skip for whatever is playing (Spotify, YouTube Music...), without leaving the drill. An art
panel picked the design from four mock styles (floating disc, top capsule, edge tab, built in); the reviews are in
the project's `hoops-app/reviews/music-controls/`.

| Where | What you see |
|---|---|
| Drill timer and rep logger | A full-width row under the top buttons: song, artist and app, then back, play/pause, skip |
| Tabs | The same controls in a mini-player above the tab bar |

**Turning it on.** Android only lets an app see other apps' music once you turn on **notification access** for
it. When something is playing and access is off, the tab bar shows *Control your music from here* with **Set up**
(opens the setting) and **×** (asks again in 14 days). Phones on Android 13+ block this setting for apps installed
outside the Play Store (like the Obtainium builds): if the switch is greyed out, open **Settings → Apps → Hoops
Ladder → ⋮ → Allow restricted settings**, then try again.

**How it works.** `MusicListenerService` (`android/.../music/`) is an empty `NotificationListenerService`: it
exists only because Android grants the access to one. With access on, `HoopsMusicPlugin` asks
`MediaSessionManager.getActiveSessions()` for the music apps, skips the app's own rep-logger session, follows the
one that's playing (or the most recent, so a paused song can be resumed), and sends its title, artist and state to
the page. Buttons call that session's `TransportControls`. Without access the plugin can still say whether
anything is playing (`AudioManager.isMusicActive()`), which is how the setup bar knows when to show.

**Never a logged miss.** The timer pauses on a tap anywhere and the logger logs a miss on a tap anywhere, so the
row sits inside a 10 px guard that keeps every touch starting there (taps, holds, swipes) to itself. Once the row
has shown during a drill it keeps its space until that screen closes, so the clock and number pad don't jump when
a song ends. Skips need 0.6 s between them, so a double tap is one skip.

**Looks.** White controls on navy, no orange (orange is the drill's own colour), and nothing animates. Paused
music keeps its controls, because that's when you want play; they go 2 s after the music app's session ends.

**Earbuds and volume buttons** still log reps while the logger is open (step 11), so the row is how you control
music there.

**Ideas for later** (from the panel): a smaller, dimmer row while you work that grows during rests, and the
real album art.

## Step 20. Adding a coach's drills one at a time, with videos from YouTube

**Add from your coach** on the Coach tab now has two ways in:

| Mode | What you do |
|---|---|
| All at once | The same as before: type, paste or say every drill, one per line |
| One at a time | Three short steps per drill: **1. Drill** (type or say its name, pick the skill), **2. Video** (find it on YouTube, paste a link, record a clip or attach one from the phone), **3. Goal** (Check off, Makes, Reps, In a row or Time, plus sets). **Save, add another** keeps the same list going |

**Picking a YouTube video.** *Find it on YouTube* opens the YouTube app, already searching for the drill's name.
Pick the video, tap **Share**, then **Hoops Ladder**: the app comes back with the video on that drill, labelled
with its title. It works the same from Chrome or any app that shares a link. A link shared while a drill on the
list is open for editing goes to that drill; with nothing open, it starts a new drill named after the video.

**How it works.** The manifest adds a second `intent-filter` to `MainActivity` for `ACTION_SEND` with
`text/plain`, which is what makes Hoops Ladder show up in Share menus. The activity is `singleTask`, so a share
while the app is open comes in through `onNewIntent()`. Capacitor's `BridgeActivity` also passes the intent that
started the app there, so one place handles both. `HoopsSharePlugin` (`android/.../share/`) sends the link and
its subject (YouTube puts the video's title there) to the page as a `shared` event, or keeps it for `take()` if
the page isn't listening yet. When Android rebuilds the app after closing it in the background it hands back the
old intent, so `onCreate()` drops a share it has already seen. In `native-web/native.js`, section 9 passes each
share to the page's `coShared()`.

**Nothing gets lost on the way.** The drill you're adding is saved on the phone (`localStorage`,
`hoopsLadder.coWiz`) on every change, so a trip to YouTube, or Android closing the app while you're there, picks up
where you left off. Clips recorded for it are tagged with the drill's id before it's saved, so they show up under
it afterwards. Back steps back through the three steps before it leaves the tab.

**Goals.** They use the same steppers and limits as custom goals on built-in drills (`GL_LIM`: makes and reps move
by 5, in a row by 1 from 2, time by 15 s). Each saved goal becomes the starting goal for the next drill. Any
drill on the list can change its goal from **Edit**, including ones added all at once, and the goal shows on the
list (*20 makes × 3 sets*).

## Step 21. Left/right, depth and arc

Shoot360 splits every shot into three parts: **left/right** (alignment), **depth** (short or long) and **arc**. The
app already let you tag a miss Short, Long, Left or Right. This step gives each part its own drill, coaching and
camera check.

**Three drills** (Drills → Shooting). Each one works on one part and says where to put the phone for it (`cam` on
the drill: `behind` for left/right, `side` for depth and arc):

- **Rim Line Shots** (left/right): 10 shots each from 5 ft, the free throw line and the top of the key, all on the
  line straight out from the rim, with the phone behind you.
- **Depth Calls**: the phone calls an aim point before each shot (just over the front rim, the middle, the back of
  the rim). Same form, new target.
- **Arc Calls**: the phone calls low, normal or high arc.

Calls drills now save makes and short/long misses by call (`it.cb`), shown in the drill summary and in **Arc and
depth** on the Progress tab, with a ★ on the call that goes in most often.

**Swish.** In Buttons and Shot-by-shot logging you can mark a make as a swish (the Swish button, "That was a swish"
after a make on the shot-by-shot screen, or say "swish"). Progress shows what share of makes were swishes, since a
swish means depth and arc were both right. Sets mode can't tell makes apart, so it doesn't count there.

**Left or right, by hand.** Miss advice used to treat left and right as one "side" miss. It now uses your shooting
hand (the Form tab's Right-handed / Left-handed switch): misses to the guide-hand side (left for a right-hander)
point to elbow flare or the ball crossing your face, and Rim Line Shots; misses to the shooting-hand side point to a
pushing guide hand, and Guide Hand Slides.

**Fix after three.** When three tagged misses in a row share a direction, the logger says and shows one fix ("Three
short. Legs under the ball, up and over the rim."). It waits for three more tagged misses before saying another.

**Form check from behind.** The Form tab has a **Camera** switch: From the side (balance, timing, set point, arc) or
From behind (left/right). The behind check (`computeBehind`) measures:

| Check | How | Good |
|---|---|---|
| Elbow under the ball | forearm angle from vertical at the set point; + = elbow flared out | within 10° |
| Ball line at release | wrist sideways from the shooting shoulder, in shoulder widths; + = outside the shoulder | −60% to +15% |
| Guide hand at release | guide wrist moving toward the ball from set point to just after release | under 12% |
| Side-to-side balance | hips moving sideways from the dip to the release, in % of height | within 3% |
| Stance width | feet apart at the dip, in shoulder widths | 0.7 to 1.6 |

From behind the face is hidden and the pose model can mix up left and right, so the shooting arm is simply the one
whose wrist gets highest, and "toward the shooting hand" is measured from the guide shoulder to the shooting
shoulder in the picture. That makes it work for either hand and with the phone's selfie camera. Live form check uses
the same switch: from behind, a shot starts when a wrist goes above the head (estimated from the shoulders), and a
dip of under 1.5% of your height means it wasn't a shot.

**Arc distance.** Measure arc used to assume every shot was a 22 ft three. Pick where you shot from (8, 14, 17 or
22 ft) and the entry angle is worked out for that distance: tan(entry) = tan(launch) − 2h/d, with the release
h = 2 ft below the rim.

**Next.** Ball tracking will plug into these drills one part at a time: Rim Line Shots reads left/right from the
phone behind you, Depth Calls reads where the ball lands past the front of the rim, and Arc Calls reads the entry
angle, each from the camera position that drill already asks for.

## Step 22. Warm-up and cool-down routines

Every recommended workout already started with the 4-minute Body Warm-Up and ended with the 3-minute Cool-Down
Stretch. Now there's a choice of each, and any of them can be run on its own, like before a game.

| Routine | Kind | Length | For |
|---|---|---|---|
| Body Warm-Up | warm-up | 4 min | Most days (the default) |
| Full Dynamic Warm-Up | warm-up | 8 min | Long sessions, cold gyms, stiff days: high knees, butt kicks, carioca, world's greatest stretch |
| Easy Start Warm-Up | warm-up | 7 min | Stiff knees, ankles or hips, or coming back from time off: starts on the spot, no hops or fast runs |
| Club Warm-Up | warm-up | 7 min | The Never Too Late adult club's warm-up: three laps building to full speed, skips, hip CARs, lunges, leg raises to the ball, carioca, butt kicks, jump skips |
| Club Warm-Up + Floor Work | warm-up | 10 min | The same club warm-up on days with the other coach, then plank, wall sit, push-ups, burpees and ball twists |
| Pre-Game Warm-Up | warm-up | 9 min | With a ball before a game: dynamic moves, handles, form shots, layups, mid-range, two sprints |
| Cool-Down Stretch | cool-down | 3 min | Most days (the default) |
| Full Cool-Down | cool-down | 8 min | After a hard session or a game: legs, hips, lower back and shoulders |

**Picking yours.** On the Today tab the warm-up and cool-down rows now have the ⇄ button. It opens *Pick your
warm-up* (or cool-down); the one you pick goes into every recommended workout until you change it
(`S.settings.rt = {warm, cool}`). Longer routines take their minutes out of the workout like any other drill.

**Drills → Body.** A fourth tab lists every routine, marks the one your workouts use, and opens any of them to run
on its own. The workout builder lists them in their own *Warm-up and cool-down* group, and with *Keep Cold 3s and
the warm-up first* on, any warm-up stays first and any cool-down stays last.

**Switch sides.** Halfway through a part that says *each leg*, *each side*, *each foot* or *each arm*, the timer
beeps and says "Switch sides". Halfway through *both directions* or *one way, then the other* it says "Other way".

**How it's built.** A routine is an ordinary timer drill with `body: true` and `rt: "warm"` or `rt: "cool"`, so the
player, XP and history work as before. `rtPick(k)` returns your pick (or the default), `FIXED` covers every routine
so the recommender never swaps them out, and `slotOf()` puts them in the *Body warm-up* and *Cool-down* slots.
Adding a routine (like a club's own warm-up) is one more entry in `DRILLS` with `rt` set.

## Step 23. Workouts that work like playlists

Saved workouts already lived behind **Plan · Change** on the Today tab. This step brings them out front and makes
them play through like a playlist.

| Where | What you get |
|---|---|
| Today, under *Today's workout* | A row of workout cards you can swipe: **Recommended**, each of your workouts, then **All workouts**. The one that's on says *▶ Playing*. One tap switches, even halfway through a session |
| All workouts | Your workouts with **Edit** and **Duplicate**, the stay-on switch, and **Starter workouts** to add or play |
| Any drill, under its steps | **Save to a workout**: tick the workouts it belongs in, or start a new one with it |
| Today, while you train | A progress bar (*3 of 7 done · about 12 of 37 min*), and **⋯** on each drill of your own workout: skip it today, take it out, or edit the workout |
| After you log a drill | The toast says what's up next with a **Start** button, so you go straight to the next drill (or the next run of timed drills) |

**Switching keeps your work.** Done is still "logged today", so a drill you've done shows ✓ in any workout that has
it. Drills you did that aren't in the new workout are listed under it as *Also done today*.

**Stay on until I switch.** Off (the default), a workout you pick is for today and tomorrow goes back to
Recommended, like before. On, it stays on day after day. `planRoll()` runs before each render and moves a
stay-on pick to the new day, clearing that day's skips and add-ins.

**Starter workouts** (`STARTERS`): Quick 30, Full gym day (about 80 min, with the full warm-up and the longer
stretch, and it says to keep the next day light),
Shooting day, Finishing day, Handles with no hoop, and a Game-day tune-up with no jumping. Adding one copies it into
My workouts so it can be changed; the copy remembers which starter it came from, so the starter leaves the list.

**Order rules still hold.** `wOrder()` is the builder's rule in one place: Cold 3s and the warm-up first, the
cool-down last, and finishing or jump work brings in your picked warm-up (step 22). Starters that use the plain
Body Warm-Up and Cool-Down Stretch get your picked routines instead when you add them. Saving a drill to a workout from the drill uses it too.

**Not here on purpose.** No streaks and no "workouts in a row": long days come with a note to go light the next
day, and the 250-shot warning in the builder stays.

**Data.** `S.rec.plan` gains `skip` (drill ids skipped today) and `stay`; `S.rec.stay` is the switch;
workouts may carry `from` (the starter id). Older saves load as they are.

## Step 24. Animations and demo links for every warm-up and cool-down

**What changed.** Every routine on the Body tab now opens to *The parts*: one row per move with an animated
figure, a one-line how-to, and (for the less familiar moves) ▶ links that jump to a short YouTube demo at the
right moment. The same animation shows in the player under *Show the move* while that part's timer runs.

**One move, many routines.** The animations live in a shared moves library inside the vector engine (`BV`):
`jog`, `highknee`, `carioca`, `wgs` (world's greatest stretch), `hipcar`, `frank` (leg raise to the ball),
`jumpskip`, `plank`, `wallsit`, `pushup`, `burpee`, `balltwist`, `fig4`, `child` and about 30 more. Each entry is
an animation plus its note. A routine lists one move per part in a new field, `mv`:

```js
{id:"b_club", ..., phases:[["Lap at half speed",60], ...], mv:["jog","lap","sprint","skip","hipcar", ...]}
```

so adding a routine reuses the moves without drawing anything new. `mv` must have one key per phase.

**Demo links.** `MCLIP` maps a move to its demo clips (`[videoId, start, end, label]`), and any routine with `mv`
gets its clip links from it. Moves that are obvious from the animation (walking, jogging, squats) have none. The
clips were picked by their titles and channels, so swap any that turn out to be poor.

**Lying and kneeling poses.** The figure used to stand its lowest foot on the floor, which sank planks, bridges
and stretches into the ground. `solve()` now finds the lowest point of the whole body (feet, knees, hips, head,
elbows, hands) and puts that on the floor, and an animation can draw a ball that follows the hands
(`ball:(t,pose)=>({x,y})`).

## Step 25. Film a rep and compare it with the demo

Every drill with a demo animation now has a **Film a rep** card in its sheet. **Compare** opens a full-screen view
with the demo on the left and your clip on the right.

**Getting the clip.** *Record a rep* opens the camera inside the app (`getUserMedia` + `MediaRecorder`, the same
web APIs as the Coach recorder in step 7, no sound). It counts down 5 or 10 seconds with a beep each second so you
can put the phone down and get to your spot, then records 6 or 10 seconds and stops by itself. Both choices are
saved in settings (`cmpDelay`, `cmpLen`). *Pick a clip* takes a video you already filmed. Where the page can't open
the camera (a Claude-hosted page), that button is the only one and the phone's own picker offers the camera.

**Watching them together.** *Play both* starts your clip and the demo from the top at the same time. ½× and ¼×
slow both down: the video through `playbackRate`, the demo by advancing its animation clock more slowly (the demo
animations are drawn from a time value, so any speed works; the older GIF demos play at their own speed). ◀ ▶ step
your clip a tenth of a second at a time, *Mirror me* flips it for selfie-camera clips, and the step chips switch
which part of the demo loops. Your clip is painted into a canvas every frame so the skeleton can be drawn on top
in exactly the right place.

**Notes from the pose model.** The clip is read the same way as a form check: 10 frames a second, each scaled to
480 px, through the `PoseLandmarker` in `IMAGE` mode. Then the notes depend on the drill's skill:

| Skill | Checks | How |
|---|---|---|
| Shooting | The form check's own numbers, from the drill's camera angle (`CHECK_VIEW`, else the drill's `cam`) | `computeSide` or `computeBehind`. The drill's own checks (`CHECKS`) come first, then the worst of the rest, three at most |
| Handling | Low stance, Eyes up, Stay level | Bent knees: knee angle 155° or less, or the thigh showing 90% or less of the shin's height (bent knees shorten the thigh from the front and the side). Eyes down: the nose drops more than 45% of the way from the ears to the shoulders. Level: how far the hips move from their median height, as a share of your height |
| Finishing | Knee drive, Reach at the top, Soft landing | The top of the jump is where the hips are highest (it needs a rise of 4% of your height). Knee drive: the higher knee there, as an angle from hanging straight down. Reach: the higher hand above the head with the arm 150° or straighter. Landing: knees bend in the 0.6 s after the hips come back down |

Each note has **See it in your clip**, which pauses and jumps your clip to the frame the number came from (the
dip, set point or release for shots, the most upright frame for stance, the top of the jump for knee drive).
Warm-up drills get the side-by-side but no notes yet.

**Checked on real clips.** Ladi's 13 side-on shooting clips gave shooting notes on 11, the same two misses as the Form tab (too far away, feet out of frame).
They were also run through the handling and finishing checks to make sure nothing breaks on real footage, but
there are no handling or finishing clips yet, so those thresholds are a first guess to tune.

**Privacy.** The clip lives in memory and is gone when you close the screen. *Keep clip* saves it with your
training videos (step 7), named after the drill, so it shows in My videos on the Form tab. Android's back button
closes the compare screen first.

## Step 26. Film study: make the read on real film

Film study is on the **Coach** tab. Each set is a run of moments from YouTube breakdowns by NBA, pro or college
players, or a few vetted coaching channels (Thinking Basketball, Hoop Intellect, BBallBreakdown, The Film Room,
Coach Frikki, Basketball Scoring Coach). The presenter's read is the right answer. When two sources read the same
clip differently, the higher level wins and NBA players have the final say.

**How a moment plays.** The video plays **muted with captions off** from the scene's start and pauses on the frame
of the read. The narration and captions often say the answer right at that moment, which is why they're off. Then
the moment's court diagram and the question ease in under the paused player. After you pick, *Hear … explain it*
rewinds to the scene's start (or to `from`, when the explanation comes first) and plays with sound to `end`, so the
presenter is never cut off mid-sentence.

**YouTube's rules shape the screen.** Nothing may be drawn over the embedded player (the Required Minimum
Functionality's "Overlays and frames"), and the app may not capture or keep frames (Developer Policies III.E.1).
So the paused player stays on top, untouched, and the labels live in our own diagram underneath. The player is
YouTube's IFrame API on the privacy-enhanced youtube-nocookie.com host, at least 200 px tall. Pausing, seeking and
muting all go through the API. A muted embed turns YouTube's auto-captions on, so the app switches them off with
`setOption("captions", "track", {})` when the player is ready, when the captions module loads (`onApiChange`) and
every 0.4 s as a backstop. The replay leaves them off; the player's CC button turns them on. The pause is a
50 ms timer on `getCurrentTime()`, so it lands within about a frame or two.

**Levels.** *Basics* plays the moments tagged `B`, labels the players who matter and makes their vision cones glow
(fading from invisible to about 45% and back). Everyone else is faded. *Intermediate* plays every moment, draws
every cone the same and labels only you, because spotting who matters is part of the read. Titles and questions
never name the cue or the answer, and the choices are shuffled every time.

**The diagram.** A half court at 10 px a foot (a 500 × 400 `viewBox`, basket at the top). Each player is a dot with
a cone toward where they're looking (`face`), drawn as a radial gradient. Moments without a built-in diagram show a
*Who's who* list instead. After answering, **Place the players** opens an editor under the paused frame: tap to add
teammates or defenders, drag to move, tap a player and drag the white dot to turn their cone, and mark key players.
Saved diagrams go in `S.film.dia` (on the phone and in your account). **Flag this moment** saves a note when a pause,
answer or diagram is off. *Copy your diagrams and flags* on the Coach tab puts both on the clipboard as JSON, ready
to build into the sets.

**Where the sets live.** One JSON file per set in `film/sets/` (`s1.json`, `s2.json`, …). Each moment has a video
source, `start`, `pause`, `end` (and optional `from`) in seconds, a level, a neutral title and question, 2 to 4
choices with one `ok`, the answer, the presenter's words, a `cast` list that starts with YOU, and an optional
`court`. Moments are `checked` once a person has confirmed the pause against the video; a set with none checked
shows a *Draft* tag. To add or change a set, edit its JSON and run:

```bash
node tools/build_film.mjs           # checks every set, then writes them into www/index.html
node tools/build_film.mjs --check   # checks only, and fails if www/index.html is out of date
```

**What's kept.** Each finished run (set, level, how many you read right) in `S.film.runs`, your level choice, and any
diagrams and flags. No XP: film study is study, not a workout, so it doesn't touch your levels or the session
calendar.

## Step 27. Coach sessions: film the coach, then your try

For practice with a coach. **Coach tab › Start coach session** (or **Coach** in the workout player) opens a separate,
dark, full-screen mode built for the court. A back arrow returns to the app and leaves the session running. A pill
above the tab bar, *Back to session*, stays on every tab until the session ends. The storyboard and the reasons behind
each screen are in the project files (`hoops-app/coach-session/coach_session_storyboard.html`).

**Setup.** Two questions, both remembered: the coach's name, and whether the phone is propped up or someone is holding
it. The first time with a coach, Start stays off until you tap *They said yes*: ask before you film someone. The answer
is kept per coach in `S.coach.ok`.

**Topics and pieces.** A session (`S.coach.sess`) is a list of topics. Each topic keeps its pieces in the order they
happened: `c` the coach on camera, `m` your tries (numbered), `t` voice notes, and `l` links. A topic can also hold
`hw`, the id of the take-home drill made from it. *Film coach* starts a new topic when the current one already has a
try. *Film me*, *Talk* and *Link* add to the current topic. Tapping a topic's name makes it current. The camera opens
only when you film (or for Rewind, below), so there's no live preview on the board.

**Recording.** The camera is `getUserMedia` + `MediaRecorder` at 2.5 Mbps with sound, like the Coach recorder in
step 7. A recording stops at 5 minutes (about 19 MB).
- *Propped*: a 3-second count with a beep each second, so walking away doesn't end up in the clip. Then one
  recording per turn. *My turn* and *Again* drop markers, and recording keeps going. A coach demo and your tries can
  share one file, and each piece is a part of it (`v` the file, `a` to `b` in seconds).
- *Handheld*: one clip per tap, with a single stop button.

**Replay and compare.** *Done* opens the replay on your try by itself, looping only its own part at ½×. *Compare*
puts another piece (the coach first) on the left. *Line up* pauses both and gives each a scrubber. Move them to the
same moment, tap *Lock*, and from then on the left follows the right with the same offset. Links open in the in-app
YouTube player (step 14), looping the part you marked.

**Voice notes.** *Talk* records audio only (`MediaRecorder`, Opus where the phone has it). *Feedback* on a replay
attaches the note to that try. Notes are kept as audio.

**Transcripts.** After a voice note or a coach clip is saved, the app turns it into text on the phone, never live.
The page decodes the recording to 16 kHz mono PCM (`OfflineAudioContext.decodeAudioData`, `sesPcm`) and sends it
to the `HoopsTranscribe` plugin (`android/.../voice/HoopsTranscribePlugin.java`). That writes it to a temporary
file and gives the file to Android's on-device recognizer (`createOnDeviceSpeechRecognizer` with
`EXTRA_AUDIO_SOURCE`, Android 13+) in a segmented session, so pauses don't cut it short. Nothing is sent to a
server, and the temporary file is deleted straight away.
- The text is kept on the piece as `tx`. It shows under the note or clip on the board and in the replay, and gives
  a *Suggested* name at wrap-up (a basketball term from the coach's words, like "Follow-through", or the first
  words). The drill's name and a link's title are suggested too.
- One at a time, and only once filming or talking stops. A failure shows *Try again* (`txs: "fail"`, or `"lang"`
  while the phone fetches its English speech pack). Older phones and the browser keep audio only and show nothing.
- Up to 3 minutes of each piece is transcribed.
The phone's recognizer stops at the first pause, so `sesPcmSplit()` cuts the audio at pauses of 0.35 s or more
(parts of 1.5 to 20 s) and each part is transcribed on its own, then joined as sentences.

**Spoken marks (beta).** In setup, *Say "my turn"* (off by default, `S.coach.sesVoice`) listens during a propped
recording: "my turn" marks your try, "again" or "one more" marks another, and "done" stops and opens the replay.
The recording screen has a *Voice on/off · beta* button to switch it mid-session. In the app it borrows the live
`HoopsVoice` listener from step 15 (`hoopsSesVoice` in native.js); in a browser it uses the page's speech
recognition. The camera's own recording holds the mic at the same time, and some phones give the recognizer
silence while it does: then nothing is heard, and taps keep working.

**Links and shared videos.** While a session runs, the app pushes an Android sharing shortcut, *Session · Mo*, that
shows in the share sheet. Ending the session removes it. A link shared through it goes to the session's *Add a link*
screen and never to a take-home drill. The plain *Hoops Ladder* target still works as in step 20. Videos can be
shared in too (`video/*`): the plugin copies the file into the app's cache, the page reads it back as a Blob, and it
asks *Coach or Me*: Coach starts a new topic when the current one already has a try, and Me becomes the topic's next
numbered try. Several shares wait in line and are asked one at a time. With no session running, the first shared video
asks where shared videos should go (My videos, or start a coach session with it) and remembers the answer in
`S.settings.shareTo`. Change it on the Coach tab's session card (*Videos shared in with no session running*).
- `HoopsSharePlugin.sessionStart/sessionEnd` push and remove the shortcut. `res/xml/shortcuts.xml` declares the
  share target.
- A share through the shortcut carries `target: "session"`.
- The share target only shows on Android 10 and later.

**Best and latest.** In each topic the highest-numbered try is marked *Latest* once there are two, and *Best try* (★)
is your pick: one per topic, set from the star on the replay (or the dock when there's nothing to compare). Both marks
show on the board and in the compare picker. Nothing is deleted because of them.

**Importing past clips** (storyboard frame 21). *Import past clips* on the Coach tab's session card picks several
videos (`<input type=file multiple accept=video/*>`). Each clip's time comes from the MP4's own creation time (the
`mvhd` box), else a date in the file name (`VID_20240428_173912`), else the file's date. More than 3 minutes between
clips starts a new topic. The first clip of a topic with more than one is guessed as Coach, the rest Me, and each can be
switched. Each topic goes to a past session it falls within, else a new session shared with topics less than 2 hours
apart on the same day, and that can be changed (another new session, any past session, or left out). Clips are kept
with the same `sesStore` as filmed ones. New sessions wait under *Finish setting up …* so the topics get named.

**Homework and wrap-up.** *Homework* adds the topic to the take-home list straight away, with the goal chips from One
at a time and the topic's links. The take-home row gets a *Session clips* button that opens the topic. *End* opens the
wrap-up: name each topic, switch on the ones to add to take-home, and Save for a flat 15 XP per session. *Later* keeps
everything and leaves *Finish setting up …* on the Coach tab. A session left alone for 2 hours ends itself the same way.

**Storage and privacy.** Clips and notes go in the same IndexedDB store as My videos, tagged with `ses`, so My videos
leaves them out. Nothing is uploaded. *Delete session* on a past session removes its clips and notes. Take-home
drills made from it stay.

**Rewind: save the last 30 s** (storyboard frame 12). A setup switch, off by default and only for propped sessions
(`s.rw`). While the board shows, the camera runs with no preview and a small *Rewind on* line says so. Two
MediaRecorders share the stream, started 30 s apart, and each starts over after 60 s, so the older one always holds
30 to 60 s. A file from one recorder's own start plays anywhere, which a later timeslice chunk on its own doesn't.
*Save last 30 s* stops that recorder and keeps its last 30 s as a try (`rw: 1`, shown as *Rewind · Try n*), then
opens the replay. Nothing is written until Save. The camera closes whenever the board isn't showing: filming
(which opens its own camera), Talk, a replay, End, closing session mode, or the app going to the background. A
phone that won't run two recorders at once keeps one, restarted every 60 s. Code: `sesRw*`.

**Draw on a frame** (frame 22). *✎ Draw* on a replay pauses it and grabs the frame on a canvas. *Line* is freehand,
*Circle* and *Arrow* follow the drag, with *Undo* and *Clear*. *Save as picture* keeps the frame and the drawing as
one JPEG in the video store and adds a Picture piece (`k: "d"`, `on` the try, `at` the second). It lists on the board
and under its try's replay. Tapping it shows the picture, with *Talk over it* for a voice note. Code: `sesInk*`.

**A link in compare** (frame 18). Compare's chips now include the topic's links, and a topic with a link offers
Compare even without a coach clip. Picking a link stacks the YouTube video above your try (it's landscape). It's a
`youtube-nocookie.com/embed` iframe with the marked part as `start`/`end`, so it loads in the app through the same
`MainActivity` frame rule as step 14. When the IFrame API loads, it attaches to the iframe, loops `a` to `b` on a
200 ms timer, and the speed and play/pause buttons drive both sides. Offline, the iframe area stays blank and the
try still plays. *Full player* opens the step 14 player. Line up isn't offered, because the YouTube player can't be
synced to a frame. Code: `sesCmpLink`, `sesYt*`.

**Trimming and the handoff (pose).** After a recording is kept, the same bundled MediaPipe `PoseLandmarker` as the
form check (Apache-2.0, already in `www/`: `vision_bundle.mjs`, `wasm/`, `pose_landmarker_lite.task`, so it works
offline) reads 4 frames a second in the background, looking for up to two people. It never runs while the camera
records. It finds the first and last frames with someone in them (a palm over the lens, the floor at the end). In a
propped recording with no *My turn* mark it also looks for the handoff, in this order: a second or more with nobody
in frame, the main person changing size or place (6 s either side), two people becoming one, or a still gap of
2.5 s or more. It only suggests. The topic card shows *Suggested: coach 0:00–0:41, try 0:44–1:10* with *Apply*,
*Adjust* (half-second nudges, with that part looping above) and *Not now*. *Apply* changes the pieces' `a`/`b`, or
adds the try piece, and keeps *Undo*. The suggestion is kept in `topic.trim`. The frames stay in memory only. If the
model can't load or finds nobody, nothing shows. `sesPoseSplit()` is the heuristic and can be tested on its own.

**Film this rep against the coach.** A take-home drill made in a session (`item.ses`) whose topic kept a coach clip
or a link gets a *Film this rep* button on its row. It opens the usual compare screen with the coach's clip on the
left instead of the app's animation. It follows *Play both* and the speed, and lines up by time from its start when
you scrub or step. Chips switch the left side to the link, your session try (*Before*) or back to the animation. The
same goes for an app drill's sheet when the topic came from that drill (a session started from the workout player).
A clip you keep there is attached to the take-home drill.

**Quick test.** *+ Quick test* on the current topic opens a counter with the workout logger's + and − (+ a make,
− takes back the last shot, *+ Miss* a miss), the same beeps and buzz. Goals: N makes, makes in a time (the clock
starts with the first shot), or N in a row. *Done · save score* adds a Score piece (`k: "q"`, with `gk`, `goal`,
`made`, `att`, `secs`, `best`) shown on the board and at wrap-up, with *Last time with Mo* from earlier tests on the
same topic. When the topic came from a drill that logs makes, a switch (on by default) also logs it to that drill's
history as `{m, a, xp: 0, q: 1}`, so it counts toward the drill's goal.

**Discard.** Wrap-up has *Discard this session* (tap twice): it deletes the session's clips and notes and gives no XP,
for a session you don't want to keep.

**Not built yet** (from the storyboard): auto-stop when the phone tips toward the floor, and splitting one imported
clip that has both the coach and you in it.

## Step 28. Send clips to a coach

You film a shot burst at Shoot360, or a coach session, and want another coach to see a few of the reps. *Send to
coach* picks the clips, makes one short highlight clip of just those, and hands it to any app with a note like
`Shot 3, 0:04: elbow out 14°`. Or *Save for Mo* drops them into Mo's next coach session as tries.

**Segments, not videos.** The sheet works on a list of segments `{v, a, b, label, note, pf}`: a video id in the
`hoopsLadder.videos` store, start and end seconds inside it, a label, a note, and pose frames for the skeleton (or
null). So it doesn't care where clips come from. Shot bursts call `sendShots(burst, shots)` (from the burst viewer's
`BURST_ACTIONS`), and a coach session calls `sendPieces(session, topic, pieceId)` from *↗ Send* on a replay or
*↗ Send to a coach* on a topic. A shot's note is its two worst checks from its `vals`/`st` (`sndShotNote`). A
session try's note is the coach's spoken feedback transcript, if there is one.

**Making the clip.** `sndBuild` plays each picked segment once at normal speed into a hidden `<video>`, and draws it
on a canvas every animation frame: a 0.8 s title card first, then the video with a label band and, if switched on,
the skeleton. `canvas.captureStream(30)` feeds a `MediaRecorder`, so building takes about as long as the clip. The
note's times are where each segment starts in the finished clip. A single whole clip with no skeleton is shared as it
is, with no re-encode. If the phone can't record a canvas, the full videos are shared instead.

**Sharing, then gone.** In the app the clip is written to the cache's `share/` folder, handed to `@capacitor/share`
with the note as text, and the note is copied to the clipboard too, since some apps drop shared text. The `share/`
folder is emptied 10 minutes later, on the next send and when the app starts. It isn't deleted the moment the share
sheet closes, because some apps (WhatsApp, for one) read the file after you come back. In a browser the file is
shared from memory, or saved as a download.

**Save for a coach.** `S.coach.saved` keeps `{coach, t, title, segs}` with no copy of the video. When a session with
that coach starts (or one is already running), `sesTakeSaved` turns each saved set into a topic of tries, each with
its note. *Any coach* goes into the next session, whoever it's with. The setup screen says how many are waiting.
These tries point at the shot burst's own video, so deleting the session never deletes a video whose meta has
`burst`, and the burst's cleanup skips any video `sesUsesVid(v)` says is still used. Sent shots get `shot.sent` and
saved ones `shot.keep`, which keep their video past the 14-day cleanup. Code: `snd*`, `sendShots`, `sendPieces`.

## Step 29. Shot bursts: keep each shot's own video

At a Shoot360 the machine feeds a ball every few seconds. You want each shot back on its own, with its numbers, to
look at later or send to a coach (step 28), without filling the phone with minutes of waiting and rebounding.

**Live form check › Keep video** (on by default, `S.settings.lfKeep`). Before anything counts, a *Place the phone*
card sits over the live picture: *Behind* (on the line to the rim, 10 to 15 ft back, waist height, at the back
of a Shoot360 lane, clear of the machine's passes and the net), *In front* (straight on, facing you, from under the
basket) or *Side*. It sets the same Camera switch as the Form tab. A small half court (the film study court) shows the phone's spot
for each choice, with you at the top of the key, a wedge on your circle pointing at the rim, and the phone's view
as a glowing cone (`placeSvg`). Side goes to your shooting-hand side. Under it, *Raised* or *On the floor* (`S.settings.lfLow`,
`burst.low`) switches a side-view strip (`heightSvg`): raised is about waist height and level, 10 to 15 ft away; on
the floor is tilted up and 15 to 20 ft away, so your hands at the release stay in the picture. The top-down diagram
moves the phone back to match. The card scrolls if it's taller than 72% of the camera view. *In front* uses the
behind checks (`S.settings.fcFront`, `burst.front`): they're measured from your own shoulders and the higher wrist,
so a straight-on front view reads the same, mirrored. An angled view foreshortens the arm, so the tips say straight on. *Ready* starts counting shots. The shot finder is unchanged (step 16).

**Only the shots reach storage.** Two `MediaRecorder`s share the camera stream with no sound, at 1 Mbps, started
5 s apart, and each starts over every 10 s. So any stretch of 5 s or less lies wholly inside one of their 10 s
pieces. A shot's window is 2 s before the wrist goes above the head to 0.6 s after the follow-through. When a piece
finishes, it is written to `hoopsLadder.videos` (tagged `burst`) only if a shot's window lies inside it. Otherwise it
is thrown away from memory. Several shots can share one piece, and each shot keeps its own `a`/`b` in it. A phone
that won't run two recorders keeps one with 20 s pieces, and a shot that falls across a seam keeps its numbers only.
A line on the camera shows `Video · 2.6 MB kept`. After 40 shots with video, or if storage fills, the rest keep their
numbers only. In headless Chromium with Ladi's clips as a fake camera, 9 of 9 shots kept their video, at about
0.35 MB a shot. *Cues* now cycles Voice, Buzz (one buzz for a clean shot, two for a fix, for a loud gym) and Off.

**A long clip from the gallery.** On the Form tab, a clip over 12 s goes to the burst reader instead of the one-shot
check. It reads up to 3 minutes at 10 frames a second with the pose model, finds every shot with the same rules as
the live check (`buFind`), and runs `compute()` on each. Then each shot is re-recorded on its own through a canvas at
normal speed (`buCut`), so only the shots are kept. 8 of Ladi's clips joined into one 36 s video gave 7 shots, about
0.2 MB each.

**The viewer.** Shot 1 to N as chips, coloured by each shot's worst check, ★ on starred ones. The shot loops at ½×
with its skeleton (the 10 fps pose frames saved at `blobs[shotId+":pf"]`) and its checks as pills. Dip, Set point and
Release jump to those frames. *Compare* puts a second shot beside it (your starred shot, else the next one you tap),
lined up at the release. Hold a chip to select several. *Send to coach…* (step 28) plugs into the bottom bar through
`BURST_ACTIONS`. Each burst also saves one form history entry: the median of each number, like the live check.

**Cleanup.** A shot's numbers live in `S.bursts` and stay. Its video is deleted 14 days after filming unless it has
★, *Keep*, or was sent or saved for a coach (`shot.sent`, `shot.keep`), and never while a coach session still uses it
(`sesUsesVid`). The Form tab's *Your sessions* fold shows how much the videos use and *Free up space* lists bursts by
size with *Delete videos* (numbers stay). Burst videos no shot points at, from the app closing mid-burst, go after an
hour.

**Back.** Android's back button (step 11's `hoopsBack`) asks `burstBack()` and `liveBack()` first. In the viewer it
leaves compare or a selection, then closes. While a clip is being read it cancels. On the live camera it does what
the × does: saves the session's form entry and opens the shots it kept. Code: `bu*`, `burstOpen`, `buSweep`, and `burstFind`, `burstShotUrl`, `burstShotFrames` on `window` for the page.

## Step 30. The shot library: pick what to keep

The first real test was a 165-shot session, and picking shots in the viewer's chip strip was slow. The strip also
jumped back to shot 1 on every tap. That's fixed (the strip keeps its scroll, and with shots selected, Star, Keep and
Delete act on all of them). The library is the bigger fix. A mockup went through the art panel first (art director,
motion, UI artist, UX, and a shooting coach), and their shared fixes are built in.

**Getting there.** The grid button on the viewer's top bar, or a session on the Form tab's *Your sessions* fold (called *Shot bursts* before). Tap a
tile to watch that shot. Back steps out in order: a confirm sheet, then Quick pick or the selection, then the library,
and back to the viewer shot you came from.

**The grid.** One tile per shot: a thumbnail cropped to the shooter at the release, with the skeleton baked in, the
shot number coloured by grade, and the focus cue's reading under it with its grade as a shape (Fix square, Watch
triangle, Good circle, so it doesn't rely on colour). ★ and a white bookmark (kept) sit top right. The *focus cue*
is the cue graded Fix most often, or the one picked, so every tile shows the same thing and shots compare. Sort by
shot order or by the focus cue, two ways: *Farthest from ideal* / *Closest to ideal* go by grade, then by how far the
value sits outside the cue's Good range (`BL_IDEAL`, the same thresholds the grading uses; inside the range, nearer
the middle counts as closer), and *Value high to low* / *low to high* go by the raw reading (for Elbow under the ball,
high is flared out, low is tucked in). Shots with no reading go last. A burst opens on *Closest to ideal*; the sort you pick sticks to the burst, like the focus.
Filter by Starred, Kept, Make, Miss, or the Fix/Watch/Good bar.

**Thumbnails.** Made once, one shot at a time with a hidden video, nearest the screen first, and saved as a small JPEG
at `blobs[shotId+":th"]`. They stay after the video is deleted, dimmed with "Video deleted".

**Select several.** *Select*, or hold a tile. *Keep N*, *Star*, *Coach · N* (the Send to coach sheet with all of them),
and Delete video. Deleting asks first with counts, skips kept shots, and has 6 seconds of Undo; the videos are only
removed when that note goes. *Free X MB now* in the storage note works the same way for every unkept shot.

**★ always keeps.** Starring a shot keeps it too, and unkeeping a starred shot unstars it. So there is one meaning of
"stays": ★ or the bookmark.

**Quick pick.** One shot at a time at ½× with its skeleton and all its cues, focus cue first. *Skip*, *★* or *Keep*,
or swipe the video right to keep and left to skip. A swipe that starts within 28 px of the screen edge is left to
Android's Back gesture. An optional *Make / Miss* tag per shot feeds the Make and Miss filters. Undo names what it
undoes ("Undo keep #34"). The order picker has the same five sorts as the grid. At the end it says how many are
kept and when the rest go. Code: `burstLib`, `bl*`, `qp*`, `thMake`.

**Coach pack (off by default).** A switch in the Form tab's *Your sessions* fold trades space for information. When
it's on, each burst keeps up to 5 shots past the 14-day cleanup, picked on the focus cue: the best, a typical one
and the worst, plus a typical early and a typical late one, so a matched set survives every session. Tiles show
*Pack* on them, and the library gets a *Coach pack* button. It shows the picks and a session summary (shots, camera,
Fix count early vs late, make % if tagged), asks what you want your coach to look at, then opens the Send to coach
sheet with those clips labelled by role ("Worst · Shot 36") and the question and summary in the note. The focus cue
you pick in the library is saved on the burst (`B.cue`), so the cleanup keeps the same shots you see. Code: `buPack`,
`buPackSummary`, `buPackSend`, `S.settings.coachPack`.

## Step 31. Get set: a setup check before recording

Before any recording you start yourself, a full-screen **Get set** check now tells you where to stand. It runs the
same pose model as the live form check on the camera picture, and it's used by the live form check (Place the phone
› *Check my spot*), Film this rep, the move clip recorder and training videos. A mockup round went through the art
panel (art director, motion, UI, UX, and a shooting coach) and their shared fixes are built in.

**Where to move.** A big banner, said out loud once a problem lasts a second: *Step into the picture*, *Farther from
the phone* (feet or head cut off, or no room above your hands for a jump shot's release, about half a body height),
*Closer to the phone* (you're under about a fifth of the picture's height), *Slide to the middle* (with an arrow),
and for the live form check's Side view, *Turn sideways*. The frame's edge and a wash over the picture are amber
while you fix it, a green bar fills while you hold a good spot, and after 0.8 s the edge flashes green, it chimes,
buzzes and says you're set. The edges loosen once you're set, so jitter at 20 ft doesn't flick it back, and it stays
green for 15 s if you walk up to the phone to tap Go.

**Starting.** Say "go" (voice on) or tap Go, then a countdown: 3, 5 or 10 s. With no pick saved it's 5 s with voice
(you're already on your spot) or 10 s after a tap, so you can walk back. The last three are said out loud and
"Recording" at zero. Say "stop" or tap Cancel during it. *Start anyway* skips the check, and a training video has
*Someone's filming me: record now*. The voice part uses the HoopsVoice plugin through `hooks.listen` and only acts on
whole phrases, never while the app itself is talking. Code: `setupCheck`, `scJudge`, `scTick`, `scCount`, `liveCheck`.

**Close quarters** (live cues only, Nov 2026). In a small room the front camera can't fit you head to feet. A *Close quarters* chip under
the picture (or saying "close quarters") is there from the start. After 25 s of *your feet are cut off*, the banner
also offers it with a *Use close quarters* button and says so once ("…say close quarters, or tap the button"); until
you take it, the check keeps waiting for head to feet, and full view still turns it green. Close quarters switches the
check to head down to the top of your thighs (a full view still counts): your head in, your hips in with
about a third of a torso of thigh below them, big enough and in the middle. It's remembered for next time
(`S.settings.scClose`), and the chip turns it off again. The bottom of you is what gets cut, never the head: the pose
model finds a person by the face, and on a move-check clip cropped at the knees it found nobody in any of 114 frames
(cropped at the waist, it found someone in some frames but put the ankles and wrists about 200 px off). Cropped
anywhere from mid-shin up to the top of the thighs, it found you in every frame with the wrists within 10 px of the
full picture. Code: `scJudge(…, close)`, `scClose4`.

## Step 32. Theme tokens, and how you get to your sessions

**The bug.** The Form tab's session rows used `var(--card,#fff)`. There is no `--card` token, so the fallback won: white
rows in both themes, while the text followed the theme and turned near-white in dark mode. Every colour now comes from a
theme token (`--surface-2`, `--line`, `--ink`, `--muted`, `--accent`, `--accent-ink`), and anything that sets a
background also sets its text colour from the same family.

**The check.** `node tools/check_tokens.mjs` fails when the page uses a `var(--name)` that nothing defines. It runs in
CI after the film check. The few tokens that are optional on purpose (film-diagram rim and backboard, the recap plate)
are listed at the top of the script, each with why. Try it: put `var(--card,#fff)` back and the build fails with the line.

**Light-mode accent text.** White on the light theme's orange (#E2601A) is 3.5:1, which is too low for button labels.
`--accent-ink` is now #1A0C03 in both themes (5.4:1 light, 6.9:1 dark).

**Getting to the library.**
- The Form tab fold is called *Your sessions*. The newest session is a card with *Review shots*; earlier ones are rows.
- Ending Live form check opens the viewer with "N shots saved. Pick the ones to keep." and *Review in shot library*.
- The viewer's *All shots* button opens the library on the shot you were on, ringed in orange.
- The library slides in from the right (260 ms) and back out (200 ms); with Android's *Remove animations* it fades.
- With music playing, the page keeps extra bottom padding (`body.mz-on main`) so *Free up space* can scroll clear of
  the mini-player.

## Step 33. The camera counts makes and misses

**What it does.** In the shot-by-shot logger, *Camera* opens the back camera. Put the phone on the ground a few steps
behind and to the side of the basket, standing up and tilted so the rim is near the top with open sky above it, and tap
the rim. From then on each shot is logged by itself through `sig("make")` or `sig("miss")`, the same path a tap, an
earbud click or "make" takes, so the score, beeps, spoken count and Undo all work as before.

**How it reads a shot** (`mmNew` / `mmStep` in section 4c of `native-web/native.js`):
1. Each frame is shrunk to 240 px on the short side and turned grey.
2. A slowly updated background picture is kept. Pixels much darker than a bright background are the ball against the sky.
3. Round, ball-sized blobs are kept (the size scales with the picture).
4. A shot arrives when the ball comes within 170 units of the rim after five sightings in the last second heading toward it.
5. In the 1.6 s after its closest approach, if the ball shows up in the sky again, either above where it touched or well
   to the side of the rim, it bounced out: **miss**. Otherwise it dropped through: **make**.
6. If most of the picture changes at once, the phone is moving (being set down). It starts over and waits until the
   phone is still.

Units: 1 unit is 1 px when the long side of the picture is 1280 px.

**Why this angle.** From the ground, the sky is a plain bright background, so a small dark ball is easy to find
without a trained model. It can't see arc, depth or left/right; those need a side view.

**How it was checked.** Three of Ladi's clips (Nov 11, phone on the ground, 3.6 to 5.7 minutes each) were run frame by
frame through the same two functions in Node, at the same 240 px size. Every call was compared by eye against frame
strips of the rim:
- 010748584: 25/25 right, plus one false shot.
- 010308494: 11/12 right, plus two false shots while a finger was over the lens.
- 005716109: about 33/35 right; one rebound counted as a second shot.

It ran at about 380 frames a second in Node, so it has room on a phone at 30. A Playwright run fed a minute of a
clip in as the camera: it logged 1 for 1, 2 for 2, 3 for 3, 3 for 4 and 3 for 5, which matches the clip.
The analysis scripts are in the project files under `hoops-app/ball-tracking/`.

## Step 34. Live cues while you dribble

**What it does.** A saved workout gets a switch, *Live cues from the camera* (Edit workout, under the drill list). It
is off unless you turn it on, and it only shows when the workout has a drill it covers:

| Drill | What it checks |
|---|---|
| Weight-Shift Pounds | eyes up, sitting low, base, height (knee to hip), the ball landing in one spot, feet set |
| Crossover → Jolt Cross | eyes up, sitting low, base, height, crosses outside your knees, feet set |
| Beginner Five | eyes up, sitting low, base, height, feet set |
| D2 Rep Count | all of the above, plus keeping up with the beat (not on Kobes or behind the back) |
| Two-Ball Pounds | eyes up, sitting low, base, both balls together and at one height (not on the moving part) |
| In The Lab Daily Warm-Up | the standing parts: eyes up, sitting low, base, height, crosses (not the walk or jump-stop parts; no feet check where you step or snatch back) |
| Crossover + Thigh Tap | eyes up, sitting low, base, height, crosses outside your knees, feet set |
| Bounce Over an Object | eyes up, sitting low, base, height, feet set |
| Two-Ball Fingertips and Drumroll, Two-Ball Shape Series | eyes up, sitting low, base, height (fingertip taps are too small to count as dribbles) |
| D2 Called Burnout | eyes up, sitting low, base, crosses, and keeping up with each call's own tempo (not Kobes or behind the back) |
| Called Crossovers | eyes up, sitting low, base, and the ball in the called hand within 1.6 s ("Quicker on the switch") |
| Random Combo Calls | eyes up, sitting low, base, height, crosses on Cross calls (no feet check on Retreat, Snatch back or Hesi) |
| Two-Ball V Dribbles, Stationary Exchange Ladder | eyes up, sitting low, base, both balls together and at one height |
| Pound and Around | eyes up, sitting low, base, and the pounding hand never stopping ("Keep the pound going") |
| One-Hand Cross Series | eyes up, sitting low, base, height, feet set (no "wider crosses": this drill keeps the ball inside your legs) |
| Between-the-Legs Pickups | eyes up, sitting low, base, height, feet set (no feet check on "Chops, feet moving") |
| Pound–Between–Behind | eyes up, sitting low, base, feet set (no height or "can't see the dribble": the ball goes behind you every rep) |
| Two-Ball Juggle | eyes up (not on the slow first part), sitting low, base, height, feet set |
| Behind-the-Back Catch | sitting low, base, feet set (it's one dribble and a catch, so no eyes, height or dribble checks) |
| Eyes-Up Signals | eyes up (on the phone, where the signals are), sitting low, base (no feet check), height, and the ball in the hand a ← or → signal names. Cues are shown, never spoken, since the drill is silent. Also a score per round and a round card: eyes up and glances down, plus the dribble cues (see below) |
| Tennis Ball Toss and Snatch, Tennis Ball Exchange, Toss Cross One Bounce (standing parts), Toss Move Catch, Drop Move Catch | sitting low, base, height, feet set, and "Keep the dribble alive". No eyes up: your eyes belong on the tennis ball |

When that workout is the one on Today and one of these drills starts, the player holds, the **front** camera opens
(prop the phone 6 to 10 ft in front of you, screen toward you), and the setup check from step 31 puts you in the
picture. Go starts the drill. A small *Live cues* chip sits at the top of the player with a thumbnail of the camera,
how many dribbles a minute it sees, and a green or amber edge. When something needs fixing it says one short cue
("Eyes up", "Sit lower. Bend your knees.", "Wider. Cross outside your knees.") and shows it in the tip line; after 12
clean seconds it says so. The × on the chip turns it off for that run. The rating screen adds a line per drill: how
many dribbles it saw, the share of time with eyes up, sitting low and feet wider than shoulders, and the cue it said
most. Frames are read in memory and thrown away; nothing is recorded.

**How it sees a dribble** (`lcFrame` / `lcStep` / `lcCheck`, section 10 of `native-web/native.js`). The pose model is
the live form check's (MediaPipe pose landmarker lite, VIDEO mode, CPU), run up to 20 times a second. Everything is
measured in torso lengths, shoulders to hips, which stays steady when you turn a little.
1. **Dribbles.** Each wrist's height against the hips goes through a small state machine: down by 0.13 torso, then
   back up by 0.13, is one push. Pushes that start above the shoulders or swing more than 1.4 torsos (a shot, a toss,
   a wave) don't count. The highest point of each push is how high the ball comes up.
2. **Eyes up.** The nose against the ears. The setup check learns where your head is when you look at the phone; more
   than 0.12 lower for most of 2 s is eyes down.
3. **Sitting low.** From the front a bent knee shortens the thigh, not the shin, so thigh over shin is about 1 standing
   and well under 1 in a stance. Over 0.9 for most of 3 s: sit lower.
4. **Base.** Ankles less than 0.72 torso apart (about shoulder width).
5. **Beat.** On D2 parts, fewer than 70% of the beat's reps in the last 4 to 6 s. On D2 Called Burnout the same against
   each call's tempo, counted from 1.5 s after the call.
6. **Crosses.** The hand's widest point in each push against its knee.
   **Called hand.** After a "Left" or "Right" call, the next 1.6 s of dribbles should include that hand.
   **Pound and Around.** The pounding hand going 1.3 s without a dribble.
   **Tennis ball drills.** A hand that comes up to chest height or higher (`LC.TOSS`) is tossing or catching. A push
   that started up there doesn't count, and a finished dribble waits 0.35 s (`LC.HOLD`) and is dropped if its hand
   goes up into a toss, so a wind-up isn't counted either. This works on the drills where the balls swap hands, since
   it looks at what each hand is doing rather than which hand was named. No counted dribble from either hand for
   1.6 s after that wait: "Keep the dribble alive".
7. A problem has to last a second before it's said. One cue at a time: not in a part's first 4 s or last 2 s (the player
   names parts then), never over other speech, at least 5 s apart, the same fix not again for 12 s.

**How it was checked.** There's no dribbling footage in the project yet, so the logic was checked two ways:
- A Node harness drove the same functions with synthetic poses at 15 and 20 frames a second: a clean pound, eyes down,
  standing tall, a narrow base, a high dribble, a wandering ball, moving feet, crossovers on and off the beat and inside
  the knees, two balls together, out of sync and uneven, and no ball. Each gave its own cue, the clean ones said "good",
  and the dribble counts matched (50 in 20 s at 2.5 a second).
- Two of the Nov 2024 front-view clips (standing, holding and shooting, not dribbling) were run through the real pose
  model to set the scale: standing thigh over shin is 1.0 to 1.15 and a shooting dip 0.7 to 0.85. A Playwright run fed
  one in as the camera through the whole flow: the switch in Edit workout, the setup check turning green, the drill
  starting on Go, cues spoken and shown ("Sit lower", "Feet stay put", which fit a person standing upright and walking),
  and the rating screen's summary.

**Not covered, on purpose.** Tennis Ball Wall Drills (you face a wall, so the phone can't sit in front of you),
Partner Tennis Ball Catch (your partner stands between you and the phone), Tennis Ball Combos on the Move and the
walking parts of Toss Cross One Bounce (you're moving the whole time). Three drill-specific cues wait for a real
dribbling clip to tune on, because the camera sees your wrist, not the ball: "by your big toe" on Pound–Between–Behind,
"center of your base" on Pickups and "hand by your leg" on Behind-the-Back Catch.

**The second batch was checked** the same way: 25 synthetic cases at 15 and 20 frames a second (a tossing hand not
counted while the dribbling hand is, including hands swapping every 2 s; the dribble dying; no eyes cue on tennis
drills, the catch or the slow juggle; no "wider crosses" on One-Hand Cross while Jolt Cross gives it for the same
motion; no height cue on Pound–Between–Behind; a missed ← signal), then the real-camera flow with a Nov 2024 clip on
Tennis Ball Toss and Snatch ("Sit lower" and "Keep the dribble alive" for a person who isn't dribbling, no "Eyes up")
and Eyes-Up Signals (cues on the chip, nothing spoken, the signal card not covered).

The thresholds are first guesses from that and need a real session to tune; they sit together in `LC` at the top of the
section.

**Round scores on called-hand drills** (`lcWant` / `lcHandIn` / `lcScore`). Eyes-Up Signals and Called Crossovers
also count, per round, how many calls ended with the ball in the hand the call wants: Left and Right name it; Between,
Behind and Cross switch hands; Retreat and Pound keep it. The hand dribbling is the wrist whose height bobs the most
(spread over 1 s) when it clearly bobs more than the other. It's read in the second before the call (the starting hand)
and in the last second before the next call, at most 3.5 s after it. A call isn't counted when the next one came within
2.2 s (too soon for most moves to finish) or when neither hand clearly dribbles, so the score reads "9 of 11", not "9 of
15". The rating screen adds "Ball in the called hand: Round 1 9 of 11, …", and with Signals in shapes, colors or words
the next round's key screen shows the last round's score.

What it doesn't check: which move you made. On the Nov 14 2026 move-check clips (see `site/move-check.html`) the pose
alone told cross, between and behind apart only about half the time in the drills, so moves wait for ball tracking.
On those clips, through the same functions as the app: clean crossovers, behind-the-backs, standing-tall behinds and the
turned-45° block scored every counted call right (15/15, 15/15, 8/8, 16/16); betweens 25/26; the mixed bag 15/18; the
two Signals rounds 26/29, where the misses were retreats done with a crossover.

**Close quarters** (head to thighs, step 31). Nothing in the checks switches modes: each frame uses what's in the
picture. `lcFrame` now only trusts a joint that is inside the picture, since the model guesses joints below the bottom
edge and can still call them visible, which would have fed made-up ankles into the stance and feet checks. With the
legs out, sitting low, base and feet staying put go quiet; with the knees in, crosses outside your knees still work.
Eyes up, dribble height, the beat, the called hand and round scores only need your head, shoulders, hips and wrists,
so they carry on. The rating screen says "Legs not in the picture (close quarters), so no stance checks" instead of
showing dashes. On the Nov 14 block 12 clip (7.6 s) run through the real pose model and the same functions, cropped at
mid-shin, the knees and mid-thigh: the same dribbles (14 to 16 against 15) and the same hand every half second as
the full picture. Cropped right at the hips, the hand read dropped to "can't tell" in 4 of 14 half seconds, which is
why the setup check wants some thigh in.

The labeled Nov 15 clips (01 crossover, 02b square-stance between, 03 behind-the-back), cropped the same way and
scored with `lcScore` against their call labels:

| Clip | Full picture | Cut at hips + 0.5 torso | Hips + 0.3 torso | At the hips |
|---|---|---|---|---|
| 01 Crossover | 12/12, 123 dribbles | 12/12, 122 | 12/12, 115 | 0/0 (body found in 4% of frames) |
| 02b Between | 12/12, 115 | 12/12, 120 | 11/12, 117 | 4/4 (31%) |
| 03 Behind | 11/12, 127 | 11/12, 129 | 11/12, 122 | 2/3 (20%) |

Down to a third of a torso below the hips, close quarters scores like the full picture (at most one call fewer).
Cut at the hips, the hips themselves drop out and `lcFrame` has nothing to measure from.

**Eyes-Up Signals round card** (Nov 2026). Eyes-Up Signals is for practicing two things at once: reading the phone
while the dribble runs on its own. So each round now gets a card on the rating screen, one column per round, and the
next round's key screen leads with the last round's eyes up ("Last round: eyes up 96%, 1 glance down · 7 of 9 cues on
target · ball in the called hand 9 of 11"). Every cue is graded against the standard case, low, quick and wide (green
on target, amber not), and the round's score is how many of the cues the camera could judge were on target:

| Cue | How it's measured (`lcRound` totals, `LC_CARD`) | Target |
|---|---|---|
| Eyes up | share of frames with the head up (`lcEyes`), plus glances down: the nose dropping more than `LC.DOWN` (0.12) against the ears for at least `LC.GLANCE` (0.15 s); looks down less than `LC.GAP` (0.3 s) apart, or across side-on or no-face frames, are one glance | 90% |
| Sitting low | hips above the ankles in shoulder widths (`f.lg`), at most `LC.LOWR` (0.9) of standing: the setup check's value or `LC.STAND` (2.1), whichever is taller. Skipped when turned (shoulders under 0.7 torso) | 70% |
| Feet wider than shoulders | ankles at least 0.72 torso apart. Moving feet isn't marked down: it's part of the game, so Signals has no "Feet stay put" cue either | 70% |
| Off arm up | while one hand alone has dribbled in the last second, the free wrist at least 0.15 torso above the hips | 50% |
| Dribbles below the waist | the top of each push below `LC.HIGH` | 80% |
| Bounces close to your body | side to side only: no more than a ball's width (`LC.OUT`) outside your feet. From the ball detector's low finds when it has 10, else from the hand at the bottom of each push | 80% |
| Crosses outside your knees | the first dribble in the new hand after a switch (not on between or behind calls): the hand's widest point against its knee | 70% |
| Lost balls | ball detector: no dribble for `LC.LOST` (1.5 s) while it sees the ball away from you or loose on the floor at least twice | 0 |
| Dribbles a minute | a round average, so breaking rhythm on purpose isn't marked down | 120 |

The frames on the key screen between rounds don't count (you're reading the new key). Pushes whose way down or back up
takes more than `LC.SLOW` (0.8 s) are an arm drifting, not a dribble. The eyes-up baseline starts from the setup check
and can rise by `LC.RISE` (0.02) toward where your head sits during the drill.

**Ball detector in the app.** `native-web/ball_worker.mjs` runs `ball3f_v2.onnx` (the 474 KB model from
`tools/ball_detector`, trained only on Ladi's clips) with ONNX Runtime Web (MIT, the single-threaded WebAssembly build,
about 11 MB in `www/ort/`) in a module worker, so it gets its own core next to the pose model. The page grabs 3 frames
in a row at 480x270 (the training size, 33 ms apart), sends them, and grabs the next 3 only once the answer is back.
`lcBall` keeps a find only below the shoulders and near a hand or around the feet, as `filt.py` does. Its output
matches the Python model exactly on the same frames. Speed: 57 ms a frame on one desktop core in Chromium (38 ms on 2
threads, 34 on 4, but threads need cross-origin isolation, which would block the YouTube demo player); on a phone
expect a few results a second, which is enough for lost balls and the bounce spot. If the worker or model can't load,
lost balls don't show and the bounce spot falls back to the hand.

**How it was checked.** `tools/live_cues_eval/` feeds recorded clips through the same `lccore` functions (pose at the
app's rate, the ball detector every 0.15 s, the first 2 s standing in for the setup check). All 30 Move Check Recorder
clips from Nov 14-15 (3 sessions) went through five passes, with frames checked by eye:
- **Glances**, on 6 clips with 23 real looks down labeled by eye: 18 caught, 3 counted falsely (face toward the camera
  in a deep stance), 5 missed (small or very short dips). The thresholds were picked from a grid of 18 settings; looser
  ones caught more but counted up to 13 false. Calibrating standing tall and then dribbling low had made a deep stance
  read as looking down (14 glances on one clip, 4 of them real); turned side-on on a retreat had nearly counted one.
  Eyes-only glances (head still) can't be seen: the face is about 40 px tall in a 720p frame.
- **Lost balls**: 3 of the 4 counted are real (two "lose it on purpose" calls and a pickup); one is a ball held at the
  hip on a fake retreat. Missed: a ball that got away in a Signals round, because reaching for it looked like dribbles.
  An earlier version counted a ball held in the hands as lost (the detector is weak on a held ball), which is why it
  now needs the ball seen away or loose.
- **Sitting low**: thigh over shin (the live "Sit lower" cue) read about 0.3 apart between sessions for the same stance,
  and hips over torso length went the wrong way (a forward lean shortens the torso from the front). Hips over shoulder
  width held across all three sessions: about 2.1 standing tall, 1.8-1.9 in an athletic stance. Standing-tall clips
  score 0-3%, athletic ones 61-97%. The margin is small (about 12%), and no clip opens with Ladi standing, so the
  setup check's standing value is still untested.
- **Off arm up** matched the frames (21% and 41% on two Signals rounds: the free arm mostly hangs).
- **Dribble count**: 10 of 10 bounces on a counted 5 s stretch.

The Move Check Recorder (`site/move-check.html`) has the same fallback: a *Close quarters* box on the start screen, and
a *Close quarters* button plus a spoken offer during the voice line-up after 25 s of feet cut off. `frameAdvice(lm,
close)` then wants your head in and the top of your thighs, and each clip's labels say `framing: "close"` or `"full"`.

## Step 35. Shoot360 sessions with a mood check-in

A shooting-machine membership gives you a lot of shots, but make % swings with sleep, stress and mood. One bad week
can feel like the shot is gone. The Shoot360 log puts the mood next to the numbers so you can see the difference.

**Logging** (*Today › At Shoot360? › Log a session*, or *Progress › Shoot360*). One full-screen page with big targets:

- **Mood 1 to 5**: how you felt coming in. Picking 1 or 2 offers **off-day mode**.
- **Off day**: close form shots, no targets. It counts as a session (and a day on the session calendar), but it stays
  out of the make % trend, so a light day never drags the line down.
- **Makes / shots** per distance, typed off the machine's screen. All distances sit on one line through the top of the
  key (Close, Free throw line, 1 step back, 2 steps back, 3-point line), because a small shared gym has no room for
  wing-to-wing presets. The core and stretch rows are filled in; add or remove others.
- **Machine preset** (optional, remembered) and **Today / Yesterday**.

**The plan.** Every session has a fixed core block (50 shots at your core distance, the free throw line to start) and
a stretch block (20 shots one step back). The same core block each time makes the % comparable. When 2 regular
sessions in a row hit 55%+ at the core distance (20+ shots each), Progress says you're ready to step back. It never
moves you on its own, and never moves you forward.

**Progress › Shoot360** shows make % by week for the last 8 weeks at one distance (bars), with the week's average
mood under each bar on its own row (one axis for %, mood is a separate row, never a second y-scale). Under the chart:
the last 3 weeks against the 3 before, and make % on low-mood days (1-2) against good days (4-5) once there are 2 of
each. Data lives in `S.s360` (`{id, d, t, mood, off, preset, rows:[{k, m, a}]}`), synced with the rest of your progress.

## Step 36. Knee care: a warm-up and a sore-knee routine

Two timed routines in *Drills › Conditioning › Knee care*, built like the other warm-ups: a `phases` list for the timer
and an `mv` list that picks one animation per phase from the shared move table `M` (`null` for a rest).

- **Knee Care Warm-Up** (`b_knee`, 8 min, `rt:"warm"`, so you can make it your everyday warm-up): jog, leg swings,
  glute bridges, side steps in a shallow squat, a wall sit, squats, step-downs, lunges, balance, soft landings and
  build-up runs. It follows injury-prevention warm-ups such as FIFA 11+ (fewer injuries in a basketball trial) and the
  patellofemoral pain guideline's advice to combine hip and knee strength.
- **Sore Knee Routine** (`b_kneerehab`, 11 min, no `rt`): walk, quad sets, straight leg raises, bridges, side steps,
  three wall-sit holds, calf raises, step-downs and three stretches. No running or jumping. Its tips carry a pain rule
  (up to 3/10 is fine if it settles by the next morning) and when to see a professional instead.

**Sore knees on Today.** *How's the body today?* now has four chips in a 2 × 2 grid. *Sore knees* (`body:"knees"`)
works like *Legs heavy* (no Tired 3s, jump or contact drills, no hard conditioning), and also swaps the warm-up for the
Knee Care Warm-Up and the cool-down for the Sore Knee Routine.

**New moves** in `M`: `quadset` (with a towel drawn under the knee), `slr`, `latwalk` (a band drawn between the knees)
and `stepdown` (a step drawn under the standing foot). `anim()` gained an `o.pre(t, q)` hook to draw props under the
figure, and `o.arrow` now also gets the solved pose `q`.
