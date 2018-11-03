# Reference

The latest draft in Oct 2018 was [draft-hc-17](https://raw.githubusercontent.com/wiki/openschc/doc/draft-ietf-lpwan-ipv6-static-context-hc-17-ref.txt)


***

```509    A packet (e.g. an IPv6 packet)
510             |                                           ^
511             v                                           |
512    +------------------+                      +--------------------+
513    | SCHC Compression |                      | SCHC Decompression |
514    +------------------+                      +--------------------+
515             |                                           ^
516             |   If no fragmentation (*)                 |
517             +-------------- SCHC Packet  -------------->|
518             |                                           |
519             v                                           |
520    +--------------------+                       +-----------------+
521    | SCHC Fragmentation |                       | SCHC Reassembly |
522    +--------------------+                       +-----------------+
523          |     ^                                     |     ^
524          |     |                                     |     |
525          |     +-------------- SCHC ACK -------------+     |
526          |                                                 |
527          +-------------- SCHC Fragments -------------------+
528
529            SENDER                                    RECEIVER
534
535          Figure 3: SCHC operations at the SENDER and the RECEIVER
```

***

# Design for the Algorithms

* How do you select a compression/fragmentation rule?
 
* How do you adapt to Layer 2: losses, MTU change?

***



