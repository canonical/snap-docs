(interfaces-netlink-audit-interface)=
#  netlink-audit interface

The `netlink-audit` interface allows access to the kernel part of the Linux Audit Subsystem through Netlink.

See also {ref}`netlink-driver <interfaces-netlink-driver-interface>` and {ref}`netlink-connector <interfaces-netlink-connector-interface>`.


## Developer details

**Auto-connect**: no

Requires snapd version _2.26+_.

<h3 id='heading-code'>Code examples</h3>

The snap of the [usbtop](https://github.com/ogra1/usbtop) kernel module, used to monitor the bandwidth of USB buses and devices, uses the _netlink-audit_ interface:
[https://github.com/ogra1/usbtop/blob/master/snap/snapcraft.yaml](https://github.com/ogra1/usbtop/blob/3743b5a55e6df70e6dd95292121279f1013ba570/snap/snapcraft.yaml#L50)


The source code for this interface is in the *snapd* repository:
<https://github.com/canonical/snapd/blob/master/interfaces/builtin/netlink_audit.go>

