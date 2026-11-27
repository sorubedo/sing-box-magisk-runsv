## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | stable |
| Module version | 1.14.5 |
| sing-box upstream | [v1.14.5](https://github.com/SagerNet/sing-box/releases/tag/v1.14.5) |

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
0744be3b93a1eeb2f8f542cf24105f804937c67df9c81a064151978d70980af9  sing-box-runsv-1.14.5-nomount-arm64-v8a.zip
34151b3c1a8034e2883094c85657c9c91a74d723432baa1fbe25b32605ce3d84  sing-box-runsv-1.14.5-nomount-armeabi-v7a.zip
85571486027339895df28547ebc84b7b71946d5012e0ccba1592e1f57a243b52  sing-box-runsv-1.14.5-nomount-x86_64.zip
674dff362da8d53f8b8cc5aa44927c73a7f45c428f824131505c929d709180b7  sing-box-runsv-1.14.5-nomount-x86.zip
23db687c9fd0b8e8933631d6614127839b2e103eea09f7005122c77406ff87f3  sing-box-runsv-1.14.5-mount-arm64-v8a.zip
5716d1db7b7c2b09dd588812960a81fdd444cdabf258c92c8d193e4655ccca4e  sing-box-runsv-1.14.5-mount-armeabi-v7a.zip
ead15dbafdf5747a7edc6ce2c1b07fbb56ebb12a2181c389fa3a1c173a64c0e3  sing-box-runsv-1.14.5-mount-x86_64.zip
4df5570c746c678ac8601e98593936bc37dd6ff98e510f9993120aa05e2265fe  sing-box-runsv-1.14.5-mount-x86.zip
```
