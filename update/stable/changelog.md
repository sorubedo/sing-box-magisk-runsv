## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | stable |
| Module version | 1.14.11 |
| sing-box upstream | [v1.14.11](https://github.com/SagerNet/sing-box/releases/tag/v1.14.11) |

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
9baa8bd50cd15a6ee403b6260d4a613e732d17b0ebbdec8cf26c8c2e0098f320  sing-box-runsv-1.14.11-nomount-arm64-v8a.zip
c21f8260a1d3835471d245cdfecae9cab31e2a6b8752f8430f658421f2516b84  sing-box-runsv-1.14.11-nomount-armeabi-v7a.zip
fb28d28f883cc0f0917ff4b02f1041b1ad568dfa608221437c175bab4d029ba0  sing-box-runsv-1.14.11-nomount-x86_64.zip
c865df543cba2df385bcf977dbb6496fdefa66534bb4d0244f4e5ef3f88c3116  sing-box-runsv-1.14.11-nomount-x86.zip
17c715a01d1e5d751a48edeece1bbd9621d78eae3de5a86c184cd12aa4912e78  sing-box-runsv-1.14.11-mount-arm64-v8a.zip
1f48d8d3ad8d88b0fcd7b7d0cf07f2b56213b9edcc42d61c270c374388bdd62a  sing-box-runsv-1.14.11-mount-armeabi-v7a.zip
3d4c7f0a2cff6fddb656c880aec93d115760acffd80f24351c5784b6224d3d6a  sing-box-runsv-1.14.11-mount-x86_64.zip
915c00209797ba1f2bc2ba0c23f0406aa50974325b0631a20289acb1f52aff76  sing-box-runsv-1.14.11-mount-x86.zip
```
