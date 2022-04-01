# Physical features

This section describes all the physical features of OpenSAND

[[_TOC_]]

## Link characteristics

This section describes how the delay and attenuation are used in OpenSAND. This section computes if packets have to be dropped depending on their SNR.

[Delay](https://gitlab.cnes.fr/opensand/opensand/-/wikis/physical/link-characteristics/delay): this page describes how the delay can be configured in OpenSAND, and describes all the available models.

[Attenuation](https://gitlab.cnes.fr/opensand/opensand/-/wikis/physical/link-characteristics/attenuation): this page describes how the attenuation can be configured in OpenSAND, and describes all the available models.

[Link budget](https://gitlab.cnes.fr/opensand/opensand/-/wikis/physical/link-characteristics/link-budget): this pages describes how the SNR is computed, and how to determine if a packet is corrupted and cannot be decoded because of transmission errors.

## Radio Ressources

This section describes how to configure a link.

[Carriers and categories](https://gitlab.cnes.fr/opensand/opensand/-/wikis/physical/radio-ressources/carriers-and-categories): this page describes how carriers are used in OpenSAND.

[Spots](https://gitlab.cnes.fr/opensand/opensand/-/wikis/physical/radio-ressources/spots): this page describes how spots are used in OpenSAND.

[Link capacity](https://gitlab.cnes.fr/opensand/opensand/-/wikis/physical/radio-ressources/link-capacity): this page describes how the link capacity is computed in OpenSAND.

## Fade Mitigation Techniques

This section describes how OpenSAND implements different Modulation and Coding schemes in order to adapt performances to different link conditions. 

[Modulation and coding](https://gitlab.cnes.fr/opensand/opensand/-/wikis/physical/fade-mitigation-techniques/modulation-and-coding): this page gives an overview of how OpenSAND works and introduces the available techniques.

[ACM](https://gitlab.cnes.fr/opensand/opensand/-/wikis/physical/fade-mitigation-techniques/acm): Adaptive Coding and Modulation

[VCM](https://gitlab.cnes.fr/opensand/opensand/-/wikis/physical/fade-mitigation-techniques/vcm): Variable Coding and Modulation

[CCM](https://gitlab.cnes.fr/opensand/opensand/-/wikis/physical/fade-mitigation-techniques/ccm): Constant Coding and Modulation