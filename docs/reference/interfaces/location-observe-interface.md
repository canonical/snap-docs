---
myst:
  html_meta:
    description: Reference documentation for the location-observe interface, which lets snaps access the device's current physical location.
---

(interfaces-location-observe-interface)=
#  location-observe interface

`location-observe` allows access to the current physical location.

**Auto-connect**: no

```{note}
The `location-observe` slot is {ref}`unsupported for parallel instances <interfaces-parallel-instances-unsupported>`. The slot owns a unique system-wide resource that instances would conflict over.
```


