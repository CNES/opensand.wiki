# Ethernet

[[_TOC_]]

When launching a simulation with Ethernet encapsulation, the routes added will be like the ones shown below. In this example (ST3), `192.168.19.0/24` corresponds to the ST1 LAN network, and `192.168.42.0/24` to the GW0 network. All of the traffic to these networks is routed via the emulated OpenSAND interface `opensand_br`. The MAC addresses of the `opensand_tap` interface will be used by the [[opensand:emulated_satcom_features:network:sarp:index|SARP table]] to route the packets to the correct terminal.

In this case, two virtual interfaces are created: `opensand_br`, a virtual bridge, and `opensand_tap`, a TAP virtual interface. The bridge has an IP address corresponding to the terminal/gateway LAN network.

## OpenSAND Software Design

The interface between network packets received on the LAN interface, and the lower blocks of OpenSAND is performed by the Lan Adaptation Block. On start, the block will initialize the virtual interfaces depending on the type of adaptation used (IP or Ethernet).

During emulation, the Lan Adaptation block will read packets arriving to said interface, and encapsulate them into NetPacket objects. The NetPackets are inserted into bigger containers, named NetBursts, which are sent to the lower block (Encapsulation block). In an analogue way, packets received from the lower block will be de-encapsulated, and sent via the interface. For GWs, that route packets between terminals in transparent mode, the packet forwarding is also performed in this block.

The Lan Adaptation block uses Lan Adaptation Plugins to handle the encapsulation/de-encapsulation of packets. Two plugins are available in OpenSAND: IP (which handles both IP version 4 and version 6), and Ethernet.

Default routes, on the other hand, are added by the OpenSAND Daemon, which obtains the needed IP addresses using Avahi.
