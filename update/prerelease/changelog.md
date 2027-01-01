## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | prerelease |
| Module version | 1.15.0-beta.8 |
| sing-box upstream | [v1.15.0-beta.8](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-beta.8) |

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
83623fb47f6c2c8f625b980764f46300b236355c85828d6e2b0a5d4403dcbc57  sing-box-runsv-1.15.0-beta.8-nomount-arm64-v8a.zip
ab8f1e072e99dd2bd85cbd1d63ff8d82fbb57ab574298b1e069e650f01f5a841  sing-box-runsv-1.15.0-beta.8-nomount-armeabi-v7a.zip
6230056624842cec5a69e1fbf31a4c47bb2c46bdca877834412abe5d90287d59  sing-box-runsv-1.15.0-beta.8-nomount-x86_64.zip
ade9985b11146afe71ca68616dc8941d48dde5d5ef084a799c0bc1ad7290dba5  sing-box-runsv-1.15.0-beta.8-nomount-x86.zip
e8534857545c9e8cf4d7a8a95b1b42b5b6627e9be4b05c625da17c690126ad5b  sing-box-runsv-1.15.0-beta.8-mount-arm64-v8a.zip
8ac1ec2016f5f038f6f8afbe0eb762bc217ad92aadfa7859143759afdea5fe20  sing-box-runsv-1.15.0-beta.8-mount-armeabi-v7a.zip
7d4341b1679fa695ccc317051ba5f11223d39ea02eb9a32ccbd5926e17598d30  sing-box-runsv-1.15.0-beta.8-mount-x86_64.zip
a0d7631c846763bbc23add75f6dbe090add186f42b94921b9656eb11224f0d28  sing-box-runsv-1.15.0-beta.8-mount-x86.zip
```
