<h1 align="center">
  <img src="data/icons/hicolor/scalable/apps/io.github.mstuttgart.Gibi.svg" alt="" width="128"><br>
  Gibi
</h1>

Gibi is a distraction-free comic reader for Linux. Read one page at a time,
fit it to your window or switch to fullscreen.

![A comic page in Gibi](.github/screenshot-01.png)

## Supported comics

Open local

- **CBZ** (ZIP)
- **CBT** (uncompressed TAR)
- **CBR** (RAR3 or RAR5)
- **CB7** (7-Zip) 

files containing JPEG, PNG or WebP pages. Encrypted
comics and solid RAR or 7-Zip archives are unsupported. See the
[reading guide](docs/FEATURES.md) for shortcuts and filename limitations.

## Installation

### Flatpak (recommended)

For x86_64 Linux, [install Flatpak](https://flatpak.org/setup/) and download
the prebuilt `.flatpak` bundle from the
[latest Gibi release](https://github.com/mstuttgart/gibi/releases/latest).

Open a terminal in the download folder. To let Flatpak install the GNOME 51
runtime if needed, add Flathub for your user account.

```sh
flatpak remote-add --user --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

Install Gibi using the filename you downloaded. Accept the prompt to install
the runtime if it appears.

```sh
flatpak install --user ./Gibi-5.0.0-x86_64.flatpak
```

If Flatpak reports a missing runtime, run the following command and retry
the bundle installation.

```sh
flatpak install --user flathub org.gnome.Platform//51
```

Launch Gibi from the application menu or run the following command.

```sh
flatpak run io.github.mstuttgart.Gibi
```

To update Gibi, download the newer bundle and repeat the bundle installation
command with the new filename.

### From source

You can [build a local Flatpak](CONTRIBUTING.md#flatpak-development-builds) or
[run from source](CONTRIBUTING.md#native-development).

### Migrating from Pynocchio

Gibi 5.0.0 succeeds Pynocchio.
Gibi installs separately and does not import old settings or bookmarks.
See [NEWS](NEWS) for migration details and
[previous releases](https://github.com/mstuttgart/gibi/releases) for Pynocchio.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to build, test or translate Gibi.

## License and credits

Copyright (C) 2014-2025 by Michell Stuttgart

Gibi is licensed under the [GNU GPL version 3 only](LICENSE).
See About Gibi for contributor credits.

The first two AppStream screenshots show pages from
[Pepper&Carrot, episode 17](https://www.peppercarrot.com/en/webcomic/ep17_A-Fresh-Start.html)
by David Revoy (English translation by Alex Gryson), scaled to fit the window.
The comic is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
