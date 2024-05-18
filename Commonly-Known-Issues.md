# Hampod Project Issues

## Introduction
This page mainly covers any currently known issues with both the Hampod Hardware or Software. 

## Context
During the year that the Hampod Project was initiated, we only had finite time to implement base level functionality. Thus, there will be instances of edges cases or overlooked factors that will pop up. 

## Issues
This section will be divided into Hardware and Software issues. 
### Hardware
* The Serial port for some odd reason does not work properly. This could possibly be either a rig issue or a Hampod issue (even though I say it is a Hampod issue since the Kenwood TS2000 and yaesu 450d would not connect properly). 
* When developing for the Hampod, the microSD card will corrupt eventually due to the number of writes that you make to it when git pulling, compiling, etc. (We know this occurs because it happens to us during Rose Show, the biggest demo day at our university). Signs of this issue include getting I/O errors as well as having the system not loading when trying to enter files on the Hampod. 

### Software
* Setting the VFO function does not work correctly, where it changes from VFO A to B, but not vice versa (ICOM7300 issue). 
* Given long strings to output, the text-to-speech system for some reason has a gradual decrease in pitch. This can be seen when listing rig models during startup for instance. 
* Set level functions still crash. The issue is how the void pointers are being cast possibly. 
* Some of the monitoring functions in Monitoring Mode crash the system. The only one tested was frequency. 
* Speaking of monitoring, if the S0 debugger port is connected, enabling monitoring of functions will crash the system. 