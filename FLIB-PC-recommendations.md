This is a list of minimum requirements and recommendations for a FLIB readout PC. 
Note that these are mostly recommendations I would also give for buying any other PC.
For systems currently in use in readout setups, see also [this list](https://cbm-wiki.gsi.de/foswiki/bin/view/DAQ/FlibV1List) (requires non-public login).

Absolute minimum requirements:

  - 64-bit CPU
  - 16 GiB DDR3 memory
  - 1 PCIe 8x gen2 slot to install the FLIB\*

Recommended minimum configuration:

  - up-to-date Intel Xeon CPU
  - at least 32 GB DDR3 memory (or at least 2 GB per core)
  - 1 PCIe 8x gen2 slot to install the FLIB\*
  - any SSD
  - IPMI or any other remote control feature

Please note that the amount and performance of storage needed (i.e., HDD, SSD, ...) strongly depends on your setup (i.e., number of connected links, link utilization, ...). One CBMnet link can produce ~250 MB/s. The absolute maximum data rate a FLIB can produce is ~2 GB/s.

\*: Please see the FLIB Installation Guide (https://code.compeng.uni-frankfurt.de/documents/7) for more information on electrical and mechanical considerations of installing the FLIB.