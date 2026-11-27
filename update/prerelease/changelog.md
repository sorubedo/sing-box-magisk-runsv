## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | prerelease |
| Module version | 1.15.0-alpha.14 |
| sing-box upstream | [v1.15.0-alpha.14](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-alpha.14) |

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
3995b38ed968811241351e36d483fe39bf9dcb50220a7ec643d89c5bdd5cac8b  sing-box-runsv-1.15.0-alpha.14-nomount-arm64-v8a.zip
844dc6d947e1192a0af3f367f09dbb63352e35dfc2c9d50c7c783ad69d2ef111  sing-box-runsv-1.15.0-alpha.14-nomount-armeabi-v7a.zip
4cc016e8735bf73bbff06590c42711bdd3fdc515c66b471b5e15d50fd51c6acd  sing-box-runsv-1.15.0-alpha.14-nomount-x86_64.zip
a9c04879388ed515c1fd5f2a416b5ce52ed5da01f79f3eb0bb28b4d55205d659  sing-box-runsv-1.15.0-alpha.14-nomount-x86.zip
a1f831af6e04e135451ff36ed93dc17b6e69188a2d1c29d4e2459d618ec02388  sing-box-runsv-1.15.0-alpha.14-mount-arm64-v8a.zip
e16cea2dfa07dbc768795cbe54012efee7d729b9efdc3ab3b2c322b03d1e9427  sing-box-runsv-1.15.0-alpha.14-mount-armeabi-v7a.zip
0b9e8b2b95ec70437d9008c936f351fe6c39c2c720b7f993e025da3f9b680e36  sing-box-runsv-1.15.0-alpha.14-mount-x86_64.zip
d9212d36213f965ad80c9c1e20da1b1f0d537724ff53d216cecaacbcba7085f6  sing-box-runsv-1.15.0-alpha.14-mount-x86.zip
```
