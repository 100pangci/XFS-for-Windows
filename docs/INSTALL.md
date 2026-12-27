# Install and use XFS for Windows

This release is the first REL-1 delivery: native Windows setup packages and portable ZIPs for x64 and ARM64, published on the [GitHub Releases page](https://github.com/100pangci/XFS-for-Windows/releases). The instructions below describe those packages; the release page is the source for actual files, names and availability, and the package qualification record is in [RELEASE.md](https://github.com/100pangci/XFS-for-Windows/blob/main/RELEASE.md). The portable ZIP includes this guide, the CLI and stability guides, maintainer documentation and third-party license notices. Links to hardware qualification records below open the versioned source documentation on GitHub.

## Choose an install method

| Method | What it does | Best for |
|---|---|---|
| Windows setup (`xfswin-<version>-windows-<arch>-setup.exe`) | Installs the matching native build for all users, registers and starts the automount service, and installs WinFsp when needed. | A stable, managed installation with upgrades and uninstall through Windows. |
| Portable ZIP (`xfswin-<version>-windows-<arch>.zip`) | Extracts `xfswin.exe`, `xfswin-gui.exe`, licenses, documentation and build-version metadata. It does not register a service or copy WinFsp files. | Running the manager or CLI from a folder you manage. |

Choose the package for the processor architecture of Windows. Setup requires administrator approval because it installs a per-machine service and the shared WinFsp runtime. The portable ZIP does not require an installer, but raw-device discovery and service management still require an elevated PowerShell window.

The setup package installs product files and documentation under `%ProgramFiles%\XFS-for-Windows`. That installed executable path is the stable target for service maintenance. User configuration is kept separately in `%ProgramData%\xfswin`.

## WinFsp requirement

The setup manages the official WinFsp runtime as a shared system dependency. The portable ZIP does not include WinFsp DLLs; install the official runtime separately before using `mount` or automount. The pinned REL-1 dependency is:

- Official MSI: [winfsp-2.1.25156.msi](https://github.com/winfsp/winfsp/releases/download/v2.1/winfsp-2.1.25156.msi)
- SHA-256: `073a70e00f77423e34bed98b86e600def93393ba5822204fac57a29324db9f7a`

Check the downloaded MSI hash before running it. An already-installed compatible WinFsp 2.x runtime is kept; setup does not downgrade it. See [INSTALLER.md](https://github.com/100pangci/XFS-for-Windows/blob/main/INSTALLER.md) for compatibility and license details.

## Management window and first use

Keep `xfswin-gui.exe` beside `xfswin.exe`. Start the manager from the installed
Start Menu entry, or open `xfswin-gui.exe` in the extracted portable folder.
The CLI remains independently usable with the commands below. Installing or
opening the manager does not enroll a disk or enable writes.

The manager distinguishes a filesystem discovered on an attached device, a
saved automount registration, and a currently mounted drive. A registration can
remain visible while its device is disconnected. A failed or incomplete scan
is not proof that no filesystem is present. Windows raw-device access requires
Administrator rights; ordinary report viewing does not grant those rights.

Start with read-only access. Review the displayed identity and the existing
hardware qualification limits before any explicit read-write request. An
unsupported filesystem or dirty journal must be handled through the documented
CLI policy; the manager does not repair or recover it automatically.

For a one-time mount, select the discovered filesystem, choose **Auto** or a
preferred drive letter and click **Mount RO**. If discovery lacks permission,
use **Run elevated**. **Enroll RO** saves a service registration for future
connections. It is a separate action.

A pending mount can still be running. Click **Refresh** and check the drive
before trying again. Use **Open** for an active drive. If **Unmount** reports
that automount is enabled, use **Eject** for removal or **Disable** and then
**Refresh** to stop automatic mounting for that filesystem.

Closing the management window does not stop the automount service. Unmounting
releases a filesystem session; ejecting asks the existing safe-removal path to
release the entire removable device. Only unplug after the removal result says
it is safe. Another filesystem or process on that device can veto removal.

Diagnostics are generated locally and are read-only. The default export hides
identifiers and private paths, contains no user file contents and is not
uploaded. A partial report retains successful checks alongside unavailable or
failed checks. Use **Export text** or **Export JSON** to save a redacted
report. These exports use the following CLI commands.

```powershell
& .\xfswin.exe diagnostics
& .\xfswin.exe diagnostics --json
```

Windows GUI interaction, WinFsp mounting and native x64/ARM64 package acceptance
must be verified by the corresponding GitHub Actions jobs for the evaluated
revision. A Linux build or a cross-compilation check does not establish those
results.

## First mount

1. Install WinFsp using setup or the official MSI above.
2. Open PowerShell as Administrator and change to the folder containing the executable. With the portable ZIP, extract it first.
3. List attached XFS filesystems and mount one:

   ```powershell
   $exe = (Resolve-Path .\xfswin.exe).Path
   & $exe devices
   & $exe mount
   ```

4. Select an entry by number, UUID or label. Press Enter at the drive-letter prompt to accept an available letter.

A normal mount is read-only. `xfswin devices` and discovery of raw disks require Administrator rights. WinFsp is required for a mounted drive. The full CLI, drive-letter rules and automount behavior are in the [UX guide](https://github.com/100pangci/XFS-for-Windows/blob/main/docs/UX.md).

Keep the PowerShell session hosting the manual mount open. To stop it, open
a second elevated PowerShell in the executable directory, run
`.\xfswin.exe unmount X:` with the assigned letter, then wait for the first
command to exit.

For a VHD or VHDX, attach it in Windows first and select the discovered
filesystem. For a raw image containing an XFS filesystem directly, pass the
file path and an available drive letter.

```powershell
& $exe mount .\disk.img X:
```

Read-write image operations require the documented `--rw` opt-in and supported writable profile. Physical-device write policy is separate from image-file support. A physical fixed disk is not qualified for read-write, and 4Kn, UASP and media power-loss durability remain unqualified. Removable-device read-write qualification applies only to the single tested device in [DEV-1R](https://github.com/100pangci/XFS-for-Windows/blob/main/docs/DEV1_REMOVABLE_QUALIFICATION.md); it does not qualify other devices. Keep backups and review the [read-write stability contract](https://github.com/100pangci/XFS-for-Windows/blob/main/docs/RW_STABILITY.md) before enabling writes.

## Optional automount

The setup package registers and starts the service, but a new installation has no filesystem entries configured, so it mounts nothing. Enroll a filesystem by its XFS UUID to enable read-only automount:

```powershell
& $exe devices
& $exe automount enable 11111111-1111-4111-8111-111111111111 --drive auto
& $exe automount start
& $exe status
```

Replace the example UUID with the filesystem's UUID. `--drive auto` lets Windows choose a free drive letter or, when safe, uses the letter already assigned to the same RAW volume. The service remains read-only by default.

For a portable copy, register the service before enrolling it:

```powershell
& $exe automount install
& $exe automount enable 11111111-1111-4111-8111-111111111111 --drive auto
& $exe automount start
```

A portable service uses the full path of that `xfswin.exe`. If you move the folder, run `automount stop` and `automount uninstall` using that executable before moving it, then install the service from its new location. The setup-managed installation uses its stable product path.

Read-write automount is a separate, explicit enrollment. The command displays the detected identity pins and asks for confirmation:

```powershell
& $exe automount enable 11111111-1111-4111-8111-111111111111 --rw
```

Do not enroll a physical device for read-write unless its device class and hardware are explicitly qualified. Identity pins prevent a different device with the same filesystem UUID from inheriting write access. See the [UX guide](https://github.com/100pangci/XFS-for-Windows/blob/main/docs/UX.md) and the qualification records for the exact boundaries.

By default, during read-write enrollment of a removable disk, xfswin requests the per-device **Better performance** removal policy. Windows can reject this request without preventing enrollment. Check for a warning about the policy change and confirm the current setting in Device Manager. The policy change requires Administrator privileges; reinsert the disk once for it to take effect. It never replaces the DEV-1 qualification or identity pins — those remain the only authority for writable access.

Pass `--quick-removal` to select Windows' default **Quick removal** policy instead (including when an earlier enrollment had switched the disk to Better performance):

```powershell
& $exe automount enable 11111111-1111-4111-8111-111111111111 --rw --quick-removal
```

Quick removal devices may still be absent from the Safely Remove Hardware list because Windows treats an unplug as safe by design — which does not hold for a mounted XFS filesystem. The service answers Windows' own removal request, so a device the tray does list can be ejected there; otherwise run `automount eject` first. `automount disable` attempts to restore the default policy only for an override recorded by xfswin. Check its output for restoration warnings. An ordinary upgrade or uninstall leaves Windows device settings alone.

## Remove a USB device safely

The automount service releases the filesystem by itself when Windows starts a device removal, so the ordinary path is the taskbar:

1. Click **Safely Remove Hardware** in the taskbar and choose the device (or its drive letter).
2. Windows asks the automount service to release the filesystem. The service flushes metadata, closes its exclusive disk handle and restores the Windows volume mount point, then lets Windows finish the removal.
3. Unplug the device once Windows confirms it can be removed.

Because the service holds the disk exclusively, Windows could otherwise report the device as still in use. While a session is mounted, the service registers for Windows' `DEVICEQUERYREMOVE` notification on that disk, which is what turns the tray click into a clean release. If the release cannot complete (for example another handle owner vetoes the removal, or the release times out), the service answers with a veto, Windows keeps the device attached and the filesystem stays mounted — nothing is left half-unmounted. If the removal is abandoned after a successful release, the filesystem is mounted again automatically.

The command-line path remains available and is the reliable one for devices the tray does not list (Quick removal policy) and for an explicit release in a script:

```powershell
& $exe automount eject F:
```

Replace `F:` with a drive letter owned by the automount service, or pass the filesystem UUID. For a manual mount, use `unmount` first and then request safe removal through Windows. For a service-owned mount, `automount eject` requests session shutdown, a metadata flush and restoration of the Windows volume mount point. The CLI then requests hardware ejection for the identified removable device. Automatic mounting stays suspended while that device remains attached. Read the result before unplugging.

**Check both the filesystem and the device.** The command can return exit
code 0 after releasing the filesystem even if Windows refused hardware
ejection. If the output includes `the device could not be ejected`, keep the
device connected, close applications using it and retry safe removal in
Windows. Wait for confirmation that the device was ejected or that Windows
considers it safe to remove.

Reinsert the device to mount it again automatically.

Do not pull the device out while the XFS drive is mounted: a power loss during a read-write session can leave the XFS journal dirty, and automount will then refuse to mount it until `xfswin recover` has replayed that journal. Recovery writes filesystem metadata and must be run deliberately against the exact device.

## Upgrade and uninstall

To upgrade a setup installation, run the newer setup package for the same architecture. Existing automount configuration and read-write identity enrollment in `%ProgramData%\xfswin` are retained. The installer does not scan or modify XFS media. Unmount active filesystems before upgrading; an upgrade is refused while mount sessions are active so the running executable is not replaced underneath them.

A portable copy is updated by replacing its extracted files with the newer ZIP contents. If you registered the portable service, run `automount stop` and `automount uninstall` from the old path first, then register it again from the new path. The configuration in `%ProgramData%\xfswin` is not part of either folder and is retained.

Uninstall a setup installation from **Settings → Apps → Installed apps** (or the product's Windows uninstall entry). The application files and product service are removed. Ordinary uninstall keeps `%ProgramData%\xfswin`, including `automount.ini` and identity pins, so a later reinstall can reuse the configuration. The shared WinFsp runtime is retained, even if this setup installed it. Uninstall does not erase XFS images or filesystem contents.

To remove a portable copy, stop and uninstall its service if one was registered, then delete the extracted folder. The shared WinFsp runtime and `%ProgramData%\xfswin` are left in place, so the same configuration remains available to a later install.

A manually registered legacy service that points at a different `xfswin.exe` path must be cleanly stopped and removed before installing the setup package. Use the old executable and keep the configuration file:

```powershell
& 'C:\old-location\xfswin.exe' automount stop
& 'C:\old-location\xfswin.exe' automount uninstall
```

Do not delete `%ProgramData%\xfswin` as part of this cleanup. The package maintenance guard also refuses to continue if it detects a conflicting legacy `xfswin` process; uninstall refuses to proceed while manual mount sessions remain.

## Remove saved automount settings intentionally

Uninstall deliberately preserves settings. To stop automatic mounting for one filesystem while retaining its saved registration and identity pins, disable it by UUID:

```powershell
& $exe automount disable 11111111-1111-4111-8111-111111111111
```

After uninstall, delete `%ProgramData%\xfswin\automount.ini` only if you intentionally want to discard all saved automount configuration and identity pins. This is separate from ordinary uninstall.
