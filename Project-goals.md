# Design implementation
* Use only low cost COTS components for RF receiving and transmitting, and signal processing.
* Combine features of existing radio direction finding approaches to achieve high accuracy (i.e. RSS, AOA, TDOA, and multi-frequency ranging PDOA) without the introduction of ASICs or other high-cost devices (e.g. FPGAs) and that compensates for shortcomings of COTS components
* Design an on-animal transmitter that does not exceed 0.15g, and with reasonable lifespan (potentially achieved with the use of energy harvesting)
* Minimize power consumption of base-stations and implement energy harvesting to avoid the need for mains power
* Create a completely open-source implementation in both hardware and software design
# Specific field applications. System should ultimately be able to:
* Track the locations to within 5 m of ~50 young Florida scrub-jays as they prospect for territorial vacancies (i.e. spatial scale ~ 5 km on a side) in open scrub habitat. 1 location estimate per animal per 10 minutes. Maximum on-animal transmitter mass: 3.8 g
* Track the locations to within 5 m of ~20 male red-backed fairy-wrens engaging in extra-territorial forays (i.e. spatial scale of ~ 2 km on a side) in an uncluttered Australian field habitat. 1 location estimate per animal per 1 minute. Maximum on-animal transmitter mass: 0.45 g
* Track the locations to within 2 m of ~50 field mice in an uncluttered outdoor enclosure (~100 m on a side). 1 location estimate per animal per 1 minute. Maximum on-animal transmitter mass: 0.95 g
* Track locations to within 2m of ~20 interacting hermit hummingbirds on an extremely fine spatial scale (i.e. within a lek ~ 150 m on a side), in a dense tropical rainforest, and while maintaining transmitter weight below 0.15g. 1 location estimate per animal per 10 seconds. Maximum on-animal transmitter mass: 0.15 g