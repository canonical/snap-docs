---
myst:
  html_meta:
    description: Reference documentation for the nvidia-drivers-support interface, restricted to Ubuntu Core kernel snaps for NVIDIA driver assembly and loading.
---

(interfaces-nvidia-drivers-support-interface)=
#  nvidia-drivers-support interface

The `nvidia-drivers-support` interface is for internal Ubuntu Core use only and is meant to be used exclusively by kernel snaps.

This interface permits the [nvidia-assemble](https://snapcraft.io/nvidia-assemble) snap to access to NVIDIA char devices, `/dev/nvidiactl` and `/dev/nvidia-uvmfrom`, which it needs to assemble and load the NVIDIA kernel driver.


---

## Developer details

**{ref}`Auto-connect <explanation-interfaces-interface-auto-connection>`**: no</br>
**{ref}`Super-privileged <reference-operations-interfaces-super-privileged-interfaces>`**: yes</br>

```{note}
The `nvidia-drivers-support` plug is {ref}`unsupported for parallel instances <interfaces-parallel-instances-unsupported>`.
```

### Code examples

The test code can be found in the snapd repository: https://github.com/canonical/snapd/blob/master/interfaces/builtin/nvidia_drivers_support_test.go

The source code for the interface is in the snapd repository: https://github.com/canonical/snapd/blob/master/interfaces/builtin/nvidia_drivers_support.go
