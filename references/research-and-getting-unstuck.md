# Research and getting unstuck

This file is about what to do when the skill's guidance runs out: when a version has moved, a
command has changed, an error is not in the troubleshooting list, or the task hits something the
skill did not anticipate. It also explains how to navigate the skill itself.

## How to navigate this skill

The main file lays out the path in order. Each step points to one reference file. Read the
reference for the step you are on, not everything upfront, so the context stays focused.

- Machine not ready, or unsure what to install: prerequisites.
- Adding Capacitor, config, first native project: setup.
- Getting it onto a phone, debugging with the WebView inspector: local-testing.
- Data not loading, wrong backend, CORS: backend-and-cors.
- Anything about login: auth-cookie-to-native. This is the largest and hardest piece.
- App icon or splash: icons-and-splash.
- Keystore, signing, building the release bundle: release-signing.
- Something broke and you want the likely cause fast: troubleshooting.

When an error appears, go to troubleshooting first. It lists the failures that actually happen
and their real causes, which are often not what the error message suggests. Only research from
scratch if it is not there.

## Verify versions before trusting any specific number

The commands and snippets across these files worked with a particular Capacitor major version
and Android toolchain. Those move. Version numbers, required SDK levels, config file formats, and
CLI flags all change between major versions. Before relying on a specific number or flag, and
especially when the installed version differs from what a file mentions, verify against current
sources rather than memory.

The sources worth checking, in rough order of authority:

- The official Capacitor documentation, for config format, the CLI, and platform requirements.
- The Capacitor project's changelog and release notes, for what changed between versions. This
  is the fastest way to spot a breaking change that explains a sudden failure after an upgrade.
- The specific plugin's documentation, for the plugins you use, since plugin APIs can change
  independently of the core.
- The Android developer documentation, for SDK levels, manifest entries, adaptive icons, and
  network security config. This is the authority for anything on the native side.
- The login provider's own documentation, for OAuth rules, redirect requirements, and the
  reasons it blocks embedded browsers.

## When to spin up a dedicated research pass

Some problems are worth stepping out of the build to research properly, rather than guessing
inline. Good triggers:

- The installed major version is clearly newer than what the guidance assumes, and you want to
  confirm the config format, the CLI commands, and the toolchain requirements for that version
  before proceeding.
- An error is not in the troubleshooting list and a quick search does not immediately explain it.
- You are about to make an irreversible or expensive decision, like the signing setup or anything
  a store treats as permanent, and you want the current best practice confirmed.
- The task needs a capability this skill does not cover, like adding push notifications, a
  specific native plugin, or the iOS platform.

If a research agent or a web search tool is available, use it for these. Give it a tight brief:
the exact version in play, the specific question, and what a good answer looks like. Ask it to
cross-check more than one source and to flag what is confirmed versus uncertain, because docs and
blog posts lag behind releases and contradict each other. Prefer official docs and changelogs
over tutorials, which are often written against an older version.

A good research brief names the version, states the one question, and says what to return. For
example: confirm, for the current Capacitor major version, the exact config file format for a
plain JavaScript project, the CLI command to add the Android platform, and the minimum Android
Studio and SDK level required, citing the official docs and noting anything that changed from the
previous major version.

## How to reason about a WebView-specific failure

Most surprises in this work come from the app being a WebView, which is stricter than a normal
browser tab about three things: cookies, cleartext HTTP, and OAuth in embedded browsers. When
something works on the website but not in the app, suspect one of those three first. The WebView
inspector, reached through the desktop browser's remote inspection, shows you the real request
and the real error, which almost always points at the cause faster than reading Android logs.

## Keep the website safe while changing things

Throughout, hold one line: nothing done for the app should change how the website behaves. Every
native-only branch should be inert on the web, gated behind a single check for whether the app is
running natively. If a change to shared code could affect the website, that is a signal to route
it through the platform seam instead. When in doubt, build the web app and confirm it still runs
normally in a browser.
