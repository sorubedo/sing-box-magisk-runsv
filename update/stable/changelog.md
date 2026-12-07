## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | stable |
| Module version | 1.14.8 |
| sing-box upstream | [v1.14.8](https://github.com/SagerNet/sing-box/releases/tag/v1.14.8) |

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
0b3f561b3ae0ae6e6be35ae6d6e903862518aded7c865b547ee02942215c1eef  sing-box-runsv-1.14.8-nomount-arm64-v8a.zip
688c1165cb97f95be1c21b7783930d5085945901c7724538c35852916b03c557  sing-box-runsv-1.14.8-nomount-armeabi-v7a.zip
841aa7895aea84a8a49e8cb353e82d79bbf8d9b2bea3591ec43a5d7032a990bc  sing-box-runsv-1.14.8-nomount-x86_64.zip
a6129b074e72f277ed1012413600fb37bd60d3cee38360fabb219594e754b41f  sing-box-runsv-1.14.8-nomount-x86.zip
1cf16987b73f23a26706eea8a581f689b71d7e74245b2152d3889b20aa58e914  sing-box-runsv-1.14.8-mount-arm64-v8a.zip
1cd1d80c157ed8de6255f911e35d0c5c7cd0e7535988565d030f699e4efeed47  sing-box-runsv-1.14.8-mount-armeabi-v7a.zip
f81f68f200a2416ad34b66f92681e49339b7fa95f41e72a25ef349d406148b4a  sing-box-runsv-1.14.8-mount-x86_64.zip
777840135a6eb2bb8fc96fac7b16c788f50e47d70b0b2d3ffc8a0ac8bd3aab81  sing-box-runsv-1.14.8-mount-x86.zip
```
