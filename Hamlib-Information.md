# Hampod Project Hamlib

## Introduction

Hamlib, short for "Ham Radio Control Libraries," is an open-source project that provides a standardized interface and API (Application Programming Interface) for controlling various amateur radio transceivers. It aims to offer a unified software platform for interacting with different radio models, allowing developers to create applications that can communicate with multiple radios using a consistent interface.

Key features of Hamlib include:

- Cross-platform compatibility: Hamlib supports various operating systems, including Windows, Linux, and macOS, enabling radio control on different platforms.
- Wide device support: It supports a wide range of radio models from different manufacturers, including popular brands such as Yaesu, Icom, Kenwood, and Elecraft.
- Rig control functionality: Hamlib provides features for controlling and configuring various aspects of the transceiver, such as frequency setting, mode selection, power output, filters, and more.
- Remote control capabilities: It allows remote operation of the radio over network connections, enabling users to control their radios from different locations.
- Software development support: Hamlib provides programming language bindings for multiple languages, making it easier for developers to integrate radio control into their applications.

## Links
* Hamlib Github Link can be found [here](https://github.com/Hamlib/Hamlib). 
* Hamlib Documentation can be found [here](https://hamlib.sourceforge.net/manuals/4.3/).
* Hamlib Community can be found [here](https://sourceforge.net/p/hamlib/discussion/).

## Hamlib in the Hampod
In order to allow for users to interface with multiple radios, several files had to be implemented with Hamlib functions. 

### HamlibSetFunctions (.c/.h files)
The HamlibSetFunctions file acts as an adapter for Hamlib by using wrapper functions which then call the Hamlib functions directly. This allows for the ability to swap out Hamlib with another radio interface library without the need to revamp the entire system. 

The HamlibSetFunctions file consists of all function that pertain to setting some value on the rig (e.g. Setting the frequency). Each wrapper function follows a similar format: 
1. Parse the provided void pointer array. 
2. Call the Hamlib set function. 
3. Convert the output to a string specified towards the command. 
4. Return the string output. 

Why was each function structured this way? I felt it allowed for custom modification to the string output if need be. 

ADD MORE HERE

#### Currently Implemented Set Functions
The following is a set of Hamlib set functions that (NOTE: Some of these functions might not work due to either Hamlib not supporting a rig for the specified function or the lack of testing on some). 



### HamlibGetFunctions (.c/.h files)
The HamlibGetFunctions file acts as an adapter for Hamlib by using wrapper functions which then call the Hamlib functions directly. This allows for the ability to swap out Hamlib with another radio interface library without the need to revamp the entire system. 

The HamlibGetFunctions file consists of all function that pertain to setting some value on the rig (e.g. Setting the frequency). Each wrapper function follows a similar format: 
1. Parse the provided void pointer array. 
2. Call the Hamlib get function. 
3. Convert the output to a string specified towards the command. 
4. Return the string output. 

Why was each function structured this way? I felt it allowed for custom modification to the string output if need be. 

ADD MORE HERE

#### Currently Implemented Get Functions
The following is a set of Hamlib get functions that (NOTE: Some of these functions might not work due to either Hamlib not supporting a rig for the specified function or the lack of testing on some). 

### Modes (.c/.h files)
A majority of the modes on the Hampod call functions either from Hamlib or external functions (that act as adapters) that then call Hamlib. 

#### Normal Mode

For more information about the Monitoring Mode specifically, refer [here](https://github.com/williamgardner2017/Hampod_Program/wiki/Modes-Information#normal-mode). 

#### Frequency Mode

For more information about the Monitoring Mode specifically, refer [here](https://github.com/williamgardner2017/Hampod_Program/wiki/Modes-Information#frequency-mode). 


#### Monitoring Mode

For more information about the Monitoring Mode specifically, refer [here](https://github.com/williamgardner2017/Hampod_Program/wiki/Modes-Information#monitoring-mode). 

### Radio (.c/.h)

### Startup (.c/.h)

## Acknowledgements
I special thanks to Michael Black for continuing a great open-source library to work with as well as providing help and feedback on the forums. 