(interfaces-desktop-launch-interface)=
#  desktop-launch interface

The `desktop-launch` interface allows {ref}`strictly confined <explanation-security-snap-confinement>` snaps to identify and launch desktop applications in (or from) other snaps.


## Developer details

**{ref}`Auto-connect <explanation-interfaces-interface-auto-connection>`**: no</br>
**{ref}`Super-privileged <reference-operations-interfaces-super-privileged-interfaces>`**: yes</br>

(interfaces-desktop-launch-interface-endpoint-access)=
### Endpoint access permissions

<ul>
<li>/v2/snaps/{name}</li>
<li>/v2/snaps</li>
<li>/v2/icons/{name}/icon</li>
</ul>


Requires snapd version _2.52+_.

(interfaces-desktop-launch-interface-code)=
### Code examples

The source code for this interface is in the *snapd* repository:
<https://github.com/canonical/snapd/blob/master/interfaces/builtin/desktop_launch.go>

