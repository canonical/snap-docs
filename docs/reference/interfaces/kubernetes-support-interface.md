---
myst:
  html_meta:
    description: Reference documentation for the kubernetes-support interface, which lets snaps operate as the Kubernetes service and run application containers.
---

(interfaces-kubernetes-support-interface)=
#  kubernetes-support interface

`kubernetes-support` allows operating as the Kubernetes service and running application containers.

**{ref}`Auto-connect <explanation-interfaces-interface-auto-connection>`**: no</br>
**{ref}`Super-privileged <reference-operations-interfaces-super-privileged-interfaces>`**: yes

```{note}
The `kubernetes-support` plug is {ref}`unsupported for parallel instances <interfaces-parallel-instances-unsupported>`.
```

Requires snapd version _2.25+_.


