# webmixer-releases

Public release artifacts for [webmixer](https://github.com/4nzuTek/webmixer) (Tauri Updater binary distribution).

The source code is hosted in the **private** repository [`4nzuTek/webmixer`](https://github.com/4nzuTek/webmixer). This repo only holds the built binaries and the `latest.json` manifest used by the in-app updater.

## Releases

See the [Releases](https://github.com/4nzuTek/webmixer-releases/releases) tab. Each release contains:

- `webmixer_<version>_x64-setup.exe` — NSIS installer
- `webmixer_<version>_x64-setup.exe.sig` — Tauri minisign signature
- `webmixer_<version>_x64_en-US.msi` — MSI installer
- `latest.json` — manifest read by the in-app updater
