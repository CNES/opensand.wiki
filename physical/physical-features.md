# Physical features

This section describes all the physical features of OpenSAND

**Table of content**

- [Physical features](#physical-features)
    - [Link characteristics](#link-characteristics)
    - [Radio Ressources](#radio-ressources)
    - [Fade Mitigation Techniques](#fade-mitigation-techniques)

## Link characteristics

This section describes how the delay and attenuation are used in OpenSAND. This section computes if packets have to be dropped depending on their SNR.

[Delay](https://github.com/CNES/opensand/wiki/delay): this page describes how the delay can be configured in OpenSAND, and describes all the available models.

[Attenuation](https://github.com/CNES/opensand/wiki/attenuation): this page describes how the attenuation can be configured in OpenSAND, and describes all the available models.

[Link budget](https://github.com/CNES/opensand/wiki/link-budget): this pages describes how the SNR is computed, and how to determine if a packet is corrupted and cannot be decoded because of transmission errors.

## Radio Ressources

This section describes how to configure a link.

[Carriers and categories](https://github.com/CNES/opensand/wiki/carriers-and-categories): this page describes how carriers are used in OpenSAND.

[Spots](https://github.com/CNES/opensand/wiki/spots): this page describes how spots are used in OpenSAND.

[Link capacity](https://github.com/CNES/opensand/wiki/link-capacity): this page describes how the link capacity is computed in OpenSAND.

## Fade Mitigation Techniques

This section describes how OpenSAND implements different Modulation and Coding schemes in order to adapt performances to different link conditions. 

[Modulation and coding](https://github.com/CNES/opensand/wiki/modulation-and-coding): this page gives an overview of how OpenSAND works and introduces the available techniques.

[ACM](https://github.com/CNES/opensand/wiki/acm): Adaptive Coding and Modulation

[VCM](https://github.com/CNES/opensand/wiki/vcm): Variable Coding and Modulation

[CCM](https://github.com/CNES/opensand/wiki/ccm): Constant Coding and Modulation