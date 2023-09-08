## Meeting one
date: September 9th, 4:00 PM - 5:00 PM

Attending: William Gardner, Wayne Pagett, Perez Brendan, Evan Slater

Location: NAB 212

* Should we do rtos or standard os
* We need to figure out how to make the tts be on its own core
* Plan to finish early, rather than at the end so you have wiggle room
* Milestones should be created
* discussed how we should plan things out
* We should keep the same or similar box design for the HamPod
* We could have it be 3d printed, or have (losses name) help out using laser cutters.
* design felosiphys 
  * Minimum viable product
  * Fail faster: design the minimum quickly to get through iterations rapidly.
* Nano vna (may got name wrong): bunch of cheep chines clones due to it being open source, can buy real one from tendie. 
* Tendie: They may be willing to package up and sell this hampod project. this would be like a kick starter type thing
* Combatability mode, including a serial port. It should be included due to the customer base.
* If nano pi does not have the serial port in it, could use a dongle to still use a 
serial port 
* ways to split one USB into multiple USB
  * Could have a USB hub inside
  * USB breakout 
  * USB peripheral addon to the NANO pi 
  * can not do USB-C
  * Leaving it on USB-A
* Max seriece rs232 drivers
* wanting to keep a serial port on the HamPod, due to dongles possibly having some variance in them that could cause problems.
* kernal objects: linux, can run modules on cernal level code. more elegant to have a system call for (I missed it) than launching an executable.
  * reasponce: try to get it working and know how it works before building project around it
* may want to make some of these tesing/experimantal things be a milestone to see feasibility before incorporating it into the project
  * this would let us have an intermediate step to make sure we have more confidence about if something will work or not, so we know if we need to replan
* aim for firmware
  * callable the same way, so that it will not have to be constantly 
* text to speech stuff
  * the number of things that would need to be said would be large
  * specs of the Test to speech module. Did not look into
  * festival for the text to speech. software option. the current plan
  * there is a more limited one. 
  * possible actual hardware text to speech? // too expensive. 
  * could only pre compute the words, but numbers are of concern for playback speed 
  * a lot of words so that is hard to manage, but the numbers, that would not be too many 
* Need to show Evan how to use the HamPod
* suggestion, what would Evan need to know
  * draw a block diagram about what everything will need to do
  * this may just be a good initial task.
  * what does things do, what tasks need to be done, what does everything need to do. 
* goal, make the new one be the same as the old one, but make it easy to change and modify 
* be able to edit a text file to have a new radio description. 

