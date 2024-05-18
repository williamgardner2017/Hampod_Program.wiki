# Hampod Project Modes

## Introduction

This page attempts to provide any information regarding the modes for the Hampod Project. This includes information including: 
* What the modes are
* A list of currently implemented modes and what each does. 
* How to implement new modes into the Hampod. 

## Context
The Original Hampod consisted of several internal Modes of operation. The available Modes and how they were mapped differed for each radio both in terms of use and how to navigate to them.

The new Hampod still has internal Modes of operations but they have been redesigned to allow for easy expansion and addition of new modes along with easier navigation of modes.

_The original Hampod consisted of several modes that allowed for features to be mapped to. The modes were different for each radio (since each contained their own set of features). Since the Hampod project uses Hamlib for the support of rigs, these modes had to be integrated together in a way that made sense. _

By default, there are 5 modes:
* Normal Mode
* Frequency Enter Mode
* DTMF Mode
* Configuration Mode 
* Monitoring Mode

The Software for the Hampod has all the user interface it currently needs to function as intended. This includes a standardized navigation menus, the ability to load up any radio that is supported by Hamlib when turning on the Hampod, allowing users to create and load up save files to be able to quickly load in radios and set up their preferred configs setting and Hotkeys, a system to navigate through the different modes, and a hotkey system that allows for users to bypass the mode navigation and go directly to a pre-selected mode. 
Currently four modes have been created, Normal, DTMF, Frequency enter, and Configs/Setting. The overall design/style of the modes is as follows. A public function that creates a Mode object and any needed meta data to be used by the rest of the system. A main function that is passed in what key is pressed and the needed radio information, a function for properly destroying the mode object, and two optional functions for both entering and exiting the mode. 


## Mode Details
As stated above, there are five modes. This section will cover what each does and the default button mapping of each. 

### Config Mode
Config Mode allows a user to set/change/save Hampod settings. While there are not many settings currently implemented, with most being just placeholders, Config Mode is primarily setup to be easy for future developers to expand.

Leaving Config mode without confirming the changes to settings will cancel the changes.

Currently, there are 2 main settings implemented

Save: Press a key to select a save file

KeyBinding: Bind the C and D keys, along with the key modifiers, to go directly to a mode of choice

#### Button Mapping: 
|   | Button Function |
|---|-----------------|
| 0 | *Back*          |
| 2 | *Increment current value*         |
| 4 | *Prior setting*         |
| 5 | *Further setting options*         |
| 6 | *Next setting*         |
| 7 | *Cancel changes*|
| 8 | *Decrement Setting*         |
| 9 | *Conferm changes* |

#### Add configs
To add Configs, you just need to update the `Configs.txt` file

| Paramiter type | Description | Posible Values | Does order matter/ required for what type |
| -------------- | ----------- | -------------- | ---------------------------------------- |
| Name | Sets the name for the config that will be referred to when retreiveing said config and with audio out | Any name |This must be first |
| Type | Sets what input type for the setting | OnOff Numeric OnOffNumeric Selection Other | Must be second |
| Default | The default value for the setting | Integer | For all types |
| MinValue | Minumun value this setting can be set to | Integer | Numberic, OnOffNumeric | 
| MaxValue | Maximum value this setting can be set to | Integer | Numberic, OnOffNumeric | 
| StepSize | How much to increment or decrement the setting by | Integer | Numberic, OnOffNumeric | 
| SelectionSize | The number of items in a list to chose from | Integer | Selection |
| SelectionSet | A list of items to be selected from | Comma separated Strings | Selection |




### Frequency Mode
Frequency Mode allows a user to change the currently displayed frequency on their rig. The button layout of Frequency Mode is straightforward. Buttons 0-9 act as the numbers to input, button '*' acts as a decimal point, and button '#' enters the value from the keypresses. 

For more information about the Hamlib functions being utilized in Frequency Mode, refer [here](https://github.com/williamgardner2017/Hampod_Program/wiki/Hamlib-Information#frequency-mode). 

#### Example Usage
Let's say you want to change the current frequency of 45.000 Mhz on your ICOM7300 to 43.575 Mhz. You would then press: 
1. Press '4'. 
2. Press '3'. 
3. Press '*'. 
4. Press '5'. 
5. Press '7'. 
6. Press '5'. 
7. Press '#' to enter. 

The entered frequency should change the displayed frequency. The test-to-speech system in the Hampod should then output the new frequency. 

#### Button Mapping 
|   | Button Function |
|---|-----------------|
| 0 | *Input*         |
| 1 | *Input*         |
| 2 | *Input*         |
| 3 | *Input*         |
| 4 | *Input*         |
| 5 | *Input*         |
| 6 | *Input*         |
| 7 | *Input*         |
| 8 | *Input*         |
| 9 | *Input*         |
| * | *Decimal*       |
| # | *Enter value*   |

### Normal Mode
Normal Mode is the default starting mode. This mode contains most of the important rig features including functionality like getting/setting the rig mode (CW, LSB, USB) or getting/setting the RIT Status. 

On the keypad, each number button contains several options. In order to shift between features, one needs to know how shifting and holding work. 

To shift, button A would be pressed some number of times to get a certain function. For instance, if you want to get tone control value, you would press button A twice, and then press 0. 

To hold, you would simply hold down a button. Now let's say you want to set tone control. Then you would shift twice (two button presses for A), and then hold 0 down. That should allow you to set tone control. 

Once a function is called, the shift value returns to 0. You will need to shift back in order to call that function again. 

For more information about the Hamlib functions being utilized in Normal Mode, refer [here](https://github.com/williamgardner2017/Hampod_Program/wiki/Hamlib-Information#normal-mode). 

#### Button Mapping
S - Shift
H - Hold
|   | S0 H0               | S0 H1               | S1 H0                      | S1 H1                      | S2 H0                      | S2 H1                      |
|---|---------------------|---------------------|----------------------------|----------------------------|----------------------------|----------------------------|
| 0 | Get Noise Reduction | Set Noise Reduction | Get Compression            | Set Compression            | Get Tone Control           | Set Tone Control           |
| 1 | Get VFO A Frequency | Get Current VFO     | Get VFO B Frequency        | Set Current VFO            | Get VFO C Frequency        | N/A                        |
| 2 | Get Current Mode    | Set Mode            | Get Current Width          | Set Width                  | Get VFO Lock               | Set VFO Lock               |
| 3 | Get PTT Status      | Set PTT Status      | Get Passband Tuning Input  | Set Passband Tuning Output | Get Passband Tuning Output | Set Passband Tuning Output |
| 4 | Get RIT Status      | Set RIT Status      | Get RIT Offset             | Set RIT Offset             | Get Noise Blanker          | Set Noise Blanker          |
| 5 | Get XIT Status      | Set XIT Status      | Get XIT Offset             | Set XIT Offset             | Get Squelch Control        | Set Squelch Control        |
| 6 | Get IF Shift        | Set IF Shift        | Get Automatic Gain Control | Set Automatic Gain Control | Get Squelch                | Set Squelch                |
| 7 | Get VOX Status      | Set VOX Status      | Get Audio Frequency        | Set Audio Frequency        | Get Radio Frequency        | Set Radio Frequency        |
| 8 | Get VOX Gain        | Set VOX Gain        | Get Microphone Gain        | Set Microphone Gain        | Get RF Power               | Set RF Power               |
| 9 | Get VOX Delay       | Set VOX Delay       | Get Audio Balance          | Set Audio Balance          | Get Standing Wave Ratio    | Set Standing Wave Ratio    |

### Monitoring Mode
Monitoring mode was one of the last modes implemented on the Hampod (meaning it might need to be tested). Monitoring mode allows users to enable or disable the Hampod from automatically reading changes made directly to the connected rig. For instance, if a user were to change the frequency directly on their radio, the Hampod would read it out to the user. Note that the text-to-speech output is slow because the Hampod must go through a list to check if a value changed. The only function confirmed to work is the Monitoring Frequency. 

For more information about the Hamlib functions being utilized in Monitoring Mode, refer [here](https://github.com/williamgardner2017/Hampod_Program/wiki/Hamlib-Information#monitoring-mode). 

#### Example Usage
In order to enable monitoring for a value, let's say frequency, you would simply press 1. Then the Hampod should speak out the current frequency only when the value is changed. 

In order to disable monitoring for a value, let's again say frequency, you would once again press 1. The Hampod should no longer monitor frequency. 

#### Button Mapping
|   | Monitor Value              |
|---|----------------------------|
| 0 | N/A                        |
| 1 | Frequency                  |
| 2 | VFO                        |
| 3 | Transceive Mode            |
| 4 | Radio Mode                 |
| 5 | RIT Offset                 |
| 6 | XIT Offset                 |
| 7 | Tuning Step                |
| 8 | RF Level                   |
| 9 | Squelch Function           |
| * | *Stop all monitoring*      |
| # | *Inquiry button functions* |

## Navigation between modes 
By pressing and holding B with shift 0, you will go into Mode Select state:

In this state, using the number keys, you will be able to select specific modes to navigate to.

In the case where there are more than 9 modes, the C and D keys will change what mode page you are on

Pressing * and then pressing a number key will output what mode is at that number

Pressing and holding * will output what mode each number corresponds to

Pressing # will output instructions. 

## Creating New Modes

In inorder to create a new mode, a .c file and a .h file need to be placed into the modes folder. There are a few requirements for these files (this could be better worded).
1) the file name must follow the format `<name>Mode.c` and `<name>Mode.h`
2) the c file must have `#include "<name>Mode.h"` at the top
3) the .h file must have `#include "Mode.h"`
4) a load mode function with the format `Mode* <name>Load()` must exist which creates and populates a Mode struct. Look at other existing modes for reference

## Limitations for Modes
* Modes files are able to include any other files in the system
* No files may include any Mode files other than Mode.h

## Mode Setup

Mode class instanced are allowed to have internal paging.

Modes can keep track of temporary information and it will be reset upon re-entering said mode.

Modes mainly are responsible for running the commands so they should not need to return any value.

Any information about the current state of the radio like the current frequency will be gotten via asking the physical radio for said data

Normal mode will be treated like any other regular mode.

DTMF and Config Mode will are special modes that have their own handler


Current standard mode types

Single page Mode: This is a mode that does not use the page system

Multi-Page mode: This is a mode where the user can flip back and forth between pages using keys specified by said mode

Recursive Page Mode: This is a mode where each key of a page can lead to a different subsequent page. This is like menu navigation where you go from one menu to another menu

Data holding mode: This is a mode where the user can enter in data through the key pad through a series of key presses. This could be for entering a large number into the system.

These Standard modes are not exclusive or exhaustive. These are just what is currently thought up off

## Mode Priorities (Archive)
When creating the Hampod, the team had to prioritize certain modes due to the limited time we had to develop. 
### Confirmed
* Normal Mode - Normal Mode is hardcoded to everything. This allows the user to jump between multiple other modes (e.g. frequency and DTMF mode). 
* Frequency Mode - Sets and gets the frequency of the rig. 
* DTMF Mode - A Kenwood Exclusive that will need to be implemented (unless Hamlib does not support it). 
* "Custom" Modes - A user can create their own custom mode to have unique functionality. 
### Other
* Bootup - More or less an edge case, bootup acts more like a window to gain access to the actual modes. It only happens once when turning on the rig. 
* Other original Hampod Modes - Priority modes in the "Confirmed section" are more important for the functionality. These will be confirmed for later. 
### Priority Conclusion
* Normal, Frequency, DTMF - These are the most important as of now. More modes will be added later once these are implemented. The logic here is that once the base modes are implemented, the rest will be easy sailing. 