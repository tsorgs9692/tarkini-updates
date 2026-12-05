# tarkini-updates

Public Windows update releases for Tarkini. The private main source repository is not mirrored here; each published release includes an exact matching, public AGPL-3.0 source archive alongside its installer.

## Release assets

Each versioned release contains:

- `Tarkini-windows-x64-setup.exe` — signed Tauri updater package for Windows x64.
- `Tarkini-windows-x64-setup.exe.sig` — signature used by Tarkini's updater to verify the package.
- `latest.json` — signed update metadata.
- `Tarkini-source-vX.Y.Z.zip` — the complete tracked source archived from the exact source commit used for that release, under AGPL-3.0.

The source ZIP is available next to the installer so users can identify the corresponding code for their version. The `updates` branch contains only `latest.json`, which Tarkini reads for in-app update checks.

The Tauri package signature verifies update integrity. It is not a Windows Authenticode publisher signature or a malware verdict.
