<p align="center">
  <img src="docs/banner.png" alt="ReNotify: never lose a notification again. History, resend, rules." width="720">
</p>

# ReNotify

[![Build](https://github.com/Bahoz420/ReNotify-App-OpenSource/actions/workflows/build.yml/badge.svg)](https://github.com/Bahoz420/ReNotify-App-OpenSource/actions/workflows/build.yml)

A notification history for Android. ReNotify keeps every notification you
receive, including the ones you swiped away, and can put any of them back into
your notification bar with its original time.

This is the open source edition. Every feature is free, there are no purchases,
no banners and no advertising, and it sends nothing anywhere unless whoever
built it chose a statistics server (see [Statistics](#statistics)).

<p align="center">
  <a href="https://github.com/Bahoz420/ReNotify-App-OpenSource/releases/latest"><b>Download the APK</b></a> ·
  <a href="https://play.google.com/store/apps/details?id=com.renotify.android">Google Play edition</a> ·
  <a href="https://re-notify.com">re-notify.com</a>
</p>

## 🇨🇳 简体中文汉化版 / Sinicized build (fork maintained by [longyun886](https://github.com/longyun886))

**中文** — 本 fork 为上游添加了**完整的简体中文本地化**：新增 `values-zh-rCN`（172 条字符串全量翻译，
与英文 1:1 对齐，[PR #1](https://github.com/Bahoz420/ReNotify-App-OpenSource/pull/1) 已提交上游），
并通过 CI 构建签名 APK 发布，无需改动任何代码——语言跟随系统的「应用语言」设置（Android 13+）。

**English** — this fork adds a **complete Simplified Chinese localization** (`values-zh-rCN`, 172 strings,
1:1 key parity, offered upstream via [PR #1](https://github.com/Bahoz420/ReNotify-App-OpenSource/pull/1))
and publishes CI-built, signed APKs. No code changes: the language follows Android's per-app locale (13+).

| 项目 / Item | 链接 / Link |
|---|---|
| 汉化版 APK 下载 / Localized APK | **[v1.9.1-zh-rCN Release](https://github.com/longyun886/ReNotify-App-OpenSource/releases/tag/v1.9.1-zh-rCN)** |
| 全部发布与校验和 / All releases & checksums | <https://github.com/longyun886/ReNotify-App-OpenSource/releases> |
| 汉化改动 / What changed | `app/src/main/res/values-zh-rCN/strings.xml`（仅新增资源 / resources only） |
| 上游 PR / Upstream PR | [Bahoz420/ReNotify-App-OpenSource#1](https://github.com/Bahoz420/ReNotify-App-OpenSource/pull/1) |
| 汉化流水线 / Build pipeline | 分支 `ci/zh-rCN-release`（签名 release 构建 + tag 自动发版） |

> ⚠️ 签名说明 / Signature note：fork 使用自有密钥签名 / fork-signed with its own key ——
> 与官方包互升级需先卸载 / uninstall required when switching between official and fork builds。

<table>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/history.png" width="190" alt="The history: every notification, also the swiped-away ones"><br><sub>Every notification, also the swiped-away ones</sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/resent-in-notification-bar.png" width="190" alt="Saved notifications put back into the notification bar"><br><sub>Back into the notification bar</sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/create-notification.png" width="190" alt="Creating your own notification with date and time"><br><sub>Your own notifications</sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/app-filter.png" width="190" alt="Choosing which apps are recorded"><br><sub>You choose which apps are recorded</sub></td>
  </tr>
</table>

## Download

Signed APKs are on the
[Releases page](https://github.com/Bahoz420/ReNotify-App-OpenSource/releases).
The app id is `com.renotify.oss`, so it installs next to the Play Store
edition instead of replacing it.

To check that an APK really comes from us, compare its signing certificate
(`apksigner verify --print-certs ReNotify-*.apk`) with this SHA-256:

```
1C:BA:8A:C6:70:BE:0C:D3:64:AE:B8:87:33:6C:48:FE:36:85:E1:81:91:5A:09:26:1A:C5:C2:85:73:64:EC:A8
```

## What it does

- **History.** App, title, full text and time of every incoming notification,
  grouped by app and searchable. Text can be selected, copied and shared.
- **Resend.** Push any saved notification back into the notification bar,
  one at a time, several at once, or all of them, with the original timestamp
  and the original app's icon.
- **Remind me later.** Turn a notification into a reminder: in an hour, this
  evening, tomorrow morning, or at a time you pick.
- **Rules.** Hide or silence notifications by app, keyword and time of day.
  Whatever a rule hides still lands in the history.
- **Status bar filter.** Let only the apps you choose stay in the status bar.
- **Delivery per notification.** Banner, sound, vibration and flashlight,
  decided per notification or per app.
- **Your own notifications** with any title, text, date and time.
- **Widgets** for the home screen: a list, a single row, or a counter for today.
- **Trends**: which apps interrupt you most, and when.
- **Auto-delete** after 1, 3, 7, 30 or 90 days, and CSV export.
- English, German, Spanish, French, Italian and Portuguese, with dark mode.

## Limits worth knowing

- Recording starts when the app gets notification access. No app can read
  notifications from before that.
- Only text is stored, not images or attachments.
- A resent notification opens the exact chat or page it pointed to for about
  six hours and until the phone restarts. Android discards that link
  (the PendingIntent) after that; the notification then opens the app.
- Android starts a notification's sound before any app is told about it. A
  silence rule cuts the sound off and removes the banner, but a short tone can
  still get through.
- Calls, alarms, calendar reminders, navigation, media players and running
  services are never hidden or silenced, by any rule or filter.
- Whether every notification is captured also depends on the phone's battery
  management. The app shows how to exempt it.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.svg">
  <img src="docs/architecture-light.svg" width="100%" alt="On the phone: a NotificationListenerService sees every notification, a Room database keeps the searchable history, rules hide or silence by app, keyword and time, a repost engine rebuilds notifications with their original time and icon, and exact alarms run reminders. Off the phone: nothing by default. Statistics only with your own server and the user's consent.">
</picture>

Everything happens on the phone. A `NotificationListenerService` stores each
incoming notification in a Room database. Rules decide what is hidden or
silenced, and whatever they hide still lands in the history. The repost engine
rebuilds a saved notification with its original time and the app's icon, and a
tap on it opens that app. Exact alarms run reminders and snoozes. The interface is Jetpack
Compose with Material 3.

## Permissions

| Permission | Why |
| --- | --- |
| Notification access | Reading and saving notifications. Granted in system settings, revocable at any time. |
| Post notifications | Putting saved notifications back and showing reminders. |
| Exact alarms | Reminders at the minute you picked. |
| Receive boot completed | Re-arming reminders after a restart. |
| Vibrate | Vibration for resent notifications, if you want it. |
| Ignore battery optimizations (request) | Asking to be exempted, so the history has no gaps. |
| Internet | Only for the statistics described below. A build without a statistics server never opens a connection. |

Notification content stays in a local database on the device. Uninstalling the
app deletes it.

## Statistics

Statistics are off unless the build has a server for them. This repository
ships without one: the `TELEMETRY_URL` placeholder is empty, the app never asks
and never sends.

If you build the app for others and want to see which versions are in use,
put your own server into `secrets.properties`:

```properties
TELEMETRY_URL=https://stats.example.com
```

The app then asks each user once and sends nothing until they agree. With
consent it sends, about once a day, `POST /api/ping` with this JSON:

```json
{
  "device": "random UUID created by the app",
  "version": "1.8.6",
  "versionCode": 20,
  "sdk": 36,
  "locale": "de-DE",
  "notifTotal": 1234
}
```

and after a crash `POST /api/error` with `device`, `version`, `at` (time in
milliseconds) and `stack` (the stack trace, at most 4000 characters). Never
notification content, titles or app names. Withdrawing consent deletes the
random ID on the device.

## The Play Store edition

ReNotify is also on Google Play. That edition is built from the same code by
Fluxera LLC and differs in what it adds around the app:

- Pro is a one-time purchase through Google Play Billing; the free version
  keeps the last 7 days of history and runs one rule, and every new install
  gets all Pro features for 14 days.
- The free version shows a small banner for our own apps. No ad network.
- The RevenueCat SDK runs in observer mode for revenue statistics. It contacts
  RevenueCat on every app start with a random identifier; it receives purchase
  confirmations, never notification data, names or email addresses.
- Statistics go to re-notify.com, only after the user agreed, as described
  above.

None of that is in this repository.

## Building

You need JDK 17 or newer and the Android SDK (compile SDK 36).

```sh
./gradlew assembleDebug
```

The APK lands in `app/build/outputs/apk/debug/`. All keys in
`secrets.properties` and `keystore.properties` are optional; see
`secrets.properties.template`.

## Contributing

Bug reports and pull requests are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md).
Security issues please by email, see [SECURITY.md](SECURITY.md).

ReNotify is developed with the help of AI coding tools. Every change is
reviewed and tested before it ships.

## More apps by Fluxera

<a href="https://fluxera.us"><img src="docs/fluxera-apps.png" alt="Fluxera apps: Velum, Lumino, AppXpose and ReNotify" width="720"></a>

| App | What it does | Get it |
|---|---|---|
| **Velum** | Hide private photos on iPhone | [App Store](https://apps.apple.com/app/id6822656401) · [velum.fluxera.us](https://velum.fluxera.us) |
| **Lumino** | A cosmic pet game for iPhone | [App Store](https://apps.apple.com/app/id6818081961) · [lumino.fluxera.us](https://lumino.fluxera.us) |
| **AppXpose** | A privacy check for the apps on your phone | [App Store](https://apps.apple.com/app/id6832552962) · [Google Play](https://play.google.com/store/apps/details?id=com.appxpose.app) · [appxpose.app](https://appxpose.app) |

## License

The code is licensed under the GNU General Public License v3.0, see
[LICENSE](LICENSE). Copyright Fluxera LLC.

The app icon and the images in `docs/` and `fastlane/` (icon, banners, diagrams and screenshots) are
licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), Copyright Fluxera LLC.

These licenses do not cover the name ReNotify or its use as a brand. If you publish a modified
version, give it a different name, icon and application id.
