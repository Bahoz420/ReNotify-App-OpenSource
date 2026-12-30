# Changelog

## 1.9.2

Nothing changes in what the app does. The build is ready for F-Droid: store
texts in `fastlane/`, no Google dependency block in the APK, and the icon and
images have a free license of their own.

## 1.9.1

- Right after setup the history already holds what was in the status bar.
  Before, it started empty. This happens once, and only into an empty history.
- A card on the first day says plainly where the history starts: notifications
  cleared before setup cannot be brought back by any app.
- The "Allow restricted settings" step of the setup only shows when Android
  actually asks for it, that is for an APK downloaded or copied onto the phone
  on Android 13 or newer. Installed through a store, setup starts with
  notification access.

## 1.9.0

Nothing changes in what this edition does. The Play Store edition got a
purchase that works on the first tap and a trial that starts by itself. The
code both editions share now asks one place, `FreeTier`, whether the limits of
the free version apply to rules and the status bar filter; in this edition
they never do.

## 1.8.7

- New, in beta: "Real silence" in Settings. ReNotify plays the sound and
  vibration of notifications itself, so rules that hide or silence a
  notification take effect before anything rings. Calls are never affected,
  and if ReNotify stops running, Android plays the sounds again.
- The Push up switch on a rule's gear now works for silence rules: on, the
  notification still shows a banner without sound; off, it lands quietly in
  the notification bar.

## 1.8.6

First open source release, with a signed APK on the Releases page.

The app as it is on Google Play, with every feature free and without the
parts that only the Play Store edition needs: no purchases, no trial, no
banner for our other apps, no RevenueCat. Statistics are off unless the build
sets a server, and even then only after the user agreed.

Recent changes that are part of this release:

- Usage statistics only after consent, crash reports included.
- Rules can silence a notification instead of hiding it.
- Auto-delete the history after 1, 3, 7, 30 or 90 days.
- Back goes up one level instead of leaving the app; the app opens on the
  list of all apps; a notification shows when its reminder is due.
- German texts say "Benachrichtigungen" throughout.
