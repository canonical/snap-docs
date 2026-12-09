---
myst:
  html_meta:
    description: Reference documentation for the ros-snapd-support interface, which lets snaps use snapd's apps control API for the ros-snapd and ros2-snapd snaps.
---

(interfaces-ros-snapd-support)=
#  ros-snapd-support interface

The `ros-snapd-support` interface allows the snaps [`ros-snapd`](https://snapcraft.io/ros-snapd) and [`ros2-snapd`](https://snapcraft.io/ros2-snapd) the use of snapd's apps control API.

## Developer details

{ref}`Auto-connect <explanation-interfaces-interface-auto-connection>`: no\
{ref}`Super-privileged <reference-operations-interfaces-super-privileged-interfaces>`: yes

```{note}
The `ros-snapd-support` plug is {ref}`unsupported for parallel instances <interfaces-parallel-instances-unsupported>`.
```

(interfaces-ros-snapd-support-interface-endpoint-access)=
### Endpoint access permissions
<ul>
<li>/v2/apps</li>
</ul>

### Code examples

The test code can be found in the snapd repository: [https://github.com/canonical/snapd/blob/master/interfaces/builtin/ros_snapd_support_test.go](https://github.com/canonical/snapd/blob/master/interfaces/builtin/ros_snapd_support_test.go)

The source code for the interface is in the snapd repository:[ https://github.com/canonical/snapd/blob/master/interfaces/builtin/ros_snapd_support.go](https://github.com/canonical/snapd/blob/master/interfaces/builtin/ros_snapd_support.go)

