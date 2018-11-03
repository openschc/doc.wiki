# Quick links

| Rememberable link | https://tinyurl.com/lpwan-hackathon103 |
|-|-|
| Etherpad (live notes) | https://etherpad.tools.ietf.org/p/openschc |
| Code | https://github.com/openschc/doc/wiki/Code-and-Repositories |
| Tasks | https://github.com/openschc/doc/projects/1 |
| Scenario | Initial [Diagrams](https://raw.githubusercontent.com/wiki/openschc/doc/Design/simple-scenario-sequence.svg?sanitize=true) describing scenario and code structure |


# Logistics
This page is about LPWAN Hackathon Project occurring at the [IETF 103 Hackathon](https://www.ietf.org/how/runningcode/hackathons/103-hackathon/).

Details for our own logistics to be announced.

Remember to register to the hackathon: https://www.ietf.org/registration/ietf103/hackathonregistration.py

For other LPWAN activities at IETF 103 see also [LPWAN Summary Meeting](https://datatracker.ietf.org/meeting/103/materials/agenda-103-lpwan-00.txt).

***

# Objective and planning

Below are given some objectives, testings, scenarios, etc. already envisioned by some participation. Variations are welcome: the more hacking/testing, the meerier!

* **Objective**: one primary objective is to test the revised fragmentation mode with **ACK-on-error** introduced in SCHC draft-17. 

* **Testing**: the test will be primarily on through exchanging UDP packets. 
  * For interoperability (or just interacting with fellow participantS), one participant would set up and UDP receiver (defragmenter), and another would send UDP packets.
  * The UDP port will be 44048

* **Scenario**: The reference scenario would be with the following:
  * The reference "ACK on error" **SCHC fragmentation parameters** for the Hackathon are:
    * ruleID : 6 bits 
    * DTAG: 2 bits 
    * Window: 5 bits 
    * FCN: 3 bits 
    * The MIC will be the default MIC specified by the draft.

  * **Initial scenario**:
    * One tile of 30 byte will be sent on each fragment (this allows to have a header aligned on a byte boundary)
    * The fragmentation will wait for Ack after the transmission of all fragments. The reassembly has the possibility to send Ack after the reception of a All-1 frag or an Ack request (empty All-0).  

  * Improved scenario:
    * In a second step, we will be to send several tiles per fragment.

***

# Tools used in Hackathon

See: https://github.com/openschc/doc/wiki/Code-and-Repositories 


***

# Resources

## People's role in the SCHC work session at the IETF103 Hackathon
* Laurent Toutain (locally): inspirational guru, architect
* Cedric Adjih (locally): architect, lead developper
* Dominique Barthel (locally): draft exegete, tester

View the list of [registered IETF103 Hackathon Attendees](https://www.ietf.org/registration/ietf103/hackathonattendance.py?sortkey=3&login=)


