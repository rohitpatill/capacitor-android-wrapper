# Making login work inside the app

If the app has login, this is the hardest part of the whole job, and it touches both the
frontend and the backend. Do not fold it into the initial setup. Get everything else working
on the device first, confirm it, then take this on. That way, when login misbehaves, you know
the rest is fine.

Skip this file entirely if the app has no accounts.

## Why the website's login breaks in the app

Two facts collide.

First, if the app uses a session cookie, the app's WebView cannot use it the way the website
does. The website's cookie belongs to your domain. The app's WebView runs on its own local
origin, a different world with its own separate cookie storage. A cookie set for your domain is
not automatically the app's to send.

Second, if login uses OAuth with a provider like Google, the provider refuses to run its login
screen inside an embedded WebView. This is a deliberate security rule on their side, and it
shows up as an explicit error about a disallowed user agent. So you cannot just open the normal
login flow inside the app and expect the consent screen to load.

Put together: the app cannot rely on the cookie, and it cannot run OAuth inside its own
WebView. You need a different path for the app while leaving the website's path untouched.

## The shape of the fix

The idea is one session, two ways to carry it.

Keep whatever signed session token the backend already issues. On the website it keeps riding
in the cookie, unchanged. For the app, deliver that same token by a different route and have
the app send it back in a header instead of a cookie.

The flow for the app:

1. The app opens the login URL in the real system browser, not its own WebView. The system
   browser is a real browser, so the provider allows OAuth there. Use the Browser plugin to
   open it.

2. Mark this login as coming from the app, so the backend knows to finish differently. A clean
   way is a flag that the backend carries inside its own signed state value through the OAuth
   round trip, so it cannot be tampered with and it survives the trip to the provider and back.

3. The backend finishes login as usual, then, seeing the app flag, redirects back to the app
   through a custom URL scheme instead of setting a cookie. The redirect carries the session
   token as a parameter.

4. The operating system hands that custom-scheme URL to the app. The App plugin fires an event
   when the app is opened by such a URL. The app reads the token out of it, stores it, and
   closes the browser tab.

5. From then on, the app sends that token in an Authorization header on every request. The
   backend already validates the same token from the cookie for the website, so you extend it to
   accept the header too. The website path does not change at all.

## The pieces you build

On the frontend:

- A small module that stores the token in native storage and hands it out. Use the Preferences
  plugin, and cache the value in memory so the request layer can read it without awaiting on
  every call. On the web every function is a no-op returning null, so the website keeps using
  the cookie. A sketch:

  ```js
  import { Preferences } from '@capacitor/preferences';
  import { Capacitor } from '@capacitor/core';

  let cached = null;
  export function getToken() { return cached; }          // sync, safe in a fetch wrapper
  export async function loadToken() {                    // call once at startup
    if (!Capacitor.isNativePlatform()) return null;
    cached = (await Preferences.get({ key: 'sessionToken' })).value || null;
    return cached;
  }
  export async function storeToken(t) {
    cached = t || null;
    if (!Capacitor.isNativePlatform()) return;
    if (t) await Preferences.set({ key: 'sessionToken', value: t });
    else await Preferences.remove({ key: 'sessionToken' });
  }
  ```

- The request layer attaches the token as a header when it exists. On the web there is no token,
  so nothing is attached and the cookie still authenticates:

  ```js
  const token = getToken();
  fetch(url, {
    credentials: 'include',   // keeps the cookie working on the web
    headers: { ...(token ? { Authorization: `Bearer ${token}` } : {}) },
  });
  ```

- A listener for the custom-scheme open event that pulls the token from the incoming URL and
  stores it (shown in the native section below).
- The login action branches: on the web it does the normal redirect, and in the app it opens
  the system browser with the app flag set:

  ```js
  if (!Capacitor.isNativePlatform()) {
    window.location.href = `${API}/auth/login`;          // web: normal redirect
  } else {
    const { Browser } = await import('@capacitor/browser');
    await Browser.open({ url: `${API}/auth/login?native=1` }); // app: system browser
  }
  ```

Keep all of this web-versus-native branching behind one small platform module, so it does not get
scattered through the app. Load the stored token before the first render, so the first auth check
already carries it and a logged-in user is not flashed the login screen.

On the backend:

- Accept the session token from either the cookie or the Authorization header. Check the header
  first, fall back to the cookie. This is the only change the website's flow sees, and it is
  additive, so the website behaves identically.
- On the login start, read the app flag and remember it inside the signed state.
- On the login finish, if it was an app login, redirect to the custom scheme with the token
  rather than setting a cookie.

On the native side:

- Register the custom URL scheme in the Android manifest so the OS routes those URLs to the
  app. Add an intent filter to the main activity for a scheme and host of your choosing:

  ```xml
  <intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="com.example.yourapp" android:host="auth" />
  </intent-filter>
  ```

  The scheme value also lives in a generated strings resource that Capacitor reads (a
  `custom_url_scheme` string). Make sure both agree. A stale value here silently breaks the
  return leg, and it is easy to miss. After changing it, confirm the OS actually registered the
  scheme:

  ```bash
  adb shell pm dump com.example.yourapp | grep -i "com.example.yourapp://"
  ```

The listener in the app that catches the return looks roughly like this, using the App plugin.
It reads the token from the incoming URL, stores it, and closes the browser tab:

```js
import { App } from '@capacitor/app';
import { Browser } from '@capacitor/browser';

App.addListener('appUrlOpen', async ({ url }) => {
  if (!url.includes('://auth')) return;
  const token = new URLSearchParams(url.split('?')[1] || '').get('token');
  try { await Browser.close(); } catch {}
  if (token) {
    await storeToken(token);   // your native storage wrapper
    refreshAuthState();        // force a fresh auth fetch, see the gotchas below
  }
});
```

## Real-time connections need their own handling

If the app uses WebSockets, they cannot carry a normal Authorization header, because the
browser WebSocket API does not allow custom headers. So the header trick does not work for
sockets. The usual answer is to pass the token as a query parameter on the socket URL, and have
the backend accept it from there in addition to the cookie. Keep that token-reading logic in one
shared place on the backend, so every socket endpoint gets it, rather than repeating it.

Be aware the token then appears in the socket URL, which can show up in server logs. Over a
secure connection it is encrypted in transit. If that logging exposure matters, a short-lived
single-use ticket for the socket is a stronger pattern, but it is more work and often not needed
at first.

## Two things that waste an afternoon if missed

After a login returns and the token is stored, the screen may still show the login page. This
happens when the app's data layer cached the earlier "not logged in" result and does not refetch
on its own. The fix is to force a fresh fetch of the auth state after the token arrives, not just
mark it stale.

Tokens are tied to whichever backend signed them. A token from your local backend will not
validate against production, and the reverse. After switching which backend the app points at,
clear the app's stored token or log in again, or you will chase a phantom failure.

## Confirming the backend actually has the app path deployed

When login opens the browser, succeeds, but does not return to the app, a common cause is that
the backend serving production does not yet have the app-aware login code, even though it is
committed. Before debugging the app, confirm the deployed backend behaves differently for an app
login than a web one. If the app flag is carried in the backend's signed state, you can see that
difference in the state value the login endpoint sets. Hit the login start once without the flag
and once with it, and compare. If they are identical, production is running the old code, and no
amount of app-side debugging will help until it is deployed.

The same reasoning applies to any server-side behavior you added: verify it against the actual
deployed server, not just your local one, because the app talks to the deployed server.

## Environments

Two things outside the code must line up for the app's login to work in production: the
backend's allowed origins must include the app's origin, and the login provider's console must
list the production callback the backend uses. If the deep-link scheme or the app id changes
later, the backend's redirect target for the app must change to match, so keep that in
configuration rather than hardcoded. When the app id changes, the deep-link scheme changes in
several places at once: the manifest intent filter, the generated strings resource, and the
backend's redirect target. Change all of them together, or the return leg breaks.
