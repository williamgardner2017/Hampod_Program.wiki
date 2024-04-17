# Hampod Project Modes

## Introduction



## Context

The original Hampod consisted of several modes that allowed for features to be mapped to. The modes were different for each radio (since each contained their own set of features). Since the Hampod project uses Hamlib for the support of rigs, these modes had to be integrated together in a way that made sense. 

Currently there are 4 default modes: 
* Normal Mode
* Frequency Enter Mode
* DTMF Mode
* Configuration Mode 

Access to each of the default modes is positioned the same between keypads 

Open to be set to new modes

## Creating New Modes
In inorder to create a new mode, a .c file and a .h file need to be placed into the modes folder. There are a few requirements for these files (this could be better worded).
1) the file name must follow the format `\<name\>Mode.c` and `\<name\>Mode.h`
2) the c file must have `#include "\<name\>Mode.h"` at the top
3) the .h file must have `#include "Mode.h"`
4) a load mode function with the format `Mode* \<name\>Load()` must exist which creates and populates a Mode struct. Look at other existing modes for reference

## Limitations for Modes
* Modes files are able to include any other files in the system
* No files may include any Mode files other than Mode.h