# Reference

The latest draft in Oct 2018 was [draft-hc-17](https://raw.githubusercontent.com/wiki/openschc/doc/draft-ietf-lpwan-ipv6-static-context-hc-17-ref.txt)

This algorithm is for the IETF103 Hackathon code (i.e. ACK-on-Error mode, Profile and First Scenario as defined [here](https://github.com/openschc/doc/wiki/IETF-103-Hackathon-LPWAN)).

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

# Fragmenter algorithm

* First the packet is cut a list of tiles same size  (according to Layer2)
* Each tile is assigned a unique tuple (tile number, window number) as described in the [-17 draft](https://tools.ietf.org/html/draft-ietf-lpwan-ipv6-static-context-hc-17#section-8.4.3), ACK-on-Error mode.

* Data structures:
  * List of tiles that need to be sent (List1)
  * List of tiles that have been sent but not acknowledged (List2) <- not necessary? Comment by DB: I think it is not necessary. Tiles belonging to windows that are entirely received will never be acknowledged.
  * [(window number, tile number, tile), .... ] -> datatructure in List1 and List2


* Running:
  * when the fragmenter decides to send a SCHC fragment message:
     * it needs to decide the maximum number of tiles according to Layer2 current MTU
     * it needs to decide which tiles to send -> N. Simple algorithm:
       * take the "first" tile that need to be sent from (List1)
       * compute the "last" tile that is useful to be sent in the MTU (i.e. the last one in List1 and within N)
     * Q: can the all-1 be sent with tile or not? 
       * when there is still an unique tile to send, and there is enough room for MIC + the remaining tile -> send with a tile
  * comment by DB: how are ACKs taken into account? I guess List1 is updated with tiles that are reported missing at the receiver.
  * comment by DB: what is the termination condition?   


## Reassembler side:

* Data structures:
  * List of tiles (List1) : [(window number, tile number, tile), ... ]
  * List of windows (List2) ???
  * pending MIC + bytes-after-MIC

* When receiving a SCHC fragment message:
  * if it is not an all-1
    * get a list of tiles (with window number and tile number) and put in List1 (and List2 ???)
    * check if something was lost based on received window number, tile number and List1 (depends on Profile) - see CheckContiguous below
  * if it is an all-1
    * store the pending MIC + bytes-after-MIC
    * CheckContiguous: check if (window number, tile number) in List1 are contiguous (algo:  take window size, and last window number from all-1 message; and check if something is missing)
      * if true: try to check the MIC
         * if MIC OK -> next step, everything fine
         * if MIC not OK -> see the draft (send ACK)
      * if false:
         * see the draft (send ACK)

