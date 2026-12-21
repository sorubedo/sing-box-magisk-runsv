## Build information

| Component | Value |
| --- | --- |
| Module | sing-box-runsv |
| Channel | prerelease |
| Module version | 1.15.0-beta.4 |
| sing-box upstream | [v1.15.0-beta.4](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-beta.4) |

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
14dab63cc2d84085e94167c12077119f31d06c0798536b06e2cffb79eebb6522  sing-box-runsv-1.15.0-beta.4-nomount-arm64-v8a.zip
58481a8e35b9946d454161ef7455c29e99a0c7764d2a2af08f808b7a18b22071  sing-box-runsv-1.15.0-beta.4-nomount-armeabi-v7a.zip
dc18a462ca039f2e492aa8e73424f82a6b1e8bd706af1e13d230e4bf6f40b3fe  sing-box-runsv-1.15.0-beta.4-nomount-x86_64.zip
55a52e4a30ff3069b5dd25e818dd10ed8fb6d9cc5e9500a6d17f0bc81c8e1245  sing-box-runsv-1.15.0-beta.4-nomount-x86.zip
50e1cdcefcf7ec193a1246bbcd76d8a002b11913ce749b383b47c2fbac4a6383  sing-box-runsv-1.15.0-beta.4-mount-arm64-v8a.zip
01b3840dd65dfac37b74fd9821a01b7cd6514d55057a0b1dc3e8ccb4316512dd  sing-box-runsv-1.15.0-beta.4-mount-armeabi-v7a.zip
4378663ce9ed8d20774b2a5a9b24844555e1f4ce1ae930eb00d5ca61707e7d12  sing-box-runsv-1.15.0-beta.4-mount-x86_64.zip
87f85f64e55da46a12b7f5a6a6787f816c500850e388fcc9ce323ef30fcdc56d  sing-box-runsv-1.15.0-beta.4-mount-x86.zip
```
