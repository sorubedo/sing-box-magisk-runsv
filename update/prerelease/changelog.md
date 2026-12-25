## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | prerelease |
| Module version | 1.15.0-beta.6 |
| sing-box upstream | [v1.15.0-beta.6](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-beta.6) |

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
16e862fe49af71d45d7f3e7a3be4197f14a35479729d71c1de9af0330f391d7f  sing-box-runsv-1.15.0-beta.6-nomount-arm64-v8a.zip
a7102dc7bf87279cf051e620aa6b2ca6e2cef8320c34586265eafb357201886d  sing-box-runsv-1.15.0-beta.6-nomount-armeabi-v7a.zip
5dacd3e649f6d9f13e005da5c1feb8adcf5f3006e6d395a5ab3399dbdf61b297  sing-box-runsv-1.15.0-beta.6-nomount-x86_64.zip
938ee0e78f8243f8a0caffc0209c7bd9dc5461b902c1b8af605b202a0943d58f  sing-box-runsv-1.15.0-beta.6-nomount-x86.zip
bf3f81628d27986550ad3757129e29762e44fad1fe566293add4ad22bdb3c542  sing-box-runsv-1.15.0-beta.6-mount-arm64-v8a.zip
7f15bfb069fda56732db2f6275d2e2d2377bb560e1e506c7be2426970013691e  sing-box-runsv-1.15.0-beta.6-mount-armeabi-v7a.zip
dd4486d6514dcbccd846ca2f7b916c20f88d12f1e5c730d5c198beda05f7c068  sing-box-runsv-1.15.0-beta.6-mount-x86_64.zip
0c16cebc8025eef5f8c08fba8ce523f82b6956a3ac902dc2a76445a38761f236  sing-box-runsv-1.15.0-beta.6-mount-x86.zip
```
