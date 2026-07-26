# App icon and splash screen

The freshly wrapped app ships with a default placeholder icon. Replacing it is simple, but
there is one trap that makes the icon come out tiny, and it is worth knowing before you start.

## What you need

A single source image of the logo, square, at a good resolution. A common tool generates every
size the Android project needs from that one source: all the launcher icon densities, the round
variant, the adaptive-icon layers, and the splash screens in light and dark. You do not make
each size by hand.

The official tool is Capacitor's assets generator. It reads a source image and writes all the
sizes into the native project:

```bash
npm install --save-dev @capacitor/assets
# place the source image where the tool expects it (an assets folder at the project root),
# then generate:
npx capacitor-assets generate --android
npm uninstall @capacitor/assets
```

That generator tends to pull in an image library with a long list of known vulnerabilities. It
is a development-time tool that never ships in the app, so the pragmatic approach is to install
it, generate the images, then uninstall it, leaving only the generated image files behind. That
keeps the vulnerable dependency out of the project. Confirm the vulnerability count drops back to
its baseline after uninstalling.

## The trap: padding gets applied twice

Modern Android uses adaptive icons, where the launcher can crop your icon into a circle, a
squircle, or whatever shape the device uses. To keep the logo safe from that crop, the adaptive
icon config already insets both layers by a fixed amount. That inset is padding.

If your source logo also has its own built-in padding, and you then scale it down again when
generating, you get padding on padding on padding. The result is a tiny logo floating in a large
empty box. This is a real mistake that is easy to make and looks obviously wrong once you see
it on the phone.

The fix is to not add your own padding on top of the platform's. Let the adaptive icon's built-in
inset be the padding. Make the foreground layer large, filling most of its canvas, and trust the
inset to pull it in to the safe zone. For the plain square icon variant, if the logo already
carries its own background, use it close to full-bleed.

## Verify the generated result, not the source

The important check is the actual generated launcher icon on the device, not the source image
you fed in. Open one of the generated icon files at a high density and look at it, or install
and look at the phone's home screen. Judging only by the source is how the double-padding slips
through.

## After generating, re-check the manifest

The generator often reformats the Android manifest as a side effect. If you have hand-edited the
manifest for permissions or a deep-link scheme, confirm those edits survived the regeneration.
It is easy to lose a microphone permission or a custom URL scheme this way and not notice until
something breaks later.

For reference, permissions the app needs go in the manifest as siblings of the application block.
A microphone feature, for instance, needs these, and without them microphone capture in the
WebView silently fails:

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
```

After a build, confirm a permission is actually present and granted on the device:

```bash
adb shell dumpsys package com.example.yourapp | grep RECORD_AUDIO
```

## Launcher icon caching

Android caches launcher icons aggressively. After changing the icon, the phone may keep showing
the old one. Clearing the launcher's cache or rebooting refreshes it. A full uninstall and
reinstall also works, but that wipes the app's stored data, including any saved login, so prefer
clearing the launcher cache if you want to keep the session.

## Splash screen

The same generator produces splash screens. A logo centered on a plain background reads well.
Provide a dark variant so the splash matches the device theme. Unlike the icon, the splash is a
full screen, so the logo should be comfortably sized in the middle, not full-bleed.
