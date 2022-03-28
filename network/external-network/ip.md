# IP

[[_TOC_]]

In IP configuation, the GW and ST entities receive IP packets from workstations. Workstations are then on different subnetworks and routes have to be set to deliver packets to destination.

## IP network without VLAN

![IP network without VLAN](/network/external-network/images/ip_without_vlan.png)

This configuration allows to deploy OpenSAND with an IP configuration. No VLAN are present in this configuration, and no [QoS](/network/optimization/qos) can be done in this case. Ethernet frames on OpenSAND are default IPv4 frames (Ethertype = 0x0800). Detailled presentation of this configuration is given here:

[[IP network without VLAN|/../blob/dev-configurations/opensand-network/opensand_cli/ip/README.md]]

## IP network with one default VLAN

![IP network with one default VLAN](/network/external-network/images/ip_with_vlan.png)

This configuration allows to deploy OpenSAND with an IP configuration. A default VLAN is present in this configuration, allowing to perform [QoS](/network/optimization/qos) on OpenSAND. Ethernet frames on OpenSAND are VLAN tagged frames (Ethertype = 0x8100, IEEE 802.1Q). Detailled presentation of this configuration is given here:

[[IP network with one default VLAN|/../blob/dev-configurations/opensand-network/opensand_cli/ip_vlan/README.md]]
