# Signing and building the release bundle

This is the last step the skill covers. The goal is a signed release bundle that is ready to
upload to a store. Uploading it, and everything in the store's console after that, is the
person's own job and outside this skill.

## Debug build versus release build

The debug build you have been testing with is fine for putting on your own phone and for handing
directly to a friend, but a store will reject it. It is signed with an automatic debug key, it
is marked debuggable, and it may carry development-only settings like the cleartext allowance.

A store wants a release build: signed with your own key, not debuggable, and pointed at
production. Stores generally prefer the Android App Bundle format over a raw APK, and they
generate the per-device APKs from that bundle themselves.

## The keystore is permanent, so treat it that way

To sign a release you create a keystore, which holds your signing key. Understand one thing
clearly before creating it: every future update to the app must be signed with the same key. If
you lose the keystore file or forget its password, you can never update the app again. You would
have to publish a brand new listing under a new app id and lose all your existing users and
history.

So the moment you create it, back up the keystore file somewhere safe and separate, and record
its passwords in a password manager. This is the single most irreplaceable artifact in the whole
project.

Also, never commit the keystore or its passwords to version control. Add them to the ignore
list before you create them, so there is no window where they could be staged by accident.

## Create the keystore

You can create it inside Android Studio, through its signed-bundle flow, which has the advantage
that you type the passwords into the IDE rather than into a shell where they could land in
history. There is also the key tool shipped with the JDK. Using the JDK bundled with Android
Studio:

```bash
keytool -genkeypair -v -keystore your-release.jks -storetype PKCS12 \
  -keyalg RSA -keysize 2048 -validity 10000 -alias yourapp
```

It prompts for a store password and some identity fields. Choose a validity long enough to
outlast the app. Confirm the key landed:

```bash
keytool -list -v -keystore your-release.jks
```

## Wire signing into the build without leaking secrets

The clean pattern is to keep the signing credentials in a separate properties file that is
ignored by version control, and have the build read from it. The properties file holds the path
and passwords:

```
storeFile=your-release.jks
storePassword=...
keyAlias=yourapp
keyPassword=...
```

The build config loads that file if it exists and uses it to sign the release. In the app's
Gradle build, before the android block, read the file, and inside the android block wire it into
a signing config and the release build type:

```groovy
def keystorePropsFile = rootProject.file("keystore.properties")
def keystoreProps = new Properties()
def hasKeystore = keystorePropsFile.exists()
if (hasKeystore) { keystoreProps.load(new FileInputStream(keystorePropsFile)) }

android {
  signingConfigs {
    if (hasKeystore) {
      release {
        storeFile rootProject.file(keystoreProps['storeFile'])
        storePassword keystoreProps['storePassword']
        keyAlias keystoreProps['keyAlias']
        keyPassword keystoreProps['keyPassword']
      }
    }
  }
  buildTypes {
    release {
      if (hasKeystore) { signingConfig signingConfigs.release }
    }
  }
}
```

If the file is absent, for a fresh clone or a debug-only build, the build simply skips release
signing and still works. That way the project builds for anyone without the secrets, and only
someone with the credential file can produce a signed release.

Include a template of that properties file, with placeholder values, so anyone setting up
release signing later knows exactly what fields it needs. The template is safe to commit because
it holds no real values, but make sure the real properties file and the keystore itself are both
in the ignore list before you create them.

## Store-managed signing

Many stores now offer to manage the final signing key themselves. In that model your own key
becomes an upload key: you still sign every upload with it, but the store re-signs with its own
key for distribution. This is the common default. It does not remove your need to keep your
upload key safe, because you still need it for every upload, but it does give you a recovery path
if you ever lose the upload key. Either way, guard your key.

## Point at production and set the version

Before building the release, set the backend URL to production and rebuild the web app, so the
production URL is baked into the bundle. Confirm it, since a release pointed at a dev URL is a
silent failure that only surfaces once installed.

Every upload to a store needs a version code that strictly increases from the last one. This is
a build number, separate from the human-facing version name. Bump the version code for each new
bundle, or the store rejects it as a duplicate.

## Build the bundle

Build the web app, sync it into the native project, then have Gradle assemble the signed release
bundle:

```bash
npm run build && npx cap sync android
# then, with JAVA_HOME set to the bundled JDK, from the android folder:
./gradlew bundleRelease
```

With the signing credentials in place, the output is a signed bundle in the release output
folder, at a path like `app/build/outputs/bundle/release/app-release.aab`. For a signed APK
instead of a bundle, use the assemble-release task rather than the bundle task.

## Verify before handing it over

A few checks catch the mistakes that would otherwise only surface after upload. A bundle is a
zip, so you can inspect it:

- Confirm the production URL is baked into the shipped web assets and no development URL is. The
  web assets live under a public assets path inside the bundle; extract a JS file and grep it for
  your API base URL and for any stray localhost.
- Confirm the bundle is signed with your key. The signing verification tool from the Android
  build tools prints the certificate; expect your identity in it. For an APK:

  ```bash
  apksigner verify --print-certs your-app.apk
  ```

- Confirm no development-only settings, like the cleartext network config, leaked into the
  release. List the bundle contents and check the network security config is not present:

  ```bash
  unzip -l app-release.aab | grep -i network_security   # expect no match
  ```

Once those pass, the bundle is ready to upload. That is where this skill ends.

## Sharing a plain APK instead

If the person only wants to hand the app to a few people directly, without a store, a debug or
release APK works. The recipient allows installation from unknown sources and installs the file.
This is fine for testing among friends, but it is not a substitute for a store release for real
distribution.
