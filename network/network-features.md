# Network features

This section describes all the network features of OpenSAND.

## LAN Interface

Data traffic transmitted in OpenSAND is exchanged between LAN network interfaces on terminals (system:terminal) and gateways (system:gateway). Network packets sent through this interfaces will be encapsulated into OpenSAND emulated satellite PDUs, and transmitted via the emulated satellite link. TODO links

OpenSAND is capable to support L3 (IP) and Ethernet (L2) connectivity.
In other words,  it can transmits user IP packets (IPv4 and IPv6) and user Ethernet frames over the emulated link, as well as IP over Ethernet.

## OpenSAND Exploitation

The type of network protocol to transmit via OpenSAND can be configured in the `Configuration` tab in the OpenSAND Manager. At the top left, in the `LAN adaptation` box, the user may choose between several schemes: TODO update

- Ethernet: Ethernet frames are transmitted over the satellite PDUs.
- IP: IP packets are transmitted over the satellite PDUs.
- IP+Ethernet: IP packets over Ethernet frames are transmitted over the satellite PDUs.

When launching the emulation, OpenSAND will automatically create the virtual interface (`opensand_tun` for IP encapsulation, and `opensand_tap` and `opensand_br` for Ethernet encapsulation), as well as the corresponding routes.

[[_TOC_]]

## External network

[IP](/physical/external-network/ip)

[Ethernet](/physical/external-network/ethernet)

## Advanced routing

[SARP](/physical/advanced-routing/sarp)

## Optimization

[QoS](/physical/optimization/qos)

[ROHC](/physical/optimization/rohc)