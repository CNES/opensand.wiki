# Volume Based Dynamic Capacity (VBDC)

[[_TOC_]]

Volume Based Dynamic Capacity (VBDC) is one of the types of allocation available in OpenSAND (consult the [DAMA](https://gitlab.cnes.fr/opensand/opensand/-/wikis/access/multiple-access/dama) page for more information).

VBDC is a dynamically requested by the terminal to the gateway. The terminal requests the required volume capacity (number of slots/bits needed) and emits a capacity request (using [SAC](https://gitlab.cnes.fr/opensand/opensand/-/wikis/access/signaling/sac) messages) to the NCC. The VBDC volume requests accumulate until the NCC allocates the requested  number of slots. 

The NCC processes the capacity request and allocates the capacity depending on the available resources (the allocated capacity may be smaller than the requested); the VBDC capacity is not guaranteed.

## OpenSAND exploitation

If a terminal is used configured to use DAMA (refer to the [DAMA](https://gitlab.cnes.fr/opensand/opensand/-/wikis/access/multiple-access/dama) page for more information), then it will use VBDC (up to the volume specified by `max_vbdc` in kbits) for the layer 2 FIFOs configured with access type `DAMA_VBDC`. The value of `max_vbdc` can be configured in the `dvb_rcs_tal` section of the terminal configuration, on the `Advanced Configurations` window.

By default, each terminal has a maximum Volume Based Dynamic Capacity of 55 kbits.

The VBDC computation on the terminal side is performed by an algorithm that can be chosen with the `dama_agent_algorithm` parameter, on the `dvb_rcs_tal` section of the terminal configuration. The default algorithm is `Legacy`.

**The algorithm RrmQos has not been exhaustively tested, and it is not guaranteed that it works properly on DVB-RCS2.**

**The parameter `cr_rule_output_fifo_only` which alters the method for calculating the VBDC requests is not implemented.**

### Probes

There are several probes that allow the user to inspect the VBDC allocations on the gateway:

- `STX_allocation.VBDC_allocation`: the VBDC allocation for the STX, in kbits.
- `Spot_X.NCC.VBDC.VBDC_allocated`: the total VBDC allocated for the Spot X, in kbits.
- `Spot_X.NCC.VBDC.VBDC_requested_capacity`: the total VBDC capacity requested on the Spot X, in kbits.
- `Spot_X.NCC.VBDC.VBDC_request_number`: the number of requests for VBDC for the Spot X.

The VBDC related probes available on each terminal are:

- `Allocation.Total`: the total allocation (including other types of allocations), in kbits/s.
- `Allocation.Remaining`: the total allocation (including other types of allocations) remaining, in kbits/s.
- `Request.VBDC`: the VBDC capacity requested, in kbits.

## OpenSAND software design

VBDC allocations are computed on the gateway by the DamaCtrl. They are the third type of allocation to be computed (after `CRA` and `RBDC`). New volume capacity requests are accumulated with previous, un-served requests from the same terminal. When allocating the capacity, the gateway evaluates the volume capacity requests from all terminals, sorted in decreasing size of volume request. It proceeds to allocate the capacity until there are either no more requests, or no capacity left. Un-served capacity requests are processed in the subsequent allocation loops. 

On the terminal, the `DamaAgent` is in charge of computing and generating the capacity requests according to its needs: the requested capacity is a function of the data at the input and output of the layer 2 FIFOs. The algorithm defining such function is implemented by different sub-classes of `DamaAgent`, depeding on the protocol used (DVB-RCS2 or DVB-RCS) and on the algorithm selected.
