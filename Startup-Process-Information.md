# Hampod Project Startup Process

## Introduction

This page attempts to provide any information regarding the startup process for the Hampod Project. This includes information including: 
* The context behind the startup process. 
* A list of currently implemented modes and what each does. 
* How to implement new modes into the Hampod. 

## Context
### Non-Save Startup
Since The Hamlib Library currently being used supports multiple rigs, the Hampod needs a system which can handle this list. The startup process will have the option to grow dynamically to include the new radios Hamlib adds when it updates. This is done via creating and updating a group of text files whenever Hamlib updates. This creates an internal database that links each of the companies to each of their models and the respective Hamlib radio ID.  

|     Make and Model Text Files                        |                                                      |
|------------------------------------------------------|------------------------------------------------------|
|     File Name                                        |     Description                                      |
|     Company_List.txt                                 |     List of all the companies supported by Hamlib.   |
|     <COMPANY>_Model.txt   (e.g. Icom_Model.txt)      |     List of models for each respective company.      |
|     <COMPANY>_Hamlib.txt   (e.g. Icom_Hamlib.txt)    |     List of Hamlib IDs for each respective model.    |

To load a rig, go through the following steps: 
1. Choose whether you want to load a save or load a company. "0" for save and "1" for company. 
2. Choose a make for the radio you want to connect to (e.g. Flex Radio, ICOM, Kenwood). 
3. Choose a model for the radio you want to connect to (e.g. IC7300, TS2000). 
4. Choose the port that the radio is currently connected through. By default: 

| Keypress | Port     | Note                                                         |
|----------|----------|--------------------------------------------------------------|
| 1        | Serial 0 | Is the 3 pins inside on the PCB (Not the port on the back).  |
| 2        | Serial 1 | Is the RS232 on the back of the box.                         |
| 3        | USB 0    | USB Port attached to the NanoPi Neo.                         |
| 4        | USB 1    | One of the ports on the PCB (DID NOT TEST).                  |

5. Choose whether or not you want to connect another radio. "0" for no and "1" for yes (NOTE: The use of multiple rigs at once has not been tested fully). 

Now you are in Normal mode and can begin using your Hampod to communicate with your rig. 

### Save Startup
Now let's say a user wants to bypass the hassle of running through the Make, Model, and Port to find a radio they have loaded on the Hampod prior. Thankfully, a simple yet effective save file system provides the ability for a user to load a save file containing information about a previously loaded rig, allowing them to jump straight into using the Hampod. 

The data stored on these files is quite straightforward. Specifically: 
PROVIDE TABLE WITH DATA HERE. 

In order to save a rig, follow these steps: 
1. Go through the process of loading a rig up through the non-save startup: 
  i. Choose make, 
  ii. Choose model, 
  iii. Choose port, 
  iv. Press 0 to not load additional radios. 
2. Once through the startup process, navigate to Config Mode by holding B and choosing "Config Mode."
3. Press 5 in "Config Mode". 
4. Press any button from 1-9. Whatever number you press is where the current rig will be saved. 

Now next time you turn on the Hampod, you can press 1 on startup and choose the keypad number that correlates to your rig! 

## Startup Schematic (Non-config)
![image](https://github.com/williamgardner2017/Hampod_Program/assets/73203044/e5d69180-db4e-42e9-bc3e-376c4a02c115)
