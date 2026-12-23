# Aegisub for Linux Mint 22 and Ubuntu 24.04

Unofficial amd64 package built from [TypesettingTools/Aegisub 3.5.1](https://github.com/TypesettingTools/Aegisub/tree/088ca6caa878209e279871f8897273f49342372b) on a GitHub-hosted Ubuntu 24.04 runner. Linux Mint 22.3 Zena uses the same Noble base.

## Install

1. Open [Releases](https://github.com/komenome/Aegisub-Linux-Build/releases/latest) and download the file ending in `.deb` under **Assets**.
2. Double-click the file and select **Install Package**. Review the package changes before confirming. The package includes translations and replaces the separate `aegisub-l10n` package.
3. Launch Aegisub from the application menu.

For terminal installation, download both the package and `SHA256SUMS` to the same folder. In that folder run

```sh
sha256sum -c SHA256SUMS
sudo apt install ./aegisub_3.5.1-1~noble1_amd64.deb
```

Proceed only if the checksum reports OK. APT resolves runtime dependencies. To uninstall, run `sudo apt remove aegisub`. Check Releases manually for updates.

## Build and verification

[GitHub Actions](https://github.com/komenome/Aegisub-Linux-Build/actions) compiles the pinned source with Meson and Ninja, enables FFMS2, PulseAudio and ALSA, derives package dependencies with dpkg-shlibdeps, then installs the package and checks for an Aegisub window under Xvfb. This smoke test does not exercise media playback or subtitle editing. The publication job runs only after the package job succeeds.

See the [workflow](.github/workflows/build.yml) and [upstream license](https://github.com/TypesettingTools/Aegisub/blob/v3.5.1/LICENCE).
