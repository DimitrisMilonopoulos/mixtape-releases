# mixtape

A desktop music player for people who collect albums. It runs on Linux, Windows and macOS (Apple Silicon), uses Spotify for the catalog, and plays through Spotify Soloist.

![The listening room: a turntable playing Lost Weekend, with the album's songs beside it](docs/images/listening-room.png)

- **Collection:** your albums, with an A–Z rail, a record crate, shelves you arrange yourself, and hand-labelled mixtapes.
- **Listening:** a turntable. Drop the needle anywhere on the record to jump to that track and time.

> [!WARNING]
> mixtape is an unofficial app and is not affiliated with or endorsed by Spotify. It signs in the way librespot does and uses undocumented Spotify endpoints, so it may break without notice and its use may be against Spotify's terms. Use it at your own risk.

## Download

Get the installer for your system from the [latest release](../../releases/latest):

| System | File |
|---|---|
| Linux (Debian, Ubuntu) | `.deb` |
| Linux (Arch) | `PKGBUILD` |
| Linux (any) | `.AppImage` |
| Windows | `-setup.exe` |
| macOS (Apple Silicon) | `.dmg` |

## What you need

- **Spotify Premium.**
- **Your own Soloist key.** Spotify asks every listener to make their own, so mixtape can't come with one. On first run mixtape walks you through it: open [developer.spotify.com/dashboard/soloist](https://developer.spotify.com/dashboard/soloist), log in with your Premium account, accept the terms if asked, generate a key and paste it into mixtape.
- **A Spotify app on the same network**, to pick the "mixtape" device once. It's found over mDNS, so a firewall that blocks mDNS hides it until you allow it.

mixtape downloads Soloist from Spotify the first time it plays. Spotify makes no Soloist for Intel Macs, so there the app works for albums, shelves and tapes but can't play.

## Bugs and ideas

Open an [issue](../../issues). A screenshot and your system (Linux distribution, Windows or macOS version) help a lot.

## Licence

mixtape is free for personal and non-profit use, under the [PolyForm Noncommercial License 1.0.0](LICENSE). Selling it, or using it in a commercial product or service, isn't allowed.

The source isn't public yet. mixtape is built on open-source libraries; their licences come with every installer, in its `licenses` folder.
