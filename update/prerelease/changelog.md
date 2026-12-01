## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | prerelease |
| Module version | 1.15.0-alpha.16 |
| sing-box upstream | [v1.15.0-alpha.16](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-alpha.16) |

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
b60bfad2422c5e5ef77614936b476ed52fef3a530893d24392e64607cbd8e7d8  sing-box-runsv-1.15.0-alpha.16-nomount-arm64-v8a.zip
92405a722de2b999bda3439a3cb4b780d6cda38a7dcce73f36b9d90cea2fa83e  sing-box-runsv-1.15.0-alpha.16-nomount-armeabi-v7a.zip
578773ecfebbf0970a2ff2d917265d6bd1a545ae8d7d5e5288da6ee98416c5ff  sing-box-runsv-1.15.0-alpha.16-nomount-x86_64.zip
e4a1a007899fb7b2bfa42c150b94c686394f850efe1e1301477ac4ca449e6abf  sing-box-runsv-1.15.0-alpha.16-nomount-x86.zip
5f7755cbd90c9f3092abe5bc684f7cc6b8d38cca7fed75982a7647587ca0ea29  sing-box-runsv-1.15.0-alpha.16-mount-arm64-v8a.zip
53805dda27de60dd1c2175449b380194a13b76b0a7c1201777d32598f830ccdd  sing-box-runsv-1.15.0-alpha.16-mount-armeabi-v7a.zip
5e44eeadfdf71e5b649ac96054819de4bb0117387ae740257555f979bc05cff6  sing-box-runsv-1.15.0-alpha.16-mount-x86_64.zip
2988e240da9e674b040a69b8e161ef575ff5cb08dd1a113d4869f7f77c315ba4  sing-box-runsv-1.15.0-alpha.16-mount-x86.zip
```
