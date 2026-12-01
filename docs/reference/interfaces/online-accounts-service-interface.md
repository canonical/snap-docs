---
myst:
  html_meta:
    description: Reference documentation for the online-accounts-service interface, which lets snaps access the Online Accounts service to manage user account credentials.
---

(interfaces-online-accounts-service-interface)=
#  online-accounts-service interface

`online-accounts-service` allows access to the Online Accounts service.

**Auto-connect**: yes

```{note}
The `online-accounts-service` slot is {ref}`unsupported for parallel instances <interfaces-parallel-instances-unsupported>`. The slot owns a unique system-wide resource that instances would conflict over.
```

Requires snapd version _2.25+_.

