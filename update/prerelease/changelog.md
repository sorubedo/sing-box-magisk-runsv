## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | prerelease |
| Module version | 1.15.0-alpha.15 |
| sing-box upstream | [v1.15.0-alpha.15](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-alpha.15) |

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
5c1bf51b843996461093961370d383a0c7223be54afd3141cb343c0058380f74  sing-box-runsv-1.15.0-alpha.15-nomount-arm64-v8a.zip
3930ed666448cfb9162fbcbb527b8a5a54f33e4cb21d38719c761ff2f2dd4362  sing-box-runsv-1.15.0-alpha.15-nomount-armeabi-v7a.zip
31dd63bd89efcd12f22da0857d349a1aa326d5411fd879ea8c4eb52170c69914  sing-box-runsv-1.15.0-alpha.15-nomount-x86_64.zip
eeede22b6efe66f9f926b13fefdf65ee4d3cf8f843f3aa65847f3bbd4841690c  sing-box-runsv-1.15.0-alpha.15-nomount-x86.zip
daf293fec2eee2c08510018bd16d0f8dfe14bde3ef0595a43826933aa91c5162  sing-box-runsv-1.15.0-alpha.15-mount-arm64-v8a.zip
18512e7fdea644cf717978155f63707cf454af144ebbe95348906051ca78f4f1  sing-box-runsv-1.15.0-alpha.15-mount-armeabi-v7a.zip
25230f6dc257eca29166ea93b996041ed66f61c6a14b2954fb436d20e75c6743  sing-box-runsv-1.15.0-alpha.15-mount-x86_64.zip
8328fad36ed7be19c8bac4a19e0ea1800d09b6c7db6f064f51036ce2ceb273f1  sing-box-runsv-1.15.0-alpha.15-mount-x86.zip
```
