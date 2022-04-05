# Examples of delay variations

**Table of content**

- [Examples of delay variations](#examples-of-delay-variations)
    - [Satellite gateway](#satellite-gateway)
    - [Satellite terminals](#satellite-terminals)
        - [Example of satellite terminal delay variation for Iridium](#example-of-satellite-terminal-delay-variation-for-iridium)
        - [Example of satellite terminal delay variation for O3B](#example-of-satellite-terminal-delay-variation-for-o3b)

This page provides examples on how to use the [satellite delay](https://github.com/CNES/opensand/wiki/delay) feature in OpenSAND to emulate the delay in satellite constellations. Currently, templates are provided for [O3B](https://gitlab.cnes.fr/opensand/opensand/-/wikishttps://en.wikipedia.org/wiki/O3b_(satellite)) and [Iridium](https://gitlab.cnes.fr/opensand/opensand/-/wikishttps://en.wikipedia.org/wiki/Iridium_satellite_constellation).

The main idea is to provide a one-way-delay per terminal file delay and set a negligible delay on the gateway. 

## Satellite gateway

We recommend to set the `constant_delay.conf` parameter to 1ms on the delay in and out of the satellite gateway.

## Satellite terminals

The actual delay variations are applied on the satellite terminal file delay level. 
This example is suitable for one satellite terminal but can be duplicated for the several terminals that could be considered. 

### Example of satellite terminal delay variation for Iridium

The one-way-delay has been simulated with NS-2 by Amal Boubaker. A CBR source generates one packet every 30 seconds from a terminal located in the middle of the atlantique ocean to London.

<a href="/physical/link-characteristics/data/iridium-short.csv" download="iridium-short.csv">Download iridium short delay evolution</a>

![Iridium short](https://github.com/CNES/opensand/wiki/physical/link-characteristics/images/iridium-short.png)

### Example of satellite terminal delay variation for O3B

The one-way-delay has been simulated with NS-2 and shown in 'Revisiting elliptical satellite orbits to enhance the O3b constellation - Lloyd Wood, Yuxuan Lou, Opeoluwa Olusola'.

<a href="/physical/link-characteristics/data/o3b.csv" download="o3b.csv">Download O3B delay evolution</a>

![O3B](https://github.com/CNES/opensand/wiki/physical/link-characteristics/images/o3b.png)