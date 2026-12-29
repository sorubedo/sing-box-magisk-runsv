## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | stable |
| Module version | 1.14.12 |
| sing-box upstream | [v1.14.12](https://github.com/SagerNet/sing-box/releases/tag/v1.14.12) |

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
996b836396010870c011ddc3eb280849ae1c09e325a4a1d40cf8db3d1b102362  sing-box-runsv-1.14.12-nomount-arm64-v8a.zip
b628cf003504e505c1224b86f7441c2f8263527e4b00300df23ec8ae6c6bc0ab  sing-box-runsv-1.14.12-nomount-armeabi-v7a.zip
e9b6f431425399c18b16000a497f21ae7f8b1e7e3fecb343299a85c7d9f02cf1  sing-box-runsv-1.14.12-nomount-x86_64.zip
32ee6a40caef13441b5bd6ec0cd99b9d67e8ad48e01b58167f17a99679c38103  sing-box-runsv-1.14.12-nomount-x86.zip
ae3e6685e178fb3a6ee790e8060cbbc17ebdf6dd46c7a7c17575e83071d6502c  sing-box-runsv-1.14.12-mount-arm64-v8a.zip
7178a9c7eeae2b0c681f446f845d714c7b401c791f88ecb2f2bc930e7167f8cb  sing-box-runsv-1.14.12-mount-armeabi-v7a.zip
024afd7ab15fe60fb37b295465da53d30c9a9ff23bb51efcce690db569d40e8d  sing-box-runsv-1.14.12-mount-x86_64.zip
1f78c200557be4cf136b7a40193420b16990f0655e702571fce0b01761cad1ad  sing-box-runsv-1.14.12-mount-x86.zip
```
