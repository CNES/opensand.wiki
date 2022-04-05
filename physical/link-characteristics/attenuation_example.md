# Examples of signal attenuation

**Table of content**

- [Examples of signal attenuation](#examples-of-signal-attenuation)
    - [Rail channel with 3 meters antenna](#rail-channel-with-3-meters-antenna)
    - [Rail channel with 2 meters antenna](#rail-channel-with-2-meters-antenna)
    - [Suburban LMS channel](#suburban-lms-channel)

This page provides examples on how to use the [signal attenuation](https://github.com/CNES/opensand/wiki/attenuation) feature in OpenSAND to emulate various systems.  

## Rail channel with 3 meters antenna

This scenario represents the case where a 3-meters antenna is put on a train.
The system exploits the VL-SNR headers of the DVB-S2X standard to transmit data. 
The operating point for the link budget is set to C/N=0 dB. 
This results in a required a MODCOD of QPSK2/9 for a normal frame then composed of 3600 bytes.
3000 frames are simulated.

<a href="/physical/link-characteristics/data/errorframes_qpsk_2_9_0db_snr_canalferro_3m_converted.csv" download="errorframes_qpsk_2_9_0db_snr_canalferro_3m_converted.csv">Download rail channel with 3 meters antenna</a>

![Rail channel with 3 meters antenna](https://github.com/CNES/opensand/wiki/physical/link-characteristics/images/errorframes_qpsk_2_9_0db_snr_canalferro_3m.png)

These results have been obtained with CNES SMILE project. The traces format has been adaptated by Bastien Tauran with CNES R&T funding. 

## Rail channel with 2 meters antenna

This scenario represents the case where a 2-meters antenna is put on a train.
The system exploits the VL-SNR headers of the DVB-S2X standard to transmit data. 
The operating point for the link budget is set to C/N=8 dB. 
This results in a required a MODCOD of QPSK7/15 for a short frame then composed of 1890 bytes. Note that this MODCOD is not defined for VL-SNR mode, but it is used here to have both correct spectral efficiency and strong header for synchronization.
12500 frames are simulated.

<a href="/physical/link-characteristics/data/errorframes_qpsk_7_15_8db_snr_canalferro_2m_converted.csv" download="errorframes_qpsk_7_15_8db_snr_canalferro_2m_converted.csv">Download rail channel with 2 meters antenna</a>

![Rail channel with 2 meters antenna](https://github.com/CNES/opensand/wiki/physical/link-characteristics/images/errorframes_qpsk_7_15_8db_snr_canalferro_2m.png)

These results have been obtained with CNES SMILE project. The traces format has been adaptated by Bastien Tauran with CNES R&T funding. 

## Suburban LMS channel

This scenario represents the case of a mobile users on a LMS channel.
The system exploits the VL-SNR headers of the DVB-S2X standard to transmit data. 
The operating point for the link budget is set to C/N=15 dB. 
This results in a required a MODCOD of QPSK11/45 for a short frame then composed of 990 bytes. Note that this MODCOD is not defined for VL-SNR mode, but it is used here to have both correct spectral efficiency and strong header for synchronization.
10000 frames are simulated.

<a href="/physical/link-characteristics/data/errorframes_qpsk_11_45_15db_snr_canallmssub_converted.csv" download="errorframes_qpsk_11_45_15db_snr_canallmssub_converted.csv">Download suburban LMS channel</a>

![Suburban LMS channel](https://github.com/CNES/opensand/wiki/physical/link-characteristics/images/errorframes_qpsk_11_45_15db_snr_canallmssub.png)

These results have been obtained with CNES SMILE project. The traces format has been adaptated by Bastien Tauran with CNES R&T funding.
