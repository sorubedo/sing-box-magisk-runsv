## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | stable |
| Module version | 1.14.6 |
| sing-box upstream | [v1.14.6](https://github.com/SagerNet/sing-box/releases/tag/v1.14.6) |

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
0c52c9b703dfdcb199dd04d7553f8cdb0560a8b742de4955e147115c449f25e7  sing-box-runsv-1.14.6-nomount-arm64-v8a.zip
6b3f79bbc8d05e8c38a4e30a9040c92435a9bef71d37a4d916f383669b71e130  sing-box-runsv-1.14.6-nomount-armeabi-v7a.zip
f54fb71deac04e3889b3dc1c25e08b0000e8a71f21ac3e17032e1661659b25bc  sing-box-runsv-1.14.6-nomount-x86_64.zip
0ddb34775fe2ac4a055a18d0701368524fc607b498c86ddf1d9355c3290e347b  sing-box-runsv-1.14.6-nomount-x86.zip
06995fc2ab46798fd5b64277db5c96cbde939ba723190d7d0d70755005709398  sing-box-runsv-1.14.6-mount-arm64-v8a.zip
546a06105df513dd8215f6183cb0c8d156efb4602c3c7af69a9d728ff97e2ef5  sing-box-runsv-1.14.6-mount-armeabi-v7a.zip
720a322139b7fc6c31fd103a154de81eeba0942ea25d7b71275881eb76814401  sing-box-runsv-1.14.6-mount-x86_64.zip
1a8b99bfcd804b4b6ef37d456cf0aeabb6e1c1610305aaaf52baa163a8d5c245  sing-box-runsv-1.14.6-mount-x86.zip
```
