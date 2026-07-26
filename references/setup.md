# Adding Capacitor to an existing React project

This step is mechanical. It installs the packages, creates one config file, and generates the
native Android project. It does not touch your React code, and it does not change how the
website builds.

The commands and code in this file worked with Capacitor's version 8 line. Capacitor moves, so
confirm the current shape against the official docs if the installed major version is different.
See [research-and-getting-unstuck.md](research-and-getting-unstuck.md) for how to verify.

## Install the packages

You need the core, the CLI, and the Android platform. Most projects also want a few plugins
early, because you will reach for them soon: the App plugin for deep links, the Browser plugin
for opening the system browser, and the Preferences plugin for native storage. If the app has
login, you will need those for the auth step, so installing them now saves a round trip.

```bash
npm install @capacitor/core @capacitor/cli @capacitor/android
npm install @capacitor/app @capacitor/browser @capacitor/preferences
```

Check the versions that landed. It is common to get a newer major version than any tutorial
assumes, and the major version drives the toolchain requirements. If the installed version is
newer than what you remember, do not assume old instructions apply. A quick check of that
version's changelog for config format and requirements is worth the minute.

## Create the config

Capacitor reads a config file at the project root. For a plain JavaScript project, and
especially one using ES modules, a JSON config is the least fiddly choice because it avoids
module-format problems that the TypeScript or JS config variants can hit.

The config needs three things: an app id in reverse-domain form, a display name, and the folder
your web build outputs to. For a Vite React app that folder is usually `dist`.

The app id is important and worth getting right the first time. It is the app's permanent
unique identifier once it reaches a store. Use reverse-domain form. If the person owns a
domain, the reverse of it is a clean choice. If not, a personal namespace works. Avoid baking a
transient detail into the id, and avoid anything that will read wrong later, because you cannot
change it after publishing.

Initialize the config with the CLI, then confirm the file. A JSON config looks like this:

```bash
npx cap init "Your App Name" com.example.yourapp --web-dir dist
```

```json
{
  "appId": "com.example.yourapp",
  "appName": "Your App Name",
  "webDir": "dist"
}
```

## Add the Android platform

```bash
npm run build
npx cap add android
```

Build the web app first, because `cap add` copies the current build into the native project. If
`dist` is empty or stale, you start with a broken app.

This creates an `android` folder, which is a full Gradle project. Open it in Android Studio
when you want to build with the IDE. You will hand-edit a few files in it later (the manifest,
for permissions and deep links), so treat this folder as source you own, not as throwaway
generated output.

## The everyday build loop

After any web change you want reflected in the app:

```bash
npm run build          # produce the web build
npx cap sync android   # copy the build into the native project and update plugins
```

`sync` does two things: it copies your fresh web build into the native project, and it wires up
any native plugins you added. Run it after every web change and after adding any plugin. If you
forget it, the app runs stale code.

## What to commit and what to ignore

Commit the `android` folder as source. It carries the config, and soon it will carry your
hand-edited manifest and generated icons, all of which you do not want to lose or have to
regenerate.

Ignore the build output inside it: the Gradle build folders, the local machine properties file,
and the copied web assets that `sync` regenerates. Capacitor drops its own ignore file inside
the android project that handles most of this. Add ignores for anything sensitive you create
later, especially signing keys and their credential files.

A starting set of ignore entries for the project root, adjusting the paths to where the android
folder sits:

```
# Capacitor / Android build output and machine-local files
**/android/.gradle/
**/android/build/
**/android/app/build/
**/android/local.properties
**/android/app/src/main/assets/public/
# Signing secrets (added later) — never commit these
*.jks
*.keystore
**/keystore.properties
```

## Confirm the website is untouched

Nothing here changes the web build path. The website still builds with the same command and
deploys the same way. The only new cost to the web bundle is the Capacitor core, which is tiny,
and which reports "not a native platform" in a real browser, so every native code path stays
inactive on the web. If you want proof, build the web app and confirm it still runs normally in
a browser.
