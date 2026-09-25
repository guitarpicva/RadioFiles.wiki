## Abstract
ARCON is a utility which performs many of the functions of various radio remote control systems (RigCAT, FLRIG, Hamlib, etc.) by providing a service which may be directed to make radio control changes via a TCP socket.  The socket command list is short and simple, and is plain text.  This is in line with how the Hamlib rigctld program works.  Query commands also exist to get some information about the attached radio state as well.  By externalizing the radio device's model into an approachable end user text file, the program is quite small and light and does not require building implementations for dozens and dozens of radios for which the user will never have a need.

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
9) Frequency setting by VFO (if applicable on the hardware).

Not all radios will accommodate all of the above control functions.  Any functions which are not implemented are simply left blank when building the RSON file for the radio.

The TCP Server connectivity is not covered by TLS, so it is recommended to keep the remote radios in play on the local LAN or to use a managed tunnel such as ZeroTier.  The first iteration of ARCON will expect the radio and ARCON program to run on the same PC, so that the serially connected radios may readily be connected together.  TCP connectivity is enabled for radios which support it, such as CODAN, or for where Serial to TCP bridge software is in play.  This allows the user to have more flexible working arrangements with regard to radio hardware placement, and opens the door to remote operations.

## Planned expansion of command structures
The DStar radios which have a Fast Data function will be adding multiple commands to the future ARCON functionality.  That particular data set will be encapsulated in a "dstar":{} JSON object.

Other user created functions which can direct the radio device will be added via a "user_commands":{} object.  In this way future radios may be accommodated as well as allowing the programs which use ARCON to be modeled and impelemented quickly.

Obvious extensions to ARCON would be things like serially or TCP connected modems, switches, etc.  Each PHYSICAL connection must be met with an ARCON instance, unless and until ARCON is extended to encompass "on-the-fly" connectivity to devices based on the JSON model which has been read.

[Home](https://github.com/guitarpicva/RadioFiles/wiki)