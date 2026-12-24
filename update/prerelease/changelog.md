## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | prerelease |
| Module version | 1.15.0-beta.5 |
| sing-box upstream | [v1.15.0-beta.5](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-beta.5) |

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
c4cbf9148baae93a99af440e3c553df9d3e6663e5f95a096ff01dca928a79a93  sing-box-runsv-1.15.0-beta.5-nomount-arm64-v8a.zip
1ca2374f1b3452d760f1b522c0a33ed2bb6822ed2ac0fbf97850113a12b85b50  sing-box-runsv-1.15.0-beta.5-nomount-armeabi-v7a.zip
a1680df759ba8dbdbcb9114c20f38358663b4a68da4bb750f5d16ffb26e870b3  sing-box-runsv-1.15.0-beta.5-nomount-x86_64.zip
7a71da5812ea5e0f13ca01bf0591ffce16188d31ea28903d995aa53e28c4bb32  sing-box-runsv-1.15.0-beta.5-nomount-x86.zip
0ac83dce0ce0857f50ce59fecf781c92928b3bfd7d3bfa8dd607fd3ea0429bb8  sing-box-runsv-1.15.0-beta.5-mount-arm64-v8a.zip
f417e32848c961672851f4cf683cc4e4624d34b3cffbe92131cd18440d694e9c  sing-box-runsv-1.15.0-beta.5-mount-armeabi-v7a.zip
0ba96fb3b8ee1c0e0a3bcc95c0e6ac2b70e2b4aed8fccda3c01f402a17cc663e  sing-box-runsv-1.15.0-beta.5-mount-x86_64.zip
766d377dc3fbcf919deb8d3fd439f3543a9e1992c6be8f461ca17da1214f93ac  sing-box-runsv-1.15.0-beta.5-mount-x86.zip
```
