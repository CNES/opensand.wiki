# Quality of Service (QoS)

[[_TOC_]]

Quality of Service (QoS) can be achieved for some configurations of OpenSAND:

- [IP network with one default VLAN](https://gitlab.cnes.fr/opensand/opensand/-/wikis/network/external-network/ip#ip-network-with-one-default-vlan)
- [Ethernet network with several VLAN, can ping bridge interface](https://gitlab.cnes.fr/opensand/opensand/-/wikis/network/external-network/ethernet#ethernet-network-with-several-vlan-can-ping-bridge-interface)
- [Ethernet network with several VLAN, cannot ping bridge interface](https://gitlab.cnes.fr/opensand/opensand/-/wikis/network/external-network/ethernet#ethernet-network-with-several-vlan-cannot-ping-bridge-interface)

For these configurations, QoS is based on the PCP field of the [802.1Q](https://gitlab.cnes.fr/opensand/opensand/-/wikishttps://en.wikipedia.org/wiki/IEEE_802.1Q) header of frames.
The PCP field uses 3 bits, thus 8 different priorities can be assigned to the frames, the default one being priority zero (Best Effort).

Scripts are given in the QoS-capable configurations to allow a mapping between IP fileds (ToS, DSCP, adresses, ports, etc.) and PCP priorities. Complete explaination of these scripts is given alongside the Makefiles, for example here for [the IP configuration](https://gitlab.cnes.fr/opensand/opensand/-/blob/master/opensand-network/opensand_cli/ip_vlan/README.md).
