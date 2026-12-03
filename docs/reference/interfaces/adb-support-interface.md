---
myst:
  html_meta:
    description: Reference documentation for the adb-support interface, which lets snaps operate the Android Debug Bridge service with privileged access to Android devices.
---

(interfaces-adb-support-interface)=
#  adb-support interface

`adb-support` allows a snap to operating the Android Debug Bridge service, providing privileged access to an Android device.

(interfaces-adb-support-interface-example)=
## Example

[guiscrcpy](https://snapcraft.io/guiscrcpy) uses _adb-support_ to help share an Android screen on a Linux desktop.


## Developer details

**Auto-connect**: no

```{note}
The `adb-support` plug is {ref}`unsupported for parallel instances <interfaces-parallel-instances-unsupported>`.
```


Requires snapd version _2.36+_.

(interfaces-adb-support-interface-code)=
### Code examples

The adb-support interface is used in the _guiscrcpy_ snap: <https://github.com/srevinsaju/guiscrcpy/blob/master/snap/snapcraft.yaml>

The source code for this interface is in the *snapd* repository:
<https://github.com/canonical/snapd/blob/master/interfaces/builtin/adb_support.go>
