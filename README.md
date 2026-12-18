# Notchlog downloads

Notchlog is a frictionless career journal, a "brag doc" you actually keep. Log a win in seconds from a hotkey, your terminal, Slack or Discord, and read it back when it is review or CV time.

This repository only hosts **release builds** of the Notchlog desktop app and command-line tool. The product itself lives at **[notchlog.com](https://notchlog.com)**.

## Download

Always the newest release:

| Platform | Desktop app | CLI |
| --- | --- | --- |
| macOS | [notchlog-desktop-macos.dmg](https://github.com/goodnewsj62/notchlog-releases/releases/latest/download/notchlog-desktop-macos.dmg) | install script (below) |
| Windows | [notchlog-desktop-windows-setup.exe](https://github.com/goodnewsj62/notchlog-releases/releases/latest/download/notchlog-desktop-windows-setup.exe) | [notchlog-windows-amd64.zip](https://github.com/goodnewsj62/notchlog-releases/releases/latest/download/notchlog-windows-amd64.zip) |
| Linux | [notchlog-desktop-linux.AppImage](https://github.com/goodnewsj62/notchlog-releases/releases/latest/download/notchlog-desktop-linux.AppImage) | install script (below) |

Older versions and pre-releases are on the [Releases](https://github.com/goodnewsj62/notchlog-releases/releases) page.

## Desktop app

A tray app. Press the global hotkey from anywhere, type the entry, and it lands on your timeline.

| | Hotkey |
| --- | --- |
| macOS | `⌘ ⇧ N` |
| Windows and Linux | `Ctrl ⇧ N` |

Closing the window hides it to the tray. Use the tray icon to capture or reopen the full app. Sign in with your browser the first time; the app stores the session in your system keychain.

### First launch (the builds are not code-signed yet)

Your system shows a warning once. This is expected.

- **macOS:** Control-click the app, choose **Open**, then confirm. You can also allow it under System Settings, Privacy & Security.
- **Windows:** if SmartScreen says Windows protected your PC, choose **More info**, then **Run anyway**.
- **Linux:** make the AppImage executable, then run it:

  ```sh
  chmod +x notchlog-desktop-linux.AppImage
  ./notchlog-desktop-linux.AppImage
  ```

## Command-line tool

### macOS and Linux

```sh
curl -fsSL https://github.com/goodnewsj62/notchlog-releases/releases/latest/download/install.sh | bash
```

The script detects your OS and CPU, verifies the download against its SHA-256 checksum, and installs to `~/.local/bin`. Make sure that folder is on your `PATH`.

| Variable | Default | Purpose |
| --- | --- | --- |
| `NOTCHLOG_VERSION` | `latest` | Install a specific version, for example `0.1.0` |
| `NOTCHLOG_INSTALL_DIR` | `~/.local/bin` | Where to put the binary |

### Windows

Download [notchlog-windows-amd64.zip](https://github.com/goodnewsj62/notchlog-releases/releases/latest/download/notchlog-windows-amd64.zip), unzip it, and put `notchlog.exe` in a folder on your `PATH`.

### Debian and Ubuntu

Each release also has a `.deb` for amd64 and arm64. Download it from the [Releases](https://github.com/goodnewsj62/notchlog-releases/releases) page and install it:

```sh
sudo dpkg -i notchlog_<version>_linux_amd64.deb
```

### Use it

```sh
notchlog login                                   # opens your browser once
notchlog win "Cut onboarding to five steps"      # also: note, idea, lesson
notchlog lesson "Interviews need warmer intros" --tag review
notchlog list --week --type win                  # read it back
notchlog --help
```

## Verify a download

Every release includes `notchlog_<version>_SHA256SUMS` for the CLI archives and packages:

```sh
shasum -a 256 -c notchlog_<version>_SHA256SUMS --ignore-missing
```

## Questions and problems

Visit [notchlog.com](https://notchlog.com). Please do not open issues here; this repository is automatically populated by the release pipeline and is not monitored.
