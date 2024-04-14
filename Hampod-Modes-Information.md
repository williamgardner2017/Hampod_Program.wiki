# Hampod Project Modes

## Introduction



## Context

The original Hampod consisted of several modes that allowed for features to be mapped to. The modes were different for each radio (since each contained their own set of features). Since the Hampod project uses Hamlib for the support of rigs, these modes had to be integrated together in a way that made sense. 

Currently there are 4 default modes: 
* Normal Mode
* Frequency Enter Mode
* DTMF Mode
* Configuration Mode 

Acsess to each of the default modes is positioned the same between keypads 

Open to be set to new modes

## Creating New Modes

List of things to be done inorder to add in a new mode
1) Create a file with the following
   * A non-static function for creating the Mode struct for the mode
   * A function that handles the key presses for the command 
   * A free function that is placed within said Mode struct to free it //May be removed

2) Go to the ModeRounting file and do the following
   * increment the modeCount by 1
   * add in a new case to the bottom of the getModeFromSelection() that follows the pattern of the other existing modes