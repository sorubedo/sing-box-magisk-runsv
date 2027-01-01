## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | stable |
| Module version | 1.14.13 |
| sing-box upstream | [v1.14.13](https://github.com/SagerNet/sing-box/releases/tag/v1.14.13) |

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
392622f0e77abe2682924e3152a3912ffa0f935d3a9006a2452ab65603ae153b  sing-box-runsv-1.14.13-nomount-arm64-v8a.zip
7f81187024e300af29f2a0eee349d9437f7591f266c00b2ce99da7a4646659e4  sing-box-runsv-1.14.13-nomount-armeabi-v7a.zip
4a84d097ebf57f07e882c63d09e3d1b473e35409dd1963fdad9547146fd21e5c  sing-box-runsv-1.14.13-nomount-x86_64.zip
d67688a3897774532559d3606795d73b5d3a510593efcfa1c4be6bcf465d3783  sing-box-runsv-1.14.13-nomount-x86.zip
ab2c308d7d11ad03b64c3404b98d7be6ad5fc5b59b4d1ac1d5baef4aafa962c3  sing-box-runsv-1.14.13-mount-arm64-v8a.zip
bf9f83689b9478d325ddbc266e3b7c6dc5cb05a598d6b376c9a92235640c47d2  sing-box-runsv-1.14.13-mount-armeabi-v7a.zip
cccbb799bd0053dad2f24d485e8b0dc89fa614b0fdf4ed22600264118e209d26  sing-box-runsv-1.14.13-mount-x86_64.zip
57a5c3726ff00d5028c279a14ed71d7f3b7184bf7a318b940af2a680609c4d75  sing-box-runsv-1.14.13-mount-x86.zip
```
