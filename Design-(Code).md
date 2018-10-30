# Design of the code

***

## Software Environment

* Language: the code is in Python, targetting:
  * micropython (for LoPy-type of devices)
  * Python 3 (on server/desktop) 

* Usage: the main usage of openschc, is expected to be akin to a library, encapsulating the inner protocol details (a model is maybe Python [http.server](https://docs.python.org/3/library/http.server.html) ? )
 * Concurrency: 
   * The initial design is to have the event loop would be outside the library:
     * TENTATIVE: Abstracting external scheduler through callbacks
     * TENTATIVE: maybe provide a asyncio-like interface (uasyncio)

***

## TENTATIVE DESIGN (in construction)

Starting from Laurent's Toutain class design, the classes would be:

* ``RuleManager``
  * Description: Rule manager manage a list of rules both for compression/decompression and Fragmentation/Reassembly
  * ``addRule(rule)``: Take a JSON rule and store it
  * ``findRuleFromID(id)``: return the JSON structure corresponding to the ID
  * ``findRuleFromHeader(HdR)``: return ruleID corresponding to an header description
  * ``findRuleFromFrag(mode, length)``: return fragmentation ruleID from characteristics (mode: no reliable, reliable) packet size

* ``Parser``
  * Description: take a binary structure and return a list of field.name and values (_should contain a field descriptions_)
  * `` parser(packet, direction)``: direction can be "up" or "down"

* ``Compressor``
  * Description: apply compression rules, return compression residue
  * ``apply(header_description, ruleID, direction)``
  * CA: ``CA_not_sent``, ``CA_value_sent``, ``CA_matching_sent``, ``CA_LSB``

* ``Decompressor``
  * Description: construct original header from residue and ruleID
  * ``apply(residue, ruleID, direction)``
  * DA: ``DA_not_sent``, ``DA_value_sent``, ``DA_matching_sent``, ``DA_LSB``

* ``Fragmentation``
  * Description: cut a buffer of bits regarding a ruleID and run teh state machine for the specific fragmentation behavior. Must specify tiles side
  * ``apply(bitbuffer, ruleID)``
  
* ``Defragmentation``
  * Description: state machine that regroups several fragments to form a SCHC packet

* ``Packet Sniffer``, ``Packet Sender``, ``Orchestrator``, ``LPWAN send``, ``LPWAN receive``, ``bitbuffer``
