## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | prerelease |
| Module version | 1.15.0-beta.2 |
| sing-box upstream | [v1.15.0-beta.2](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-beta.2) |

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
bddf04a7060fbec93be52a0721636e0ba10673b42f49397f1575ba30fb37a949  sing-box-runsv-1.15.0-beta.2-nomount-arm64-v8a.zip
2d2c5baf6555efae65cbb6fbc46c3ecdabcc6545f1fab62538a3a3d0dd1d82f2  sing-box-runsv-1.15.0-beta.2-nomount-armeabi-v7a.zip
e5d50a01ef3f32d3f21d55c75bc5514288e4488d250a2401e46baae0f6cf7cb1  sing-box-runsv-1.15.0-beta.2-nomount-x86_64.zip
c78d38af73c0e6e4e0cfaf1e3030d38b2010a0432ea3a2b45772dc780544d1b5  sing-box-runsv-1.15.0-beta.2-nomount-x86.zip
921d428d182841919c462844f6ec013fe5a599ecc0a0fc0f493bb0796a715363  sing-box-runsv-1.15.0-beta.2-mount-arm64-v8a.zip
84e4deb340b1b03ec2519f29e18be723908565a5cc65e1f40bc2e882353e3779  sing-box-runsv-1.15.0-beta.2-mount-armeabi-v7a.zip
e2426de6c451c010c1f1b6493a14e1d72ed448c9c06be5b2d436b9c2fa1990f1  sing-box-runsv-1.15.0-beta.2-mount-x86_64.zip
37a70e01e1a14f7e4fd3d46ec2ac017cefeab4fe85007e665ceafe800e372236  sing-box-runsv-1.15.0-beta.2-mount-x86.zip
```
