# DecisionBox desktop releases

Installers and update feeds for the DecisionBox desktop apps.
This repository holds release files only; the app's source is developed privately.

Download the latest version from **[decisionbox.io/download](https://decisionbox.io/download)**
or from this repository's [Releases](https://github.com/decisionbox-io/decisionbox-app-releases/releases).

| Platform | File | Notes |
|---|---|---|
| macOS 11+ (Apple silicon and Intel) | `DecisionBox-<version>.dmg` | Signed with Developer ID and notarized by Apple |
| Windows 10/11 (x64) | `DecisionBox-<version>-setup.exe` | Signed installer |

The apps also ship on the [App Store](https://apps.apple.com/app/id6843342708) and Google Play.

## Updates

Installed desktop apps check the feeds in [`appcast/`](appcast/) and update themselves.
Every update is signed; the apps refuse an update whose signature does not match.

## Questions

business@decisionbox.io
