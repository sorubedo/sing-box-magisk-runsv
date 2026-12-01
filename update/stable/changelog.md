## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | stable |
| Module version | 1.14.7 |
| sing-box upstream | [v1.14.7](https://github.com/SagerNet/sing-box/releases/tag/v1.14.7) |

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
7e0a6db1851d99b7cf551a7da065e192287743856d9efd42c6d6139fa899816c  sing-box-runsv-1.14.7-nomount-arm64-v8a.zip
809ef847b9523ff5c3408eb468bca3aa6bcc5bdb3998a3f8ea6b5a22874bc4a5  sing-box-runsv-1.14.7-nomount-armeabi-v7a.zip
94d5c93cad10f843999645f0359e2ba6f5d9a41b8d0b7a205cd14dccda466401  sing-box-runsv-1.14.7-nomount-x86_64.zip
573c3652dda16d9855831c31172263d6fa937dba8bd8835b21076b6fb9c72ad2  sing-box-runsv-1.14.7-nomount-x86.zip
a14def37d43e16310401f31e8341c86a4ef6abdfdf0c93a7b7aaf1b502e9f5a1  sing-box-runsv-1.14.7-mount-arm64-v8a.zip
a32710e77aa28d22cedee6f293cdfa76b5a29153ec84823253dce73b00434397  sing-box-runsv-1.14.7-mount-armeabi-v7a.zip
160366256bf70ac541e9d0120fd0158ff20467c0ec62ea234e428d90ed6cc95b  sing-box-runsv-1.14.7-mount-x86_64.zip
4e19ada91030f062565c7ed70390c3091abbfbcb67d9bf8aa8382a3fbf2d1b4a  sing-box-runsv-1.14.7-mount-x86.zip
```
