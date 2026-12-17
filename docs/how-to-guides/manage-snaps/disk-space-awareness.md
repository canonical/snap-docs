(how-to-guides-manage-snaps-disk-space-awareness)=
# Disk space awareness

The snap daemon, _snapd_, can check whether there is enough free disk space before performing the following space-requiring operations:

- **snap installation**: checks storage required to download a snap
- **snap refresh and update**: checks storage required to download updates and to store previous snap revisions
- **snap removal**: checks storage required to create the {ref}`automatic snapshot <ref-create-data-snapshots_automatic-snapshots>` generated when the last revision of a snap is removed (unless disabled)

When enabled, snapd checks whether there is enough space in `/var/lib/snapd` to complete an operation, such as enough space to store a requested snap to download. If there isn't enough space, an error is returned and the operation is not performed.

```
$ snap install foo
error: cannot install "foo" due to low disk space
```

The error output can also include a hint on how a space requirement could be mitigated, such as suggesting the `--purge` flag with `snap remove` to disable the automatic snapshot generation:

```
$ snap remove foo
error: cannot remove "foo" due to low disk space, use --purge to avoid creating a snapshot
```

The {ref}`REST API <how-to-guides-manage-snaps-use-the-rest-api>` will also return an `insufficient-disk-space` {ref}`error response <reference-development-rest-api-error-responses>` object when disk space awareness is enabled and an error is encountered.

Components are also accounted for in the disk-space awareness checks.

## Configuring disk space awareness

The disk space awareness feature provides a tri-state behavior:

- `disk-reservation.size=0` - enables disk space awareness checks.
- `disk-reservation.size=N` - when specifying a positive, non-zero size, _snapd_ accounts for the additional size in the disk space awareness checks by adding the reservation to the operation size.
- `snap unset system disk-reservation.size` - can be used to disable disk space awareness checks.

To enable disk space checks for install, refresh, and remove operations with a reservation size, the following syntax is used:

```
snap set system disk-reservation.size=10K  # 10 Kilobytes
snap set system disk-reservation.size=100M # 100 Megabytes
snap set system disk-reservation.size=1G   # 1 Gigabyte
snap set system disk-reservation.size=1000 # 1000 Bytes
```

If the legacy experimental disk space awareness checks are enabled at snapd startup, _snapd_ daemon will perform an automatic migration by setting `disk-reservation.size` to a default reservation of 5MiB. The migration will only seed the system option if it hasn't been explicitly set.

Explicitly unsetting the system option will persist across restarts. The legacy flag is still preserved for rollback.

See {ref}`System options <how-to-guides-manage-snaps-set-system-options>` for more details on setting and disabling options.
