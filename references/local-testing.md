# Running and testing on a real phone

Get a working app onto a real device early, before adding auth or other complexity. Seeing it
render on a phone catches a whole class of problems (blank screens, layout, network) while the
project is still simple enough to reason about.

## Prepare the phone

Android hides developer features by default. Turn them on:

1. Open the phone's Settings, find the About phone section, and tap the build number seven
   times. This unlocks Developer options.
2. In Developer options, turn on USB debugging.
3. Connect the phone to the computer with a USB cable.
4. A prompt appears on the phone asking to allow USB debugging from this computer. Accept it,
   and tick the option to always allow, so it does not ask every time.

## Confirm the computer sees the phone

```bash
adb devices
```

You want the phone listed as `device`. Two common wrong states:

- The list is empty. The USB connection is set to charging only. On the phone, change the USB
  mode to file transfer, and the device should appear.
- The phone shows as `unauthorized`. The allow-debugging prompt was not accepted. Look at the
  phone, accept it, and replug the cable if the prompt does not reappear.

## Build and install

Two ways. The IDE route is simplest at first:

```bash
npx cap open android
```

This opens the project in Android Studio. Pick the connected phone in the device dropdown and
press Run. The first build downloads a large pile of Gradle dependencies and takes several
minutes. Later builds are fast. This is normal, not a hang.

The terminal route is handy once you are comfortable. Gradle needs a Java runtime, so point
`JAVA_HOME` at the JDK bundled with Android Studio, then run the Gradle wrapper from inside the
android folder to assemble a debug build. That produces a debug APK under the android project's
build output. You can install it with `adb install`.

## See what the app is actually doing

The app is a WebView, so you get full Chrome DevTools against it. With the app running on the
connected phone, open Chrome on the computer and go to `chrome://inspect`. The app's WebView
shows up under remote targets. Click inspect, and you have the console, network tab, and element
inspector, exactly like debugging the website. This is the single most useful debugging tool
here. When the app misbehaves, this tells you why, instead of guessing from Android logs.

## What to check on the device

- The app launches with no blank white screen. A white screen usually means the web build was
  not synced, or the config points at the wrong output folder.
- The UI renders correctly: fonts, colors, layout, and nothing hidden behind the status bar or
  a notch. Modern Capacitor draws edge to edge, so if content sits under the system bars, you
  need safe-area handling, which is a small CSS addition scoped to the native app only.
- The console in `chrome://inspect` shows no fatal errors.
- A simple backend call works, if the app has one. This depends on getting the backend URL and
  CORS right, which is its own step.
- Scrolling, navigation, and the on-screen keyboard behave.

## Live reload during development

Rebuilding for every small change is slow. You can point the app at your running dev server
instead, so edits reload on the phone. Start the dev server bound to the network so the phone
can reach it, then add a server block to the Capacitor config pointing at the dev server's
address, and sync. The app now loads live.

One firm rule: remove that server block before building anything you intend to ship. A release
must load its own bundled files, not a dev server. Leaving that block in is a classic way to
ship a broken app that only worked on your desk.

## Keeping the screen awake

While testing over USB, the phone may keep locking, which interrupts things. There is a
developer setting to keep the screen on while charging over USB. Turning it on saves a lot of
small frustration during a testing session.
