## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | prerelease |
| Module version | 1.15.0-alpha.18 |
| sing-box upstream | [v1.15.0-alpha.18](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-alpha.18) |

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
a90bb18936f50cba19591e24782cb841c2cd4f2e1be03c44f96e9d65946a0ac0  sing-box-runsv-1.15.0-alpha.18-nomount-arm64-v8a.zip
79e2e0d5d4631fac59fb34545ad9602e5d2bc3a1dea058d1ed2a105a49a209c9  sing-box-runsv-1.15.0-alpha.18-nomount-armeabi-v7a.zip
ae1d7125be497db805fd509f3664d0dce2c8ea0a0150e93bff82ff7f34209db1  sing-box-runsv-1.15.0-alpha.18-nomount-x86_64.zip
981565c820b45075011ff906edacf5d613b89034484ff10ac9e5a2abbcee5b8f  sing-box-runsv-1.15.0-alpha.18-nomount-x86.zip
5e43aef0118c9f7a942172400ede526f62f8e82a0676b2d3e59ad2b22c24a45b  sing-box-runsv-1.15.0-alpha.18-mount-arm64-v8a.zip
32438ce3cf46967ed43a4f5218f4900ba8b86c375dae81c51b2aa7439b7c9984  sing-box-runsv-1.15.0-alpha.18-mount-armeabi-v7a.zip
061d605711b21d2b123a8fe07ac3bb2de1edde8a28d28ed2fa4dc7b1034b522e  sing-box-runsv-1.15.0-alpha.18-mount-x86_64.zip
1822325eaaf8231c70b7e1fcb30d0078cb15354456068b1a29408c103756bc4a  sing-box-runsv-1.15.0-alpha.18-mount-x86.zip
```
