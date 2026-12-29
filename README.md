<h1 align="center">LAN Courier</h1>

<p align="center">
  <img src="assets/icon/pim_icon.png" width="96" alt="LAN Courier logo" />
</p>

<p align="center">Your devices, talking directly: serverless file, text, note, and task exchange over local Wi-Fi.</p>

<p align="center">
  <a href="https://github.com/yasanchibane/lan-courier"><img src="https://img.shields.io/github/stars/yasanchibane/lan-courier?style=social" alt="GitHub stars" /></a>
  <img src="https://img.shields.io/github/last-commit/yasanchibane/lan-courier" alt="Last commit" />
  <img src="https://img.shields.io/github/issues/yasanchibane/lan-courier" alt="Open issues" />
  <img src="https://img.shields.io/github/languages/top/yasanchibane/lan-courier" alt="Top language" />
</p>

---

## Table of contents

- [What it does](#what-it-does)
- [Features](#features)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Project structure](#project-structure)
- [Development](#development)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

LAN Courier turns the devices you already own into a small private network. Open
it on a PC and an Android phone while both are on the same Wi-Fi, and they find
each other automatically. There are no pairing codes, no sign-up, and no
third-party server in the middle.

Once devices see each other you can:

- send files from one device to another,
- chat with each device you discover,
- share workspaces with other devices and keep their notes, tasks, and folders in sync,
- keep everything stored locally on each device.

The project is a mirror of [deadseti/pim](#provenance-and-credits), and its
README describes the same design: if two devices are on the same network, they
should be able to talk without a cloud round-trip.

## Features

- **Automatic discovery.** Each device announces itself on the local network and maintains a live list of online peers. No configuration is needed.
- **Direct messaging.** A simple chat screen for each discovered device.
- **Workspaces.** Shared spaces that other devices can be invited into. Membership, folders, and content are kept in sync across the space.
- **Verified file transfer.** Files are streamed in chunks with a running SHA-256 hash and checked on arrival. Each transfer shows live progress.
- **Folders.** Nested folders inside a workspace, viewable as a list or a grid.
- **Notes.** A full-screen editor, with list and sticky-note grid views.
- **Tasks.** Tasks have categories, descriptions, and a status. They can be shown as a list or as a drag-and-drop Kanban board.
- **Statistics.** A visual breakdown of what a workspace contains.
- **Built-in previews.** Images, video, and audio open inside the app.
- **Desktop conveniences.** Drag files in from Explorer, paste with Ctrl+V, and use custom window chrome.
- **Localization and themes.** English and Ukrainian, with light, dark, and system themes.
- **Persistence.** Data is stored locally in SQLite and survives restarts.

| Platform | Status in the upstream README              |
|----------|--------------------------------------------|
| Windows  | Supported (run `PIM.exe`-style build)      |
| Android  | Supported (Android 6.0 and later per upstream) |

## How it works

There is no central server. Every device acts as both a client and a server. The
application is written in plain Dart, so Windows and Android share the same
networking code.

1. **Discovery.** Each device broadcasts a small UDP packet every couple of seconds. The packet contains its id, name, platform, and TCP port. Listening devices keep a roster of peers.
2. **Transport.** When you send something, the app opens a persistent TCP connection to the target and reuses it. A short `hello` handshake maps each socket to a logical device id.
3. **Framing.** Every message is length-prefixed (a 4-byte big-endian length followed by the payload). File chunks and control messages share this framing and carry a one-byte kind tag.

| Port  | Protocol | Purpose                                                      |
|-------|----------|--------------------------------------------------------------|
| 47820 | UDP      | Discovery broadcast and listen                               |
| 47821 | TCP      | Peer connections (an OS-assigned port is used if it is busy) |

> On Windows, the first launch shows a Firewall prompt. Allow access on private
> networks so other devices can reach this one.

## Quick start

You need the Flutter SDK installed and working on your machine.

```bash
git clone https://github.com/yasanchibane/lan-courier.git
cd lan-courier
flutter pub get
flutter gen-l10n    # generates the localization sources
```

To run the app, pick a target:

```bash
# Windows
flutter run -d windows

# Android (phone on the same Wi-Fi as the PC)
flutter run -d <android-device-id>
```

To see it work, you need two devices on the same Wi-Fi network. This can be a
PC and an Android phone, or two PCs. Each device appears as a card on the other.

## Usage

1. Start LAN Courier on both devices while they share a network.
2. Wait for each device to appear on the home screen. Discovery is automatic.
3. Open a device to start a chat, or use the send action to transfer a file.
4. Create a workspace and invite another device to share its folders, notes, and tasks.
5. Open a note or task board from inside a workspace to edit it. Changes sync across members of that workspace.

### Building release artifacts

```bash
flutter build windows     # output: build/windows/x64/runner/Release
flutter build apk         # output: build/app/outputs/flutter-apk/app-release.apk
```

### Dependencies

The app is built with Flutter and Dart. It uses `provider` for state management,
`sqlite3` for storage, `media_kit` for media playback, `window_manager` for the
desktop window, and `desktop_drop` with `pasteboard` for drag-and-drop and paste.
Discovery, transport, and framing are implemented in pure Dart without networking
plugins.

## Project structure

```
lib/
  main.dart                 App entry: identity, network, providers, run
  app.dart                  MaterialApp, Material 3 theme, EN/UK localization
  core/                     Platform helpers and wire protocol (framing, messages)
  models/                   Devices, workspaces, folders, files, notes, tasks
  services/                 Discovery, transport, network facade, workspace and
                            file-transfer managers, SQLite database, identity
  state/                    App controller (single UI source of truth)
  ui/                       Screens and widgets (home, workspace, chat, editors)
  l10n/                     English and Ukrainian translations
android/                    Android host project (Gradle, manifests, icons)
windows/                    Windows host project (CMake, runner)
assets/icon/                Application icon files
test/                       Widget tests
```

<details>
<summary>Full list of top-level files</summary>

- `pubspec.yaml` and `pubspec.lock`: Dart dependencies
- `analysis_options.yaml`: Dart analyzer configuration
- `l10n.yaml`: localization generator configuration
- `apps.png`, `assets/pc.png`: screenshots and imagery
- `Pim.svg`: vector logo
- `LICENSE`: MIT license text
- `.metadata`: Flutter project metadata

</details>

## Development

```bash
flutter pub get
flutter gen-l10n     # regenerate localization sources after editing lib/l10n/*.arb
flutter analyze      # static analysis using analysis_options.yaml
flutter test         # runs test/widget_test.dart
```

Edit the `.arb` files in `lib/l10n/` to change translations, then run
`flutter gen-l10n` to regenerate `app_localizations*.dart`.

## Roadmap

The upstream project lists these planned items:

- Device pairing, trust, and end-to-end encryption
- A background service on Android so transfers continue in the background
- A content-addressed cache and de-duplication

## Contributing

Contributions are welcome. To propose a change:

```bash
git clone https://github.com/yasanchibane/lan-courier.git
cd lan-courier
git checkout -b my-change
flutter pub get
flutter analyze
flutter test
# make your changes, then:
git commit -am "Describe your change"
git push origin my-change
```

Open a pull request against `yasanchibane/lan-courier` with a short description
of what changed and how you tested it. Run `flutter analyze` and `flutter test`
before submitting.

## License

Released under the MIT License. See [LICENSE](LICENSE) for the full text.

## Provenance and credits

LAN Courier is a mirror of **[deadseti/pim](https://github.com/deadseti/pim)**,
which is the original project. The application design, source code, and
documentation in this repository derive from that project. Credit for the
original work goes to its author.

The commit history in this repository has been re-authored under the
`yasanchibane` owner. The upstream history is not carried over. Please refer to
the upstream repository for its original development history.

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/yasanchibane/lan-courier"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/yasanchibane/lan-courier/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/yasanchibane/lan-courier/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="yasanchibane/lan-courier star, fork and clone history" src="https://opensourceads.com/api/widget/yasanchibane/lan-courier/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/yasanchibane/lan-courier"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/yasanchibane/lan-courier/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/yasanchibane/lan-courier/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="yasanchibane/lan-courier sponsor" src="https://opensourceads.com/api/widget/yasanchibane/lan-courier/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/yasanchibane/lan-courier/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/yasanchibane/lan-courier/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/yasanchibane/lan-courier/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
