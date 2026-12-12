## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | prerelease |
| Module version | 1.15.0-beta.1 |
| sing-box upstream | [v1.15.0-beta.1](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-beta.1) |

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
8317919284cc6757cdfc36d57c750fb90e3f67a5ed158f4cab1753266ef6949c  sing-box-runsv-1.15.0-beta.1-nomount-arm64-v8a.zip
fa087b7ab4919e41405246d2227d907b1831e00f0216c2002fcd0fbc5c6a647c  sing-box-runsv-1.15.0-beta.1-nomount-armeabi-v7a.zip
ad4523858705d80e5d993e0a4c861d265be2adff872443d35621ecf0a9fcbfb4  sing-box-runsv-1.15.0-beta.1-nomount-x86_64.zip
40ef710a4d6674e05306b95b1163fdfe568edce99c69f18839904d02ebc22afc  sing-box-runsv-1.15.0-beta.1-nomount-x86.zip
30f11e28d6b75ded7d11741085fbe8fe1ad4f06f823354d7d81e1ac9af1af4b9  sing-box-runsv-1.15.0-beta.1-mount-arm64-v8a.zip
ceee963465dea5a090fa91e07158a4578adb03748511eb8484162c984289e41e  sing-box-runsv-1.15.0-beta.1-mount-armeabi-v7a.zip
ede05091b5a83d277c0f47f8145fe7b7f6785305fc1fe0ff7b6d1491d882526f  sing-box-runsv-1.15.0-beta.1-mount-x86_64.zip
16f47580edc9168a534e4bfbf89136f7d9f051b0afc31a96956d15c7139c500a  sing-box-runsv-1.15.0-beta.1-mount-x86.zip
```
