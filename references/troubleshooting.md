# Troubleshooting

These are the failures that actually happen when wrapping a React app with Capacitor, and what
causes each. Check here before guessing, because most of these look like something other than
their real cause.

## Build and tooling

**Gradle fails saying Java is not found.** You are building from a terminal, and it cannot see a
Java runtime. Point the environment's Java home at the JDK bundled inside the Android Studio
install, then build again.

**The build fails on a missing SDK.** The specific Android platform your Capacitor version
compiles against is not installed. Open the SDK Manager in Android Studio and add that platform
level, which is often not the default one installed on first run.

**Confusing Gradle or plugin errors on a release build.** The Android Studio version may be
older than your Capacitor version expects, which pairs it with an incompatible Gradle. Check the
version Capacitor wants and update Android Studio if it is behind.

## Device connection

**The device list is empty.** The USB connection is in charging-only mode. Change the phone's
USB mode to file transfer.

**The device shows as unauthorized.** The allow-debugging prompt on the phone was not accepted.
Accept it, ticking always-allow, and replug the cable if it does not reappear.

**The device drops to unauthorized later.** Debugging authorization was revoked or the key
changed. Re-accept the prompt on the phone.

## The app runs but cannot load data

**A generic cannot-reach-server error, even though the backend is healthy.** This is almost
always CORS. The backend does not list the app's WebView origin among its allowed origins, so
the browser blocks every call. Diagnose by requesting the backend's health endpoint with the
app's origin in the Origin header and checking whether the response echoes that origin back. If
it does not, add the app's origin to the backend's allowed origins.

**A misleading error message naming the wrong address.** Watch for hardcoded strings in error
screens that name a specific backend address. They can point you at the wrong problem. Trust the
actual network request in the WebView inspector over any message the app prints.

**Calls to a local backend fail on the phone.** The build points at localhost, which on the
phone means the phone, not your computer. Either point at the deployed backend, or bridge the
phone's localhost to your machine over the USB cable with adb's reverse feature. If the local
backend is plain HTTP, you also need the debug-only cleartext allowance for loopback.

## Login

**Login opens the browser, succeeds there, but never returns to the app.** The return path is
not wired up. Either the backend is not redirecting to the app's custom scheme, or the scheme is
not registered so the OS does not route it back. Confirm the backend actually redirects to the
custom scheme for an app login, and confirm the scheme is registered in the app.

**The provider refuses to show its login screen inside the app.** OAuth providers block embedded
WebViews. Login must open in the real system browser, not the app's own WebView.

**Logged in, but the screen still shows the login page.** The app's data layer cached the earlier
not-logged-in result and did not refetch after the token arrived. Force a fresh fetch of the auth
state once the token is stored, rather than only marking it stale.

**Login worked yesterday, fails today after switching backends.** The stored session token was
issued by a different backend and does not validate against the current one. Clear the app's
stored token or log in again.

## Voice, microphone, and sockets

**Real-time or socket features say not authenticated while normal requests work.** A WebSocket
cannot send a normal Authorization header, so the token that works for regular requests is not
reaching the socket. Pass the token on the socket URL as a parameter and have the backend accept
it from there.

**The microphone silently does nothing.** The record-audio permission is missing from the
manifest, or the runtime permission was denied. Confirm the permission is declared and granted.

**Audio behaves in an emulator differently than on a phone.** Emulators are unreliable for
microphone and audio. Test these on a real device.

## Icon and display

**The new icon shows up tiny in a large empty box.** Padding was applied twice: your source
image's own padding plus the adaptive icon's built-in inset. Do not add padding on top of the
platform's inset. Fill the foreground layer and let the inset provide the safe margin.

**The old icon keeps showing after you changed it.** The launcher caches icons. Clear the
launcher's cache or reboot the phone. A reinstall also refreshes it but wipes stored data.

**Content sits under the status bar or notch.** Modern Capacitor draws edge to edge. Add
safe-area handling, scoped so it only applies inside the native app and never changes the
website's layout.

## Release

**A blank white screen in a build that worked in development.** The web build was not synced
before packaging, or a development-only dev-server setting was left in the config so the release
tries to load a server that is not there. Build and sync before packaging, and strip any
dev-server block from the config for release.

**The store rejects the bundle.** Common causes are signing with the debug key instead of your
own, uploading the wrong format, or a version code that does not strictly increase from the last
upload. Sign with your release key, upload the bundle format, and bump the version code.
