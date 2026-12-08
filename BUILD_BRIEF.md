# Calm Notifications — Build Brief

## Origin and why this is a separate app

This app is being spun out of **Liftoff Launcher** (`mbaliga/BOS_launcher`, package `com.bos.sphere`, branch
`claude/clever-mccarthy-804ej7`), where the owner had asked for a "spidey-sense" visual alert — comic-book speed
lines — that appears when battery or signal drops low, "with the right permissions... over any app ideally."

Liftoff already shipped the home-screen-only half of that (wave 85, commit `18d1f645`): a pure `ComicCause`
trigger (battery alone / signal alone / both, deliberately kept as separate, distinguishable causes rather than
one generic "something is low" bit), live battery and signal observers, and a `ComicAlertLayer` composable that
draws over Liftoff's own fixed home backdrop.

Extending that to draw **over every other app** needs `SYSTEM_ALERT_WINDOW` (an invasive, often-abused special
access — it's the classic tapjacking/overlay-phishing permission) plus a system-wide-overlay foreground service.
Liftoff has its own enforced guardrail (`PrivacyAuditTest` in `core-quality`) and documented architecture decision
(`docs/handoff/config_and_logic.md`) that this permission is **deliberately absent** from the launcher — a
launcher that sits on your home screen and reads/writes your settings is already a privileged, trusted surface,
and the owner decided not to widen its footprint further.

The owner's resolution, verbatim: **"We keep only the launcher-home notifications here, all system-wide, and
somewhat invasive permissions for notifications go into the calm notifications app."**

So: Liftoff Launcher stays narrow (home-screen effects only, no `SYSTEM_ALERT_WINDOW`, no system-wide notification
access). This app, **Calm Notifications**, is where every system-wide / cross-app / invasive-permission piece of
that original request lives instead — as its own standalone Android app with its own, separately-reviewable
permission footprint, separately-stated privacy posture, and separate store listing.

## What this app is (working scope — confirm in the kickoff chat)

Two candidate scopes, not yet decided — **the first thing the next chat should do is pick one** (or confirm
both are in scope, phased):

1. **Narrow scope**: just the battery/signal "spidey-sense" alert, drawn over whatever app is in front, via
   `SYSTEM_ALERT_WINDOW` + a foreground overlay service. A small, single-purpose utility.
2. **Broader scope** (suggested by the app's name, "calm notifications"): the alert above, *plus* a genuine
   notification-triage feature — reading the system's notifications via a `NotificationListenerService` to mute,
   batch, snooze, or otherwise calm down noisy notification streams across all apps. This is the more invasive,
   more ambitious reading of "somewhat invasive permissions for notifications."

Either way, the alert-overlay piece is in scope; the notification-listener triage piece is optional/TBD. Don't
assume scope 2 without the owner confirming it — it's a materially bigger, more sensitive feature (reading the
content of every notification on the device).

## What already exists to build from

Liftoff's own (already-shipped, home-screen-only) version of the alert is a working reference design, not code to
depend on — this is a standalone app, not a module of Liftoff, so port/adapt the *design*, don't add a dependency
on Liftoff's Gradle modules:

- `core-signals/.../ComicAlertLogic.kt` — pure `ComicCause` enum `{None, Battery, Signal, Both}` +
  `ComicAlertLogic.causeOf(battery, signal)`. Thresholds: battery ≤15% and not charging; signal level ≤1 (weak or
  none). Fully unit-tested (`ComicAlertLogicW85Test.kt`, 7 cases including the exact-threshold boundaries and the
  "charging phone never trips the battery cause" rule) — copy the test shape, not just the production code.
- `core-signals/.../BatterySource.kt` and the existing `SignalSource`/`AndroidSignalSource` — live battery via the
  sticky `ACTION_BATTERY_CHANGED` broadcast (`Context.RECEIVER_NOT_EXPORTED`, no permission needed), live signal
  via `ConnectivityManager` callbacks. Both have a `Fixed*Source` test double for injection.
  `feature-grid/.../ComicAlertLayer.kt` — the Compose layer that combines both into a cause and renders per-cause
  tinted "comic lines" (signal = a neutral ink tone, battery = warm amber-red, both = layered) plus a live-region
  accessibility announcement.
- An **attempted, reverted** over-other-apps implementation: a `ComicAlertOverlayService` design was drafted for
  Liftoff (foreground service, `WindowManager.addView` with `TYPE_APPLICATION_OVERLAY`, a `ComposeView` wired with
  manual `LifecycleOwner`/`ViewModelStoreOwner`/`SavedStateRegistryOwner` so Compose can run outside an Activity,
  `FLAG_NOT_TOUCHABLE | FLAG_NOT_FOCUSABLE | FLAG_LAYOUT_IN_SCREEN` so the overlay is purely visual and can never
  intercept touches or gestures). It was abandoned *for Liftoff* specifically because of the permission-footprint
  conflict above, not because the design itself was wrong — that design is exactly the starting point for this
  app's core service. Nothing from that attempt was committed anywhere; it needs to be rebuilt here from this
  description.
- Liftoff's permission-grant UX pattern is worth copying stylistically even though the code stays in Liftoff: an
  explanation screen (what the permission is for, what it does/doesn't see, a button that opens the right system
  settings screen, re-checked live on every resume — never cached as a boolean pref) before ever sending the user
  to Android's overlay-permission settings page.

## Permissions this app will hold (that Liftoff deliberately does not)

- `SYSTEM_ALERT_WINDOW` — draw the alert over other apps. Requires the user to explicitly grant it via
  `Settings.ACTION_MANAGE_OVERLAY_PERMISSION`; must be re-checked live (`Settings.canDrawOverlays`), never assumed
  or cached, since the OS can revoke it at any time.
- `FOREGROUND_SERVICE` + `FOREGROUND_SERVICE_SYSTEM_ALERT_WINDOW` — Android 14+ requires declaring the specific
  foreground-service type matching what the service actually does.
- `POST_NOTIFICATIONS` — for the foreground service's own low-key ongoing notification.
- If scope 2 (notification triage) is confirmed: `BIND_NOTIFICATION_LISTENER_SERVICE` — reads the content of every
  notification on the device. This is the single most sensitive permission this app could hold; the privacy
  story for it (what's read, what's stored, what leaves the device — the honest answer should be "nothing leaves
  the device") needs to be nailed down and stated plainly before writing any code against it.

## Non-goals

- Not a launcher. No home screen, app grid, dock, wallpaper, or icon theming — that's Liftoff's job.
- Not a font-picker, not a theme engine.
- Don't duplicate Liftoff's settings surface; this is a focused, single-purpose (or narrowly-scoped) utility app.

## Platform

Android, Kotlin, Jetpack Compose — same stack as Liftoff, for familiarity and so the alert-effect code ports
cleanly, but a fully independent app/package (no Gradle dependency on Liftoff's modules).

## Prepared by

This brief and the accompanying `PLAN.md` were prepared by Claude Code while working in the Liftoff Launcher
session, at the owner's request, ahead of a separate chat where the actual implementation will begin. No app code
exists yet in this repository.
