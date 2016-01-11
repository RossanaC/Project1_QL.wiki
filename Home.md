## The landing gear system
This case study is focus on a landing gear system, in charge of maneuvering landing gears and
the associated doors. The aim of the software, on which the system relies on, is twofold:
* Controlling hydraulic devices according to the pilot orders for setting mechanical devices
positions.
* Monitoring the system and informing the pilot in case of a malfunction.
Furthermore, timing constraints and both nominal and failure mode are fully described:
* Nominal mode: the system is handled digitally.
* Failure mode: the system is handled analogically.

### Requirements
The requirements of the case study are the following (we only consider the normal mode
functionalities):
* R11: when the command line is working, if the landing gear command handle has been
pushed DOWN and stays DOWN, then eventually the gears will be locked down and the
doors will be seen closed;
* R12: when the command line is working, if the landing gear command handle has been
pushed UP and stays UP, then eventually the gears will be locked retracted and the doors
will be seen closed ;
* R21: when the command line is working, if the landing gear command handle remains in
the DOWN position, then retraction sequence is not observed ;
* R22: when the command line is working, if the landing gear command handle remains in
the UP position, then outgoing sequence is not observed ;
* R31: when the command line is working, the stimulation of the gears outgoing or the
retraction electro-valves can only happen when the three doors are locked open ;
* R32: when the command line is working, the stimulation of the doors opening or closure
electro-valves can only happen when the three gears are locked down or up ;
* R41: when the command line is working, opening and closure doors electro-valves are
not stimulated simultaneously ;
* R42: When the command line is working, outgoing and retraction gears electro-valves
are not stimulated simultaneously ;
* R51: when the command line is working, it is not possible to stimulate the maneuvering
electro-valve (opening, closure, outgoing or retraction) without stimulating the general
electro-valve.

