# Calm Notifications — Build Plan

Read `BUILD_BRIEF.md` first. This plan assumes that brief's context; it doesn't repeat the "why."

## Phase 0 — Scope and project setup (do this first, in the kickoff chat)

- [ ] Confirm scope with the owner: narrow (alert-overlay only) vs. broader (alert-overlay + notification-listener
      triage). Don't start Phase 3's listener work without an explicit yes here.
- [ ] Pick a package name (suggest `com.bos.calmnotifications` or similar, distinct from Liftoff's `com.bos.sphere`
      so there's no namespace collision if both are ever installed on the same device) and app display name.
- [ ] Scaffold a standard single-module (or small multi-module, if it grows) Android Gradle project: Kotlin,
      Jetpack Compose, minSdk/targetSdk matching current Play requirements at build time.
- [ ] Add a `CLAUDE.md` for this repo once conventions exist (gradle commands, test commands, branch policy) —
      don't invent one speculatively before there's a project to describe.
- [ ] Decide on a license (check whether Liftoff's own license, if any, should carry over) and add it.
- [ ] Basic CI (build + unit tests on push) once there's something to build.

## Phase 1 — Pure alert logic (lowest risk, fully portable, no Android framework needed)

- [ ] Port `ComicCause` / `ComicAlertLogic` (battery/signal threshold logic) from Liftoff's
      `core-signals/.../ComicAlertLogic.kt` — this is plain Kotlin, no Android dependency, safe to copy near-verbatim.
- [ ] Port its test suite (`ComicAlertLogicW85Test.kt`'s 7 cases) alongside it. Get this green before anything
      else — it's the foundation every later phase builds on.
- [ ] Decide here whether this app's thresholds (15% battery, signal level ≤1) should be fixed constants (as in
      Liftoff) or user-configurable. Liftoff deliberately kept them fixed because the request was "an option to
      show," not a tunable; revisit that choice for this app on its own merits.

## Phase 2 — Live battery/signal sources

- [ ] Port `BatterySource`/`AndroidBatterySource`/`FixedBatterySource` (sticky `ACTION_BATTERY_CHANGED` broadcast,
      `Context.RECEIVER_NOT_EXPORTED`, no permission).
- [ ] Build or port an equivalent `SignalSource`/`AndroidSignalSource` (Liftoff's `core-signals/.../RadarSignal.kt`
      — `ConnectivityManager` callback-based, with a `.settled(windowMs)` debounce worth keeping to avoid flicker).
- [ ] Unit-test both with their `Fixed*Source` doubles before touching any UI.

## Phase 3 — The overlay itself

- [ ] Build the Compose alert layer (`ComicLines`/`ComicPainter`-equivalent geometry + per-cause tinting — signal
      vs. battery vs. both must look visually distinct, per the owner's original "separate, distinguishable
      triggers" requirement from the Liftoff request this is descended from).
- [ ] Build the foreground overlay service:
  - `WindowManager.addView(...)` with `WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY`,
    `FLAG_NOT_TOUCHABLE | FLAG_NOT_FOCUSABLE | FLAG_LAYOUT_IN_SCREEN` (non-negotiable — this overlay must never be
    able to intercept a touch, a focus event, or a back/edge gesture; it only draws), `PixelFormat.TRANSLUCENT`,
    `MATCH_PARENT` x `MATCH_PARENT`.
  - A `ComposeView` hosted from a plain `Service` (no Activity) — give it its own
    `LifecycleOwner`/`ViewModelStoreOwner`/`SavedStateRegistryOwner` (implement on the service or a small holder
    class; this is a well-documented Android pattern, but easy to get subtly wrong — write a smoke test or do a
    real on-device check before trusting it).
  - `startForeground(...)` with `foregroundServiceType="systemAlertWindow"`, a low-key ongoing notification, and
    a companion `start(context)`/`stop(context)` pair.
  - Clean `onDestroy`: remove the overlay view before the usual teardown, guarded against double-removal.
- [ ] Permission flow: an explanation screen (what it's for, what it does/doesn't see — it draws, it doesn't
      read anything from other apps — a button to `Settings.ACTION_MANAGE_OVERLAY_PERMISSION`), with live,
      never-cached re-checks of `Settings.canDrawOverlays(context)` on every resume and before the service starts.
  Wire the service's start/stop to: the user's toggle AND the live permission check both being true — if either
  is false, the service must not be running (and must stop itself if it loses the permission while running).
- [ ] **First real device/emulator verification happens here.** Liftoff's own decision docs are explicit that
      this exact design (WindowManager overlay from a Service, ComposeView lifecycle wiring) was never checked on
      a real device — don't assume it works just because it compiles and passes Robolectric tests. Actually run
      it and look at it.

## Phase 4 — Settings / onboarding UI

- [ ] A minimal settings screen: on/off toggle, the permission-grant row, maybe the battery/signal threshold
      values if Phase 1 decided to make them configurable.
- [ ] First-run onboarding that explains what the app does and why it needs `SYSTEM_ALERT_WINDOW`, before ever
      sending the user to the system permission screen (cold system dialogs with no context get declined).

## Phase 5 — Notification triage (ONLY if Phase 0 confirmed the broader scope)

- [ ] Design the actual "calm" behavior first, in writing, before any code: what counts as "noisy," what
      muting/batching/snoozing looks like from the user's point of view, and exactly what data this ever touches
      (the honest target is "nothing about notification content ever leaves the device").
- [ ] `NotificationListenerService` implementation, its own permission-grant explanation screen
      (`ACTION_NOTIFICATION_LISTENER_SETTINGS`), and whatever storage/state the triage logic needs.
- [ ] This phase is big enough to warrant its own sub-plan once scoped — don't try to fit it into this document's
      level of detail prematurely.

## Phase 6 — Testing and polish

- [ ] Full unit-test coverage for every pure-logic piece (Phases 1–2), matching the thoroughness of Liftoff's own
      `ComicAlertLogicW85Test`/`ComicAlertWiringW85Test` (revert-and-confirm style: break a piece on purpose,
      confirm the right test catches it, then restore).
- [ ] A direct, if possible headless, test that the overlay's `WindowManager.LayoutParams` actually carries
      `FLAG_NOT_TOUCHABLE`/`FLAG_NOT_FOCUSABLE` — this is a safety-relevant property worth asserting in code, not
      just trusting by inspection.
- [ ] Manual on-device pass: permission granted / declined / revoked-while-running, battery low / signal low /
      both / neither, app killed and relaunched, device rebooted.

## Phase 7 — Store readiness (when/if this ships)

- [ ] Privacy disclosure appropriate to whichever permissions actually shipped (overlay-only is a much easier
      story than overlay + full notification access).
- [ ] Play Store's special-permission declaration form for `SYSTEM_ALERT_WINDOW` (and, if applicable,
      notification access) — both require an explicit justification in Play Console, reviewed by Google.

---

Prepared by Claude Code in the Liftoff Launcher session, ahead of a separate kickoff chat. Nothing past this
document and `BUILD_BRIEF.md` exists in this repo yet — Phase 0 is the real starting point.
