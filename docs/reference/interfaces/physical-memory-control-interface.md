---
myst:
  html_meta:
    description: Reference documentation for the physical-memory-control interface, which lets snaps write to the physical address space via /dev/mem.
---

(interfaces-physical-memory-control-interface)=
#  physical-memory-control interface

`physical-memory-control` allows write access the to physical address space via the `/dev/mem` device. 

When the kernel is compiled with `STRICT_DEVMEM=y` (required for certified kernels), accessible memory is an architecture-specific subset for common use cases, such as (eg, X without KMS, DOSBox, etc).

This interface can write to all physical memory when the kernel is compiled with `STRICT_DEVMEM=n`.

**Auto-connect**: no

```{note}
The `physical-memory-control` plug is {ref}`unsupported for parallel instances <interfaces-parallel-instances-unsupported>`. Instances would perform conflicting operations on the same system resources.
```

Requires snapd version _2.21+_.


