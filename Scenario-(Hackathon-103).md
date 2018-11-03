The initial code in `openschc/src` is a mere very short skeleton, that will be fleshed out during the hackathon. 

* Two "nodes" are running with simulation time
* Each "node" is actually a SCHCProtocol instance with SimulLayer2 instance.
* The SimulLayer2 of the nodes are connected to each other so that one node sending a packet, results in the other node receiving the packet.
* One of the node sends initially a packet (with content XXX)
* Every time one node receives a packet, it appends one byte and send it back, until a fixed size is reached.

The scenario, the scheduler API and the method sequence diagrams are represented in the following figure:

![-](Design/simple-scenario-sequence.svg)
