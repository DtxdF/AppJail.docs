AppJail can attach jails to a bridge as if they were ports of a VLAN-aware switch. This is
built on top of the VLAN filtering support of `if_bridge(4)` and is exposed through the
`tagged` and `untagged` options in `appjail-quick(1)`, which complement the `bridge` option.

!!! note

    The examples in this document assume FreeBSD 15.0 or later, where `if_bridge(4)` has
    full VLAN support: a single bridge can carry all your VLANs, and IP addresses must be
    assigned to the bridge itself (or to a `vlan(4)` interface on top of it), not to its
    member interfaces. Older releases use a different VLAN filtering implementation, so
    you may need to adapt the examples. Assigning an IP address to a bridge member is
    deprecated and will be unsupported in FreeBSD 16.

## VLAN filtering

A bridge works like a switch, and by default no access control is enabled: any member may
participate in any VLAN. When VLAN filtering is enabled using the `vlanfilter` option,
each member has:

* An **untagged VLAN ID**: incoming untagged frames are assigned to this VLAN, and frames
  in this VLAN leave the port untagged. This is equivalent to an *access* port.
* A **tagged VLAN access list**: the port can send and receive tagged frames for any VLAN
  in this list. This is equivalent to a *trunk* port.

The bridge inserts or removes 802.1Q tags as needed when forwarding frames between members,
so access and trunk ports can coexist on the same bridge.

Traffic sent to or from the host is not assigned to a VLAN by default. To allow the host
itself to communicate on a VLAN, configure a `vlan(4)` interface on top of the bridge, as
shown below.

AppJail enables VLAN filtering automatically when it creates a bridge and you use `tagged`
or `untagged`. Existing bridges are not modified: if the bridge already exists and does not
have the `VLANFILTER` flag, the jail will fail to start. That is why the host setup below
enables it from `rc.conf(5)` when the bridge is created at boot.

## The tagged and untagged options

The syntax is:

* `tagged=<interface>:<vlan-set>`
* `untagged=<interface>:<vlanid>`

`interface` is one of the interfaces specified in the `bridge` option. For `epair`
interfaces you must use the host-side name, that is, `sa_<name>`, because it is the
interface that gets attached to the bridge. For `iface:` members, use the interface name
itself.

These options complement `bridge`: they have no effect if `bridge` is not specified or if
the interface does not match a member when `bridge` is processed. Both can be specified
multiple times (once per interface) and can even be combined on the same interface.

A VLAN ID is a number between `1` and `4094`. A VLAN set can be a single VLAN ID, a range
(e.g. `20-30`), a comma-separated list that may include ranges (e.g. `10,20-30`), `all`
(every possible VLAN) or `none` (an empty set).

!!! note

    VLAN options are only applied when the interface is added as a member of the bridge.
    Interfaces that are already members, such as the uplink added from `rc.conf(5)` in
    the examples below, are not reconfigured, so their VLAN configuration must come from
    `rc.conf(5)` itself.

## Preparing the host

The bridge is a host resource, so the natural place to define it is `rc.conf(5)`: this
way it exists at boot, before any jail starts, with VLAN filtering enabled and the host
already participating in the VLAN. The following example creates `bridge0` with the
physical interface `em0` as the uplink, using VLAN `100`:

**/etc/rc.conf**:

```
cloned_interfaces="bridge0"
ifconfig_em0="up"
ifconfig_bridge0="vlanfilter addm em0 untagged 100 up"
vlans_bridge0="100"
ifconfig_bridge0_100="inet 192.168.0.181/24"
defaultrouter="192.168.0.1"
```

* `cloned_interfaces` creates `bridge0` at boot.
* `em0` is the physical uplink. It must be up and, on FreeBSD 15 or later, it must not
  have an IP address assigned, since it will be a member of the bridge.
* `vlanfilter` enables VLAN filtering, and `addm em0 untagged 100` adds the uplink as an
  access port in VLAN `100`, so untagged traffic coming from the physical network is
  classified into VLAN `100`. **No managed switch is required**: the VLAN only exists
  inside the bridge.
* `vlans_bridge0` creates `bridge0.100`, a `vlan(4)` interface on top of the bridge.
  Host traffic is untagged by default, so this is how the host itself participates in
  VLAN `100`, and `ifconfig_bridge0_100` assigns its IPv4 address.
* `defaultrouter` is the router on the physical network.

!!! note

    The static address and the default router above (and the jail addresses used in the
    examples below) are illustrative: adapt them to your environment. If your network
    uses DHCP, set `ifconfig_bridge0_100="DHCP"` and omit `defaultrouter`.

Reboot to apply the changes, or run `service netif start` and `service routing restart`.

!!! tip

    AppJail can also create the bridge on demand with VLAN filtering enabled when it does
    not exist (the shared bridge, `SHARED_BRIDGE`, if you omit the `bridge:` suboption).
    However, defining it in `rc.conf(5)` guarantees it exists at boot and allows the host
    to join the VLAN through a `vlan(4)` interface, which would not be possible at boot
    if the bridge is created later by AppJail.

## Untagged VLAN

An untagged member behaves like an access port: the jail sees a plain Ethernet interface
and does not need to know anything about VLANs. Since the uplink is also an access port
in the same VLAN, frames are delivered untagged to the jail and the 802.1Q tags never
leave the bridge.

```sh
appjail quick jvlan start overwrite=force \
    bridge="v100 bridge:bridge0" \
    untagged="sa_v100:100" \
    ifconfig="sb_v100:inet 192.168.0.202/24" \
    macaddr="sb_v100:static" \
    defaultrouter="192.168.0.1"
```

* `bridge="v100 bridge:bridge0"` creates the epair `s[ab]_v100` and attaches `sa_v100`
  to the existing `bridge0`.
* `untagged="sa_v100:100"` assigns VLAN `100` to the host side of the epair, the same
  VLAN as the uplink.
* The jail configures its IPv4 address directly on `sb_v100`; no `vlan(4)` interface is
  needed inside the jail.
* `macaddr` is optional, but `static` derives a predictable MAC address from the jail
  name, which is useful for DHCP reservations or firewall rules on your router.
* `defaultrouter` configures the default route persistently in the jail's `rc.conf(5)`.

```console
# appjail cmd jexec jvlan ping -c4 192.168.0.1
PING 192.168.0.1 (192.168.0.1): 56 data bytes
64 bytes from 192.168.0.1: icmp_seq=0 ttl=64 time=0.512 ms
64 bytes from 192.168.0.1: icmp_seq=1 ttl=64 time=0.498 ms
...
```

## Tagged VLAN

A tagged member behaves like a trunk port: frames keep their 802.1Q tags when travelling
between the bridge and the jail, and the jail uses `vlan(4)` interfaces to handle them.
This is useful when a jail must participate in several VLANs, for example a monitoring
jail. The host setup is the same as above.

The jail needs a `vlan(4)` interface to remove and insert the tags. Rather than
configuring it manually, the `sysrc` option sets `rc.conf(5)` variables in the new jail,
so the VLAN is created by `rc(8)` every time the jail boots:

```sh
appjail quick jtag start overwrite=force \
    bridge="t100 bridge:bridge0" \
    tagged="sa_t100:100" \
    sysrc="vlans_sb_t100=100" \
    sysrc="ifconfig_sb_t100_100=inet 192.168.0.202/24" \
    ifconfig="sb_t100:up" \
    macaddr="sb_t100:static" \
    defaultrouter="192.168.0.1"
```

* `sa_t100` is added with `tagged 100`, so frames in VLAN `100` are delivered with their
  tags to `sb_t100` inside the jail, which is brought up by the `ifconfig` option.
* `sysrc="vlans_sb_t100=100"` makes `rc(8)` create `sb_t100.100` at boot, and
  `sysrc="ifconfig_sb_t100_100=..."` assigns its IPv4 address. Both entries persist
  across restarts, so no manual steps are needed after creation.


!!! tip

    The `vlans_<interface>` mechanism names the resulting interface `<interface>.<vlanid>`,
    and interface names are limited to 15 characters. Keep epair names short enough
    (e.g. `t100` produces `sb_t100.100`), or use the `sysrc` option to set
    `cloned_interfaces` and `create_args_<name>` inside the jail to choose a custom name
    for the `vlan(4)` interface.

## Multiple VLANs

Because `tagged` and `untagged` are per-interface options, a jail can have members in
different VLANs:

```sh
appjail quick jmulti start overwrite=force \
    bridge="net10 net20 bridge:bridge0" \
    untagged="sa_net10:10" \
    untagged="sa_net20:20" \
    ifconfig="sb_net10:inet 192.168.10.2/24" \
    ifconfig="sb_net20:inet 192.168.20.2/24"
```

Each epair is an access port in a different VLAN, so both networks are isolated from each
other inside the same bridge. The host can join them by extending its `rc.conf(5)`:

```
vlans_bridge0="10 20 100"
ifconfig_bridge0_10="inet 192.168.10.1/24"
ifconfig_bridge0_20="inet 192.168.20.1/24"
```

You can also combine both options on the same interface, e.g.
`untagged="sa_foo:51" tagged="sa_foo:15,51"`: untagged frames are assigned to VLAN `51`,
while VLANs `15` and `51` can also travel with their tags, and the jail decides which
ones to handle with `vlan(4)` interfaces. To trunk every VLAN, use `tagged="sa_foo:all"`;
to explicitly set an empty tagged set, use `none`.

!!! warning

    Only pass the VLANs a jail actually needs. `tagged=all` gives the jail access to every
    VLAN present on the bridge. Keep in mind that the enforcement point is the bridge's
    VLAN access list, not the jail: a VNET-enabled jail can create any `vlan(4)` interface
    it wants, but the bridge will drop frames for VLANs that are not allowed on its port.

!!! warning

    As with any bridge, if you use a packet filter on the host you should set at least
    `net.link.bridge.pfil_member` and `net.link.bridge.pfil_bridge`, and depending on your
    needs, `net.link.bridge.pfil_onlyip` to `0`. Read `if_bridge(4)` and the Bridges
    section for details.

---

**See also**:

* [Bridges](intro.md)
