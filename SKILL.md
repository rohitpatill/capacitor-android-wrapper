---
name: capacitor-android-wrapper
description: >-
  Turn an existing React web app into a native Android app using Capacitor, without
  rewriting the UI and without disturbing the website. Use this when someone has a working
  React app (usually Vite, often with a separately deployed backend) and wants to ship it on
  the Google Play Store, build a shareable APK, test it on a real phone, or cut a new release
  bundle. Covers the whole path: machine setup, adding Capacitor, running on a device,
  fixing the auth and networking problems that a WebView creates, app icons and splash
  screens, and signing plus uploading a release to Play. Triggers include "put my React app
  on the Play Store", "make an Android app from my website", "wrap my React app with
  Capacitor", "build an APK", "why does login fail inside my app", or "build a new Android
  release".
---

# Wrapping a React web app as an Android app with Capacitor

## What this actually is

Capacitor puts your existing web build inside a native app shell. The shell is basically a
full-screen browser (a WebView) with no address bar, and it loads your `dist/` folder from
inside the app. To the user it is a normal app. To you it is the same React code you already
have, running in a slightly stricter browser.

The single most important idea: there is no second app. One codebase builds the website and
the Android app. You write the UI once. The website keeps deploying exactly as before, and
Capacitor packages the same build into an APK or AAB. Nothing about this changes the web
version.

Because it is a WebView and not a real browser tab, a few things behave differently. Those
differences are the real work in this skill. Everything else is mechanical.

## When NOT to reach for this

If the person wants a genuinely native-feeling app with heavy native UI, or they are starting
from scratch with no web app, Capacitor is the wrong tool and React Native or native code
fits better. This skill is for taking a web app that already works and shipping it as an app
with minimal change.

## The path, start to finish

Work through these in order. Each step links to a reference file with the detail. Read the
reference for a step when you reach that step, not all upfront.

1. **Check the machine is ready.** This is a gate. Do not start until the tools are installed,
   or the person will hit a wall halfway through a build. See
   [references/prerequisites.md](references/prerequisites.md). If anything is missing, stop and
   have them install it first.

2. **Add Capacitor to the existing project.** Install the packages, create the config, add the
   Android platform. See [references/setup.md](references/setup.md).

3. **Get it running on a real phone.** Build, install, launch, and open the WebView in Chrome
   DevTools so you can see errors. A real device matters, especially for anything using the
   microphone or camera. See [references/local-testing.md](references/local-testing.md).

4. **Point the app at the right backend.** The app cannot use `localhost` to mean your dev
   machine, and this trips up almost everyone. See
   [references/backend-and-cors.md](references/backend-and-cors.md).

5. **Fix auth if the app has login.** If the app uses cookie sessions or OAuth, it will break
   inside the WebView, and the fix is real work on both frontend and backend. This is the
   hardest part of the whole job. See
   [references/auth-cookie-to-native.md](references/auth-cookie-to-native.md).

6. **Add the app icon and splash screen.** There is a specific trap here that makes the icon
   come out tiny. See [references/icons-and-splash.md](references/icons-and-splash.md).

7. **Sign and ship a release.** Create a keystore, wire up signing, build the AAB, and upload
   to Play. The keystore is permanent and irreplaceable, so handle it carefully. See
   [references/release-and-play-store.md](references/release-and-play-store.md).

When something breaks along the way, check
[references/troubleshooting.md](references/troubleshooting.md) first. It lists the failures
that actually happen and what causes each one, so you can skip the guessing.

## How to work through this with someone

Do not dump all the steps at once. This is a sequence with real decision points, and each step
depends on the previous one working. A good rhythm:

- Confirm the machine is set up before touching any code.
- Do the mechanical setup, then get a blank-but-working app on the phone before adding
  complexity. Seeing the app render on a real device early catches a whole class of problems.
- Treat auth as its own project. Do not fold it into the initial setup. Get everything else
  working first, confirm it on the device, then tackle login. That way, when login misbehaves,
  you already know the rest is fine.
- Verify each risky thing on the actual phone, not just in an emulator. Emulators lie about
  microphone access and network behavior.

## Research when the ground shifts

Capacitor, the Android toolchain, and Play Console policies all move. Version numbers,
required SDK levels, and store requirements go stale. When a version or a policy matters to
the task, do not trust memory. Check the current Capacitor docs, the tool's changelog, or the
Play Console screen in front of the person. It is cheaper to verify than to build against a
number that changed.

## The mental model to keep

- The website is never at risk. Every native-only behavior should be a no-op on the web.
- The app is a WebView, so it is stricter than a browser tab about cookies, cleartext HTTP,
  and OAuth. Most of the work is smoothing over those three.
- The web build is baked into the app at build time. If you change which backend it talks to,
  you have to rebuild the app, not just redeploy the website.
- Anything that changes the native shell (a plugin, a permission, the icon, an SDK bump) needs
  a fresh bundle uploaded to the store. Pure web changes do not, if you use live updates, but
  live updates are a separate paid choice and most projects skip them.
