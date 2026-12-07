## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | prerelease |
| Module version | 1.15.0-alpha.17 |
| sing-box upstream | [v1.15.0-alpha.17](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-alpha.17) |

The module version and versionCode are derived from the upstream sing-box release.

## Variants

| Variant | Core binary location | Update note |
| --- | --- | --- |
| nomount | service folder (`/data/adb/runsvdir/service/sing-box/bin/sing-box`) | `sv restart` reloads the binary |
| mount | module `system/bin/sing-box` mounted at `/system/bin/sing-box` | reboot to mount the new binary |

Use `mount` if you want to run the core as a normal user with `chpst`;
`/data/adb` is not readable by normal users, only `/system/bin` is.

## ABI packages

| Asset suffix | Android / Magisk architecture |
| --- | --- |
| arm64-v8a | arm64 |
| armeabi-v7a | arm |
| x86_64 | x64 |
| x86 | x86 |

Each ZIP is one variant + one ABI only (assets are named `...-<variant>-<abi>.zip`). Download the asset matching the target device and the variant you want.

Requires [runsvdir-magisk](https://github.com/sorubedo/runsvdir-magisk) to be installed and rebooted first.

## SHA-256

```text
deedba38f5e5585b703c642f9c2e6ce69fa2b7ed8bd0937dadff76aa47c9980b  sing-box-runsv-1.15.0-alpha.17-nomount-arm64-v8a.zip
796506cb89737ee5f707e49d9e197578a9f4e11f6c20627f9708836902090246  sing-box-runsv-1.15.0-alpha.17-nomount-armeabi-v7a.zip
22ec143bb72011be4def8b33e366f9a8906887e1f759e78fbbc947fa7bf4d7a4  sing-box-runsv-1.15.0-alpha.17-nomount-x86_64.zip
5376e4144e9b2815be5206554e8d3441d36bece354e333c5c3e87dca686d715b  sing-box-runsv-1.15.0-alpha.17-nomount-x86.zip
e1620888905f18f82132a3a2ae679334d8f3fb1237bfd8a5e427d32ddb9b38da  sing-box-runsv-1.15.0-alpha.17-mount-arm64-v8a.zip
0556a467d94471a295d81577e4378a49db784aaffa8205c70aecce92568a43a1  sing-box-runsv-1.15.0-alpha.17-mount-armeabi-v7a.zip
8b483a6e9c41e2ae586822c49e537d5dd5132b1ecc9f602a9599795c3ca9d4a8  sing-box-runsv-1.15.0-alpha.17-mount-x86_64.zip
beff22996ced2bec11e18ba8c2555dbcb61be7959baae2427884511e37b8d62a  sing-box-runsv-1.15.0-alpha.17-mount-x86.zip
```
