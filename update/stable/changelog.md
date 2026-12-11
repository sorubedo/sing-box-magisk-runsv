## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | stable |
| Module version | 1.14.9 |
| sing-box upstream | [v1.14.9](https://github.com/SagerNet/sing-box/releases/tag/v1.14.9) |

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
b2ad6f348bcd60206dfdd7cac48b10fd58d5b1813df062ede1b56cd5e09005ff  sing-box-runsv-1.14.9-nomount-arm64-v8a.zip
8ccbd12b7c0cf8c0a7651b039741d42ea8909af24b4a6f4babc368f158d689c8  sing-box-runsv-1.14.9-nomount-armeabi-v7a.zip
36ee8ae2886db35d02e921a6cf8db49cf83a99211c993f4a2ada940ff53d5e24  sing-box-runsv-1.14.9-nomount-x86_64.zip
1129fdaa27b2460e7508d26971383c8b5dbade6a13e73c698a919ce8df778ecd  sing-box-runsv-1.14.9-nomount-x86.zip
54b4b8e41e5100ee9db3deaec619d56d11e68015e26292dfc1ca5dfded9699ad  sing-box-runsv-1.14.9-mount-arm64-v8a.zip
9b8ed4741ebce7f475a2370a468e6a6baa9aa2c9fc7742f11c3c5db9a4e06c4f  sing-box-runsv-1.14.9-mount-armeabi-v7a.zip
4db763e1b30fa2eb99660ca4ace652063dc382e8d7cdf0362cd2e87e62f470b9  sing-box-runsv-1.14.9-mount-x86_64.zip
c3b84f93fbb15484b1a3df7ebcc02d38f38707a7753aa250bce0f324a3f5f6a0  sing-box-runsv-1.14.9-mount-x86.zip
```
