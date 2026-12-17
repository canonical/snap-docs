(release-notes_snapd-2-79)=
# Snapd 2.79 release notes

*Released on {{RELEASE_DATE}}.*

These release notes cover new features and changes in Snapd 2.79.

Snapd 2.79 enables parallel snap instances by default, extends full disk encryption on Ubuntu Core, introduces new interfaces, and adds security logging capabilities. Custom SSL certificate support is now available for snaps on Ubuntu Core.

## What's new

### Full disk encryption improvements

Snapd 2.79 includes several enhancements to full disk encryption on Ubuntu Core. Administrators can now perform FDE reprovision through polkit, and encryption key changes after reprovision no longer require a reboot. The system advertises when reprovision is necessary because all keys are invalid, and post-install system details are accessible through the API. Recovery keys, passphrases, and PINs persist across snapd restarts. Rate-limiting prevents dictionary attack lockout from repeated passphrase or PIN change attempts.

### Parallel instances are now generally available

Parallel snap instances, which let you install multiple versions of the same snap side by side, are now enabled by default. This feature also extends to classic snaps.

### New interfaces

Two new interfaces are introduced in this release:

- `plymouth-replace` -- allows a snap to replace the Plymouth boot splash screen.
- `hdmi-cec` -- provides access to HDMI Consumer Electronics Control (CEC) functionality.

### Custom SSL certificates on Ubuntu Core

Snaps on Ubuntu Core can now use custom SSL certificates, enabling the use of internally managed or enterprise certificate authorities.

## Minor features

### Parallel instance management

- Some app settings and interfaces are now marked as unsupported for parallel instances.
- Installing or refreshing a parallel instance with unsupported interfaces or app settings returns an error unless `allow-unsupported-instances` is provided.
- Pre-installed unsupported parallel instances from before this snapd version are allowed to continue working.
- The name "hook" is reserved and cannot be used as an instance key for new installs.
- `listen-stream` abstract sockets are remapped from the `@snap.<snap-name>.` prefix to `@snap.<instance-name>.` to support parallel instances.

### Interface and device support

- The `docker-support` interface supports profile stacking of `docker-default` on the snap profile.
- The `kerberos-tickets` interface supports `DIR:` cache types ([LP: #2169517](https://bugs.launchpad.net/snapd/+bug/2169517)).
- Compute-only NVIDIA libraries are now exposed inside the snap environment ([LP: #2171069](https://bugs.launchpad.net/snapd/+bug/2171069)).
- The `+` character is now allowed in `snap find` queries and related APIs ([LP: #2173627](https://bugs.launchpad.net/snapd/+bug/2173627)).
- Snapd masks the `openat2` system call, allowing applications to fall back to older mechanisms instead of encountering sandbox denials ([LP: #2168888](https://bugs.launchpad.net/snapd/+bug/2168888)).
- Applications can now receive the `ActivationToken` needed for desktop notifications.

### Confdb validation

- Invalid confdb schemas and list values are now rejected.
- Confdb schemas that expose the same data with inconsistent filters are now rejected.

### Security logging

Snapd records security events for daemon lifecycle, system restart and shutdown 
actions, logins, tokens, authorization decisions, and user changes. It also records
`sys_restart_snapd` with a `<type>-schedule-failed` or
`<type>-request-failed` reason if a requested reboot, halt or poweroff fails.

The logger starts automatically and sends JSON payloads as Linux audit
`AUDIT_TRUSTED_APP` records (type 1121). An enabled kernel audit subsystem and
consumer are required.

Forward audit records to your log collector and parse the JSON, selecting
`app_id: canonical.snapd.snapd` and `type: security`. Use `category` and
`event` to classify events, such as `AUTHZ` / `authz_fail` for denied access
or `AUTHN` / `authn_login_failure` for failed logins. An `authz_admin` event
means access was granted, not that the operation succeeded.

Records may contain user and process details; apply appropriate access and
retention policies. Verify collection on the target system: audit filtering
and delivery can affect completeness, and snapd does not wait for audit
acknowledgements. Setup and write errors appear in the snapd service journal.
Security logging requires a build with Go 1.21 or newer without the `noslog`
build tag; older or `noslog` builds do not emit these events.

### Go versions used to build snapd

The snapd snap is now built with Go 1.27. Ubuntu deb builds
prefer Go 1.26 where available, including Ubuntu 22.04 and 24.04. 

### SELinux compatibility

- `snap-confine` is allowed to stat the modules directory under SELinux.
- Snapd can read `/proc/<pid>/exe` of calling processes under SELinux.

### General improvements

- The `refresh-app-awareness-ux` feature has been graduated and is always in effect.
- Catalog refresh is now asynchronous, improving snapd responsiveness especially during startup ([LP: #2167816](https://bugs.launchpad.net/snapd/+bug/2167816)).
- Install and refresh disk space checks now consider components.
- `snapctl get` retrieves the whole configuration document when no keys are provided.
- Snapd suggests corrections for mistyped commands.
- `/run/mnt/data` is mounted with private propagation on classic hybrid systems.
- Kernel snaps and their components are validated for module versions at pack time.
- Installation constraints with no known keys are rejected in snap and base declarations.

## Bug fixes

This release fixes the following issues.

### Other fixes

- Fix FDE reprovision failure cleanup.
- Avoid FDE autorepair on reboot after an incomplete reprovision.
- Fix `cups` interface variable expansion to refer to the correct instance for parallel-installed snaps.
- Fix `content` interface `SNAP_INSTANCE_NAME` variable expansion for paths starting with `SNAP_DATA` or `SNAP_COMMON` in parallel-installed snaps.
- Fix `snapctl model` to check the calling snap instance rather than the base snap name.
- Fix component paths for parallel-installed snaps.
- Fix component install and removal handling for parallel-installed snaps.
- Fix snap name incorrectly reported as instance name for broken snaps.
- Fix snap home migration for parallel-installed snaps.
- Fix incorrect confdb removals when removing multiple list items in one transaction.
- Fix a corner case in the confdb write's unused value check.
- Fix xilinx-dma match rules for qdma devices.
- Fix vcio interface for the modern vcio driver used by newer Raspberry Pi kernels.
- Fix ldconfig interface cache regeneration for parallel instances.
- Fix mediatek-accel unit connection policy.
- Fix `resilience.vitality-hint` handling with duplicate entries ([LP: #2169519](https://bugs.launchpad.net/snapd/+bug/2169519)).
- Cancel catalog refresh store requests when stopping snapd ([LP: #2165972](https://bugs.launchpad.net/snapd/+bug/2165972)).
- Fix service daemon scope changes not being handled correctly on refresh.
- Fix notices being mutated after creation.
- Fix incorrect security tag to udev tag conversion for component hooks.
- Fix a crash that could occur during Ubuntu Core installation.
- Fix a deadlock when enabling a default-enabled experimental feature through gadget defaults.
- Ensure task status is set at the end of link-snap.
- Fix default `disk-reservation.size` system option.
- Fix a case where a ubootenv file could be written larger than 4 kB.
- Fix a case where changes could get stuck during undo.
- Fix a race condition between base removal and snap installs or refreshes.
- Fix system defaults being reset at boot on Ubuntu Core 26.
- Fix kernel module directory discovery.
- Do not fail to mark boot as successful on non-FDE Ubuntu Core systems with unexpected trusted bootloader assets.
- Parse `content-type` header instead of using literal matching.
% REVIEW: unsure if "Parse content-type instead of literal matching" is user-visible; remove if internal.
- Treat `device or resource busy` DNS resolution failures as temporary network errors.
- Avoid spurious AppArmor denial for optional mounts.

## Backwards-incompatible changes

### Removal of the gate-auto-refresh feature and non-system refresh holds

The `gate-auto-refresh` experimental feature has been removed. Snap refresh holds can now only be set system-wide using the `--system` flag. Previously set non-system refresh holds are no longer respected.
