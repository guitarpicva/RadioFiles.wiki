[RSON](https://github.com/guitarpicva/RSON.git) is a Qt6 based UI program which may be used to make a functional RSON file (JSON format) without having to manually write JSON.  It provides form fields and help information to help the user make these decisions.  Having all of the model data in one file which amounts to an object containing objects makes it valuable beyond [ARCON](https://github.com/guitarpicva/ARCON.git) as well.

The logic is that the data model for radio control should be able to cover the most valuable functions such as switching to VFO mode, setting operating frequency, setting operating mode, ptt on, ptt off, split on, split off.  The rest of the data covers formatting details, connectivity details to the radio device and various timeout parameters.  The hope is that users with various radios can be coached through making a valid RSON file for use with the [ARCON](https://github.com/guitarpicva/ARCON.git) radio control system.  Over time, the best RSON files for each radio type may be added to the guitarpicva/RadioFiles repository for anyone to use as a baseline.  The intention is to have a validated section for known working RSON files and a proposed section which can be validated by one or more users for promotion to the validated section.

The RSON utility takes an RSON filename as a command line parameter, or the user may load a saved RSON file from the local folder inside the application using the "Import RSON File" push button on the toolbar.

Once a new RSON configuration has been made, the Save button will write the proper JSON formatted data to the local folder inside the application.

With an opened RSON file, the utility will display a dialog with the value names and values printed (key/value pairs).

RSON Releases will be made for Linux (x64), RPi (aarch64) and Windows (x64).  MacOS release versions may be possible in the future but are very low priority.

[Home](https://github.com/guitarpicva/RadioFiles/wiki)