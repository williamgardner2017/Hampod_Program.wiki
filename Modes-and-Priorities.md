# Modes
## Confirmed
* Normal Mode - Normal Mode is hardcoded to everything. This allows the user to jump between multiple other modes (e.g. frequency and DTMF mode). 
* Frequency Mode - Sets and gets the frequency of the rig. 
* DTMF Mode - A Kenwood Exclusive that will need to be implemented (unless Hamlib does not support it). 
* "Custom" Modes - A user can create their own custom mode to have unique functionality. 
## Other
* Bootup - More or less an edge case, bootup acts more like a window to gain access to the actual modes. It only happens once when turning on the rig. 
* Other original Hampod Modes - Priority modes in the "Confirmed section" are more important for the functionality. These will be confirmed for later. 

# Priority
* Normal, Frequency, DTMF - These are the most important as of now. More modes will be added later once these are implemented. The logic here is that once the base modes are implemented, the rest will be easy sailing. 