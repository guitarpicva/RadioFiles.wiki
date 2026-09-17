## Abstract
ARCON is a utility which performs many of the functions of various radio remote control systems (RigCAT, FLRIG, Hamlib, etc.) by providing a service which may be directed to make radio control changes via a TCP socket.  The command list is short and simple, plain text.  Query commands also exist to get some information about the attached radio as well.

By using RSON files for each radio, the running ARCON instance is able to load a modified RSON file at will (while running) and reconfigure itself.  Old connectivity is torn down and new connectivity is built up.  Additionally, a completely different RSON file may be specified on the TCP command socket to load the data for a completely different radio.  Again, the connectivity is torn down and the new RSON file is read and the connectivity is built up.  Connections may be made via serial port or TCP socket to the radio.

## For the first release of ARCON
The primary control functions in plan are:
1) PTT ON
2) PTT OFF
3) PTT DATA (optional based on radio type)
4) Split VFO ON
5) Split VFO OFF
6) Move to VFO A
7) Move to VFO B
8) Mode change -- the suggested base set of modes are USB,LSB,AM,CW,DATA1,DATA2,DATA3.  The user may add custom mode names at will in the RSON file to enable custom or esoteric modes.  For instance, a user may wish to add modes LDATA1,LDATA2,LDATA3 to have LSB based DIGITAL mode switching.

Not all radios accommodate all of the above control functions.  Any functions which are not implemented are simply left blank when building the RSON file for the radio.

## Planned expansion of command structures
The DStar radios which have a Fast Data function will be adding multiple commands to the future ARCON functionality.  That particular data set will be encapsulated in a "dstar":{} JSON object.

Other user created functions which can direct the radio device will be added via a "user_commands":{} object.  In this way future radios may be accommodated as well as allowing the programs which use ARCON to be modeled and impelemented quickly.

[Home](https://github.com/guitarpicva/RadioFiles/wiki)  [RSON](https://github.com/guitarpicva/RadioFiles/wiki/RSON-Radio-File-Generation-Utility)