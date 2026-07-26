# Prerequisites: get the machine ready first

This is a gate. If these are not in place, a build will fail partway through and waste time.
Confirm each one before writing any code. If something is missing, stop and have the person
install it, then come back.

## What must be installed

**Node.js.** Capacitor's current major version needs a recent Node. Check the Capacitor docs
for the exact floor, but a current LTS is safe. Verify with `node --version`.

**Android Studio.** This is the big one. It bundles almost everything else you need: the
Android SDK, the emulator, `adb`, and a Java runtime. Install it from the official site. The
version matters, because a Capacitor major version expects an Android Studio recent enough to
carry a matching Gradle and Android Gradle Plugin. If the person has an old Android Studio, a
release build can fail with confusing Gradle errors. Check the Capacitor docs for the version
it expects and compare.

**The right Android SDK Platform.** This is the step people miss. Android Studio installs a
default SDK on first launch, but the specific API level your Capacitor version compiles against
is often not the default, and you have to add it by hand. Open Android Studio, go to the SDK
Manager, and in the SDK Platforms tab tick the API level Capacitor targets. In the SDK Tools
tab, make sure the build tools and the platform tools are installed. The platform tools give
you `adb`, which you need for everything device-related. Without the right platform, the build
fails with a message about a missing SDK.

**A Java JDK.** You do not need to install this separately. Android Studio ships its own JDK
(often called the JBR, the JetBrains Runtime). Building inside Android Studio uses it
automatically. If you build from a terminal instead, you point `JAVA_HOME` at that bundled JDK
rather than installing Java yourself. Find its path inside the Android Studio install folder.

**A physical Android phone, ideally.** An emulator is fine for a first look, but a real device
is the only honest test for anything using the microphone, camera, or real network behavior.
Emulators are unreliable for permissions and audio.

## How to verify quickly

Run these and check for sane output:

```bash
node --version
adb --version
```

`adb` only works once Android Studio's platform tools are installed and on the path (or you
call it by its full path inside the SDK folder). If `adb` is not found, the SDK platform tools
are missing or not on the path.

## Finding the important paths on the machine

You will need these later, so locate them now. The exact locations vary by OS and install
choices, but the shapes are:

- The Android SDK folder. On Windows this is usually under the user's local app data, in an
  `Android/Sdk` folder. `adb` lives in its `platform-tools` subfolder.
- The JDK bundled with Android Studio, inside the Android Studio install folder. You point
  `JAVA_HOME` here for terminal builds.

Confirm these exist before moving on. If you cannot find the SDK, Android Studio has not
finished its first-run setup, or the platform was never installed.

## Do not skip the gate

The most common way this whole process goes wrong is starting the code work before the machine
is ready, hitting a Gradle or SDK error deep into a build, and not knowing whether the error is
the setup or the code. Confirming the tools upfront removes that ambiguity. If the person has
not installed Android Studio yet, that is the first thing to do, and it is a large download, so
they can start it while you plan the rest.
