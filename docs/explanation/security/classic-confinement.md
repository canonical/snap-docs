---
myst:
  html_meta:
    description: Understand classic confinement, the most permissive snap confinement level, which grants applications broad system access and requires Snap Store vetting.
---

(explanation-security-classic-confinement)=
# Classic confinement

Classic confinement is the most permissive level of {ref}`snap confinement <explanation-security-snap-confinement>`, equivalent to the full system access that traditional, unsandboxed packages have. Unlike strict confinement, classic confinement allows a snap to access the host system directly.

Classic confinement has a very high maintenance cost. Since classic snaps are not isolated from the host system, developers must ensure that all binaries and libraries in their snap use the libraries, interpreters, and dependencies shipped in the snap rather than those in the host system. For details on crafting snaps with classic confinement, see [Classic confinement](https://ubuntu.com/docs/snapcraft/latest/explanation/classic-confinement/) in the Snapcraft documentation.

This page provides explanations and examples of what happens during installation and at runtime with snaps packaged using classic confinement.

## Rationale

One of the main drives behind the invention of snaps was to guarantee safe execution of software and mandate that packages abide by the principle of least privilege. The snap package format places the software in a sandbox, and snapd mediates all access to host system resources. By default, a snap is strictly confined, where it only has host access that's explicitly granted through the interface system.

Apps can be packaged as classic snaps for a variety of reasons. Primarily, this level of confinement is provided for apps that need access to arbitrary binaries on the host, which isn't possible when using strict confinement.

Apps packaged as classic snaps behave similar to software provided and installed through the host's package manager, like Aptitude (`apt`) or Red Hat Package Manager (`rpm`).

## Security

From a security standpoint, classic snaps are inherently riskier than standard snaps, as they lack the protections and guardrails offered by sandboxing. A malicious author could easily compromise a system by incorporating a compromising payload into a classic snap. And as Canonical finds is frequently the case, not all requests for classic confinement are necessary. Some authors misunderstand the snap build process, interfaces, or filesystem, and with some tweaking their snap is made to work without classic confinement.

Canonical must therefore audit and vet all classic snaps prior to distribution on any store. Without approval from the Store team, a classic snap can't be distributed. Please check the {ref}`review process and criteria <interfaces-process-for-aliases-auto-connections-and-tracks>` and the {ref}`classic confinement guidelines <interfaces-reviewing-classic-confinement-snaps>` to determine the eligibility and appropriateness of classic confinement.

Canonical only manages risk for its own infrastructure and channels. If a user obtains a classic snap through unofficial channels and they understand the risks, they can manually install it.

## Install-time process

When a classic snap is installed, _snapd_ will perform the following actions:

![Snap confinement at install time](https://assets.ubuntu.com/v1/35306066-confinement_02.png)

1. Mount the snap as a loopback device.

2. Skip the creation of the snap-specific private mount namespace.

3. Skip the configuration of the device cgroups.

4. Create a permissive AppArmor profile (which will be loaded in complain mode at runtime). The profile is stored under `/var/lib/snapd/apparmor/profiles`.

5. Create a permissive Seccomp profile (which will be parsed at runtime). The profile is stored under `/var/lib/snapd/seccomp/bpf` and will contain a `@unrestricted\n` entry.

## Runtime process

When a classic snap is executed on the host system, snapd will perform the following actions:

![Snap confinement at run time](https://assets.ubuntu.com/v1/d4018ec4-confinement_01.png)

1. snapd runs a sub-process called `snap-confine`, which is responsible for creating the necessary confinement for the snap (with the rules set during the installation process).

2. The [AppArmor](https://ubuntu.com/server/docs/security-apparmor) profile will be loaded in complain mode.

   This can be confirmed by running `apparmor_status`, which lists the relevant profiles in the complain section of the output, such as `snap.XXX.hook.configure` and `snap.XXX.snapcraft`.

3. For classic snaps, the permissive Seccomp profile will be parsed. This can be confirmed by running `grep Seccomp /proc/PID/status`, with the value of `0` indicating the process does not currently use any Seccomp filtering.

4. Load the dynamic library dependencies in the following order – staged packages, then `/snap/<base>` (with the relevant base specified in snap.yaml derived from the developer edited snapcraft.yaml).

   Classic snaps should be built with the `enable-patchelf` build attribute. In this scenario, the patched binaries ignore the host's default library directories (`/lib`, `/usr/lib` and their architecture-specific subdirectories), so the search ends at the snap and its base: a dependency that is missing from both is not found in the host's standard library locations. Classic snaps should not have a `$LD_LIBRARY_PATH` configured as part of their runtime environment.

   ```{note}
   For snaps on **base core22 or earlier** and built with the `enable-patchelf` build attribute, patched binaries have a fallback: a dependency that is missing from the snap and its base is looked up in the host through the system's `/etc/ld.so.cache`.
   ```

   With no `enable-patchelf` build attribute, staged binaries are left as built and resolve libraries like any program running on the host.

   For the build-time details, see [Classic confinement](https://ubuntu.com/docs/snapcraft/stable/explanation/classic-confinement/) in the Snapcraft documentation.

| Feature           | Strict                    | Classic                                    |
| ----------------- | ------------------------- | ------------------------------------------ |
| Mount namespace   | Private                   | None                                       |
| cgroups           | Yes                       | No                                         |
| AppArmor          | Enforce mode              | Complain mode                              |
| Seccomp           | Strict filtering          | No filtering                               |
| `LD_LIBRARY_PATH` | Depends                   | Empty                                      |
| Library loading   | Staged packages</br> Base | Staged packages</br> Base                  |
| Binary execution  | Staged packages</br> Base | Staged packages</br> Base</br> Host system |
