# Network features

**Table of content**

- [Network features](#network-features)
    - [LAN Interface](#lan-interface)
    - [OpenSAND Exploitation](#opensand-exploitation)
    - [External network](#external-network)
    - [Advanced routing](#advanced-routing)
    - [Optimization](#optimization)

This section describes all the network features of OpenSAND.

## LAN Interface

Data traffic transmitted in OpenSAND is exchanged between LAN network interfaces on [terminals](https://github.com/CNES/opensand/wiki/st) and [gateways](https://github.com/CNES/opensand/wiki/gw). Network packets sent through this interfaces will be encapsulated into OpenSAND emulated satellite PDUs, and transmitted via the emulated satellite link.

OpenSAND supports Ethernet (L2) connectivity.
In other words, it can transmits user Ethernet frames over the emulated link. Six configurations are available and are presented [gateways](https://github.com/CNES/opensand/blob/master/opensand-network/opensand_cli/README.md).

Each one is also quickly explained in the following subsections. They are summarized in the following table.

| Name                                                             | Frame type in LAN networks        | Frame type in OpenSAND network | QoS capable | VLANs in OpenSAND                           |
| :---------:                                                      | :---------:                       | :---------:                    | :---------: | :---------:                                 |
| IP network without VLAN                                          | IPv4 (0x0800)                     | IPv4 (0x0800)                  | No          | None                                        |
| IP network with one default VLAN                                 | IPv4 (0x0800)                     | 802.1Q (0x8100)                | Yes         | 1 default                                   |
| Ethernet network without VLAN                                    | IPv4 (0x0800)                     | IPv4 (0x0800)                  | No          | None                                        |
| Ethernet network with one default VLAN                           | IPv4 (0x0800)                     | 802.1Q (0x8100)                | No          | 1 default                                   |
| Ethernet network with several VLAN, can ping bridge interface    | 802.1Q (0x8100) and IPv4 (0x0800) | 802.1Q (0x8100)                | Yes         | 1 default + several VLANs for tagged frames |
| Ethernet network with several VLAN, cannot ping bridge interface | 802.1Q (0x8100) and IPv4 (0x0800) | 802.1Q (0x8100)                | Yes         | 1 default + several VLANs for tagged frames |

## OpenSAND Exploitation

Makefiles are available for each configuration to create the virtual interface (`opensand_tun` for IP encapsulation, and `opensand_tap` and `opensand_br` for Ethernet encapsulation), as well as the corresponding routes.

## External network

This section presents the six different configurations to use OpenSAND. Two of them use IP packets in input, and four of them Ethernet frames.

[IP](https://github.com/CNES/opensand/wiki/ip): usecase for incoming IP packets.

[Ethernet](https://github.com/CNES/opensand/wiki/ethernet): usecase for incoming Ethernet frames.

## Advanced routing

[SARP](https://github.com/CNES/opensand/wiki/sarp): this page explains the Satellite Address Resolution Protocol (SARP) mechanisms. 

## Optimization

[QoS](https://github.com/CNES/opensand/wiki/qos): this page explains how to perform Quality of Service in OpenSAND.

[ROHC](https://github.com/CNES/opensand/wiki/rohc): this page presents the Robust Header Compression module in OpenSAND.