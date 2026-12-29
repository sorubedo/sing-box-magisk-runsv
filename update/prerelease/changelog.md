## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | prerelease |
| Module version | 1.15.0-beta.7 |
| sing-box upstream | [v1.15.0-beta.7](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-beta.7) |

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
fcf13065a5b784c3b5b96879ffb4e901f234c1981d0ef207a3ba39094a7f4539  sing-box-runsv-1.15.0-beta.7-nomount-arm64-v8a.zip
f429567ef90c6f7bdcc26cc596583849d20fc24810483e987874ee207d787213  sing-box-runsv-1.15.0-beta.7-nomount-armeabi-v7a.zip
97e00cfb48ece2d4e96ed61d7f1f2e7e0077ad2b531b423c8807d7013ba268fe  sing-box-runsv-1.15.0-beta.7-nomount-x86_64.zip
9d1e0ad327af0a233bc08d52706540484f707aa4e0896a5ecbf799c31a966c24  sing-box-runsv-1.15.0-beta.7-nomount-x86.zip
6f319bf43a4834ed9f73f865b116410050dd2db54d44ea32105978b3c6a620d5  sing-box-runsv-1.15.0-beta.7-mount-arm64-v8a.zip
76e550424e6d70aa605e3a7e250b622bca94ae359fdef9bbc36843ee2b9ccfce  sing-box-runsv-1.15.0-beta.7-mount-armeabi-v7a.zip
182da5ec4e96f42faff4a9023b165532aa7c2f798626fda399ce4205d82abfec  sing-box-runsv-1.15.0-beta.7-mount-x86_64.zip
f382d489d14991fc99b20db11381688b34b6e4fd938139f77f90a255dc8e4a13  sing-box-runsv-1.15.0-beta.7-mount-x86.zip
```
