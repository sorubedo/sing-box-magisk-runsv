## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | stable |
| Module version | 1.14.10 |
| sing-box upstream | [v1.14.10](https://github.com/SagerNet/sing-box/releases/tag/v1.14.10) |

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
ed20d07e61872ba085187352e8c23be866c4e417ad5c1ee760d87fb2f6988de9  sing-box-runsv-1.14.10-nomount-arm64-v8a.zip
a19287af4b0aed306fcb5a2d3c79bda91d32c2f8f20fc3642212669c26d24b64  sing-box-runsv-1.14.10-nomount-armeabi-v7a.zip
e455f630812f8827a20827ae5143387e6e245fd7dc3d2a25b6dce7f5a16d2ad2  sing-box-runsv-1.14.10-nomount-x86_64.zip
f0420c9c6d8622fcdc13b35eb0529bc6e7ef11d7711ef5b4f05dd66a40d0a61c  sing-box-runsv-1.14.10-nomount-x86.zip
b8e3b037b8d42bd24a0810f0aff88a60ddbd0f09c060637c29eee3864bc3b51d  sing-box-runsv-1.14.10-mount-arm64-v8a.zip
063bbb0864a054bff4278ac45cbb185ac7ede19b12cffc856b41071feea2d8aa  sing-box-runsv-1.14.10-mount-armeabi-v7a.zip
fbcc60a92656dfc2600003b7ef8617a75cbb741485f9d4c4fcbb559ca430bde6  sing-box-runsv-1.14.10-mount-x86_64.zip
d922bf6a883e05a1db14c472c2e47ebbe9988fbb04d94fe71de62dbcb420cac9  sing-box-runsv-1.14.10-mount-x86.zip
```
