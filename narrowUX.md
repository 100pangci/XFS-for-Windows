# REL-1 focused Windows UX

This document records the intentionally small user-facing surface for the first packaged Windows delivery. It complements the detailed filesystem UX in [docs/UX.md](docs/UX.md) and does not change the read-write contract or any hardware qualification record.

## Product entry points

Both packages contain the native Windows manager and command-line tools.

- A per-machine native Rust setup for users who want a stable install path and managed service lifecycle.
- A portable ZIP for users who want to run `xfswin-gui.exe` and `xfswin.exe` from the same extracted folder. Mounting requires the shared WinFsp runtime.

The Win32 manager calls the CLI for discovery, mount operations and local diagnostics. Closing it leaves independent mount processes and the automount service running. The product has no separate tray icon, background updater or account flow. Setup places files under `%ProgramFiles%\XFS-for-Windows`. Automount settings and identity enrollment live under `%ProgramData%\xfswin`.

## Quiet first run

Setup installs and starts the automount service, but creates no XFS enrollment. The service therefore runs idle and mounts nothing on a clean install. Setup does not scan disks, show a drive picker, format or repair media, or choose a writable mode for the user.

For a single read-only mount, open the manager, choose **Run elevated** if required, select a discovered filesystem and use **Mount RO**. Click **Refresh** and check the assigned drive before choosing **Open**. Use **Enroll RO** only if you want the service to mount the filesystem again on future connections.

For the equivalent manual CLI flow, run `.\xfswin.exe devices` and `.\xfswin.exe mount` in elevated PowerShell from the product directory. The interactive mount selects a filesystem and drive letter; the normal mode is read-only. Discovery and raw-device operations require Administrator rights. WinFsp must be available for a mounted drive.

Automount is opt-in by filesystem UUID. The ordinary first enrollment is read-only:

```powershell
$uuid = Read-Host 'Enter the filesystem UUID shown by devices'
& .\xfswin.exe automount enable $uuid --drive auto
```

A user who explicitly chooses read-write must use the supported `--rw` enrollment, review the detected identity pins and confirm them. A saved enrollment never widens the product's filesystem-profile or hardware-qualification boundaries. See [docs/UX.md](docs/UX.md) and the qualification records before enabling writes.

## Maintenance expectations

- **Upgrade:** unmount active product sessions before launching setup. The maintenance guard refuses upgrade while a session is active rather than replacing a running executable.
- **Service conflicts:** an older manually registered service pointing to a different executable path must be stopped and uninstalled with that original executable before product setup. Preserve the shared ProgramData configuration.
- **Uninstall:** remove product files and its service, while retaining `%ProgramData%\xfswin`, identity pins and the shared WinFsp runtime. Purging saved configuration is a separate, deliberate user action.
- **Failure:** the installer reports unsupported WinFsp versions, unresolved service/mount conflicts and maintenance failures with a nonzero result; it must not force-kill unrelated processes or claim a successful rollback if service or original volume state cannot be restored.

The user guide is [docs/INSTALL.md](docs/INSTALL.md); installer sequencing, dependency ownership and rollback details are in [INSTALLER.md](INSTALLER.md). REL-1 installation, upgrade, uninstall and temporary-VHD flows are qualified on isolated GitHub Windows runners for both native architectures, as recorded by [RELEASE.md](RELEASE.md).
