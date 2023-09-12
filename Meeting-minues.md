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
* Nano vna (may got name wrong): bunch of cheep chines clones due to it being open source, can buy real one from Tendie. 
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

## Meeting two
Date September 12th, 2:00 PM

Attending: William Gardner, Perez Brendan, Evan Slater, Simoni Mario, Wayne Paget (through teams) 

Location: F105 A

* may want to rotate who will be taking the meeting notes
* How we will be coordinating our efforts outside of class
  * using MS teams channel
  * using Outlook calendar
  * eg, if someone can not make a meeting then what
    * use the meeting minutes
    * send an team message to let others know that someone will not be going to be able to attend the meeting
* Rose-hulman bik/cik -> student project request form.
  * need either Dr. McCormack or Professor Simoni
* what will we need
  * dont want to have to go get it if it is late at night 
  * we can have 2 of the nano pies so that 
  * we dont really need to share equipment between the two sub groups
* do we have a budget and how the funding works 
  * Rob created the hampod and want us to make it within a budget of $300.
  * For funding, could get grants from
    * RFBD
    * AWRL
    * Dont ask rob for the money
    * If we have a delay, just ask pagent incase it is delaying us.
  * this should not be an expensive project
  * we should not be paying out of our own pockets for this project
* weekly reporting for Simoni
  * in teams there is a weekly reports thing with the format that they would like to do.
* how will we be coordinating and working together on a project, dont need to report it, but come prepared to talk about the things that have happened
* Need to break the project into miles stones, 5 or so
  * each miles stone should be a major break through, eg a mock user interface, connect to a radio and demonstrate control.
* Memo will be the major mile stones and steps taken to achieve said miles stones
* first number being MS number, 2nd number being the subtask number. 
* Under planning, innitals for who will do said task and how long it takes to do it
* each week we cycle out the boxes. 
* copy all the hampod files from last teams channel to the new teams channel. 
* bottom has a tracker of the total hours 
* this memo will be due 8:00 AM on Tuesday.
* naming of the files, Give the date, <Year, month, day> then can put extra stuff like "MDS week x"
* weekly slides 
  * each person one page and a visual. not like a hampod but of something you did this week, mock up, UML diagram. 
  * dont spend too much time doing this. just something quick.
* weekly reporting should only take about 15 minutes. 
* planing on having just one radio being able to work but in a frame work way
* adaptability of ease of adding hardware and support.
* Indiana school for the blind and the impared.
  * they may not know anything about amichure radio
  * may want to introduce them to it and get their feed back. 
  * Simoni could establish those connections 
  * may be helpful to talk with someone who uses a HamPod regularly. 
* problem again about the speech synthesizer. 
  * speech synthesis hardware does not make since to Simoni.
  * there should be open source test to speech software

* what is evans role in this going ot be
  * it will make it be easier to change. 
* how to produce documentation for the visually blind / impaired.
  * pictures do not really help them, so we need to think about how to adapt the documentation, like for an API.
  * robs stuff was all either just text files or just bare bones HTML website 
  * universal design for learning, lets you make materials for blind people. 
  * a lot of the documentation may be very dull to look at since the users can not see 
  * users may have someone who is not visually impared helping them.
  * we need to have a contact with the school to get validation on our choices. 
  * could show it as a proposal. 