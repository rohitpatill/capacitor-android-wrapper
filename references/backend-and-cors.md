# Pointing the app at a backend, and the CORS it needs

This step trips up almost everyone, because two things that are invisible on the web become
real inside the app: what `localhost` means, and which origin the backend must allow.

## The build-time URL

A Vite app reads its backend URL from an environment variable at build time, and that value is
baked into the bundle. On the web this is easy to overlook, because you rebuild and redeploy
together. In the app it has a sharp consequence: the URL is frozen into whatever you built. If
you change which backend the app talks to, you must rebuild the app, not just redeploy the
website.

So decide the URL before you build, and rebuild after any change to it. A quick way to confirm
what actually shipped is to grep the built JS for the backend URL. Delete the old build folder
first, because stale hashed bundles from earlier builds linger and produce false results:

```bash
rm -rf dist && npm run build
grep -o "https://api.yourbackend.com" dist/assets/*.js   # expect a hit
grep -o "localhost:8000" dist/assets/*.js                # expect nothing
```

A stray match inside a bundled library is possible and harmless; what matters is your own API
base URL. If in doubt, look at the surrounding characters of the match to see if it is your
config or someone else's error string.

## Why localhost does not mean your computer

Inside the app, the web files load from the app's own local origin. When that code calls
`localhost`, it means the phone itself, not your development machine. So a build pointed at
`localhost` will fail on a real phone, because there is no backend running on the phone.

You have two honest setups.

**Production.** Point the URL at the real deployed backend, reachable over the public internet
with HTTPS. This works on any phone, over mobile data, with no cable. Use this for anything you
share or ship.

**Local backend during development.** Keep the URL as localhost, but bridge the phone's
localhost to your machine's backend over the USB cable. The `adb` tool has a reverse feature
that forwards a port on the phone to the same port on your computer:

```bash
adb reverse tcp:8000 tcp:8000     # use your backend's port
adb reverse --list                # confirm the forward is active
```

With that running, a call to `localhost:8000` from inside the app reaches the backend on your
computer.

The reason to use that reverse bridge, rather than just pointing at your computer's LAN IP, is
subtle but important if the app has OAuth login. Login providers reject raw private IP addresses
as redirect targets, while localhost is treated specially and is usually already registered.
Bridging localhost keeps the existing login redirect valid from the phone. If the app has no
login, a LAN IP would also work, but the bridge is the more reliable habit.

## CORS: allow the app's origin

The backend decides which browser origins may call it, through CORS. The app's WebView has its
own origin, which is not your website's domain and not localhost in the usual sense. It is the
app's internal local origin. The backend must include that origin in its allowed list, or every
call from the app is blocked, and the app looks broken with a generic "cannot reach server"
error even though the backend is healthy.

This is the most common cause of a freshly wrapped app failing to load data. If the app renders
but cannot fetch anything, suspect CORS first.

The app's origin on Android is typically `https://localhost` (Capacitor's default scheme). That
exact string is what the backend must allow, and it is easy to confuse with a plain-HTTP
localhost.

How to diagnose it cleanly: from your computer, make a request to the backend's health endpoint
with the app's origin set in the request's Origin header, and look at the response headers:

```bash
curl -i https://api.yourbackend.com/health -H "Origin: https://localhost" | grep -i "access-control-allow-origin"
```

If the response echoes that origin back in an allow-origin header, CORS is fine. If that header
is absent, the backend is rejecting the app's origin, and that is your bug. Fix it by adding the
app's origin to the backend's allowed origins. If the backend reads its allowed origins from
configuration rather than hardcoding them, this is a configuration change, not a code change,
which is the cleaner outcome.

Do this for both the local backend during development and the deployed backend for the shipped
app. Both need the app's origin allowed.

## A note on cleartext HTTP for local testing

Modern Android blocks plain HTTP by default, and the app's origin is secure, so a call to a
plain-HTTP local backend is blocked as mixed or cleartext content. For local development only,
you can allow cleartext to loopback addresses through a network security configuration, scoped
so it applies to debug builds and never to release builds.

Put the config in a debug-only source set so it never reaches release. Two files. A debug
manifest overlay that points the app at the config:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">
  <application
      android:networkSecurityConfig="@xml/network_security_config"
      tools:replace="android:networkSecurityConfig" />
</manifest>
```

And the config itself, permitting cleartext to loopback only:

```xml
<network-security-config>
  <domain-config cleartextTrafficPermitted="true">
    <domain includeSubdomains="false">localhost</domain>
    <domain includeSubdomains="false">127.0.0.1</domain>
    <domain includeSubdomains="false">10.0.2.2</domain>
  </domain-config>
</network-security-config>
```

Placed under the android project's debug source set (a `src/debug` folder, with the config under
`res/xml`), Gradle merges these into debug builds only. Release builds never see them and stay
strict HTTPS. Confirm later that this config is absent from the release bundle. Keep this
strictly debug-only. Production talks HTTPS and needs none of it.
