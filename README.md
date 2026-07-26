<div align="center">

# Capacitor Android Wrapper

**An agent skill that turns an existing React web app into a native Android app, without rewriting the UI.**

<sub>Machine setup · Capacitor · running on a real phone · auth · icons · signing a release bundle</sub>

</div>

<br />

## What this is

This repository is an agent skill. A skill is a focused guide that an AI coding agent loads when
it recognizes a matching task, so it can do that task well instead of figuring it out from
scratch. It follows the portable skill format, a `SKILL.md` with reference files, so it works in
any agent harness that supports skills, not one specific tool.

This one covers a specific job: taking a React web app that already works and shipping it as an
Android app using [Capacitor](https://capacitorjs.com/). Capacitor puts your existing web build
inside a native shell, so the same code runs as both a website and an app. You write the UI once,
and the website is not affected.

## Why it exists

Wrapping a web app sounds simple, and the setup is. The parts that are not simple are the ones
that only show up once the app is on a real phone: login that worked on the website suddenly
fails, the app cannot reach its own backend, the icon comes out tiny, and a release build gets
rejected by the store for reasons the error message does not explain.

Those problems have known causes and known fixes, but rediscovering them costs hours and usually
a few detours through search results that are written against an older version. This skill
captures that hard-won path in one place: the exact commands, the code snippets, the gotchas, and
where to look when something is not covered.

## What it covers

- Getting the machine ready, so a build does not fail halfway through
- Adding Capacitor to an existing project
- Running the app on a real phone and debugging it with familiar browser tools
- Pointing the app at the right backend, and the CORS that a WebView needs
- Making login work inside the app, when a cookie or OAuth flow breaks in a WebView
- Adding the app icon and splash screen without the common sizing trap
- Signing and building a release bundle that is ready to upload

It stops at a signed bundle ready to upload. The store console itself, listing and review, is
left to you.

## Who it helps

Anyone with a working React app, usually built with Vite, often with a separately deployed
backend, who wants it on the Play Store, a shareable APK to hand to testers, or a fresh release
bundle. It is written to be generic, so it applies to your project, not one specific app.

## How to use it

Add this skill to your agent's skills, then describe the task in your own words, for example
"put my React app on the Play Store" or "why does login fail inside my app". The agent loads the
skill when the task matches and works through it with you, reading each detailed reference only
when that step is reached.

## What is inside

```
SKILL.md                        the workflow, the mental model, and the ordered path
references/
  prerequisites.md              the machine-setup gate
  setup.md                      adding Capacitor
  local-testing.md              running and debugging on a real phone
  backend-and-cors.md           the backend URL and CORS a WebView needs
  auth-cookie-to-native.md      making login work inside the app
  icons-and-splash.md           the app icon and splash screen
  release-signing.md            keystore, signing, and building the bundle
  troubleshooting.md            the failures that actually happen, and their causes
  research-and-getting-unstuck.md   how to navigate, and how to research when stuck
```

<div align="center">
<sub>Built from a real migration. Generic by design, with no project specifics baked in.</sub>
</div>
