# Term 1
## Meeting one
Date: September 9th, 4:00 PM - 5:00 PM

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
  * Each person one page and a visual. not like a hampod but of something you did this week, mockup, UML diagram. 
  * Don't spend too much time doing this. just something quick.
* Weekly reporting should only take about 15 minutes. 
* Planning on having just one radio being able to work but in a framework way
* Adaptability of ease of adding hardware and support.
* Indiana school for the blind and the impaired.
  * They may not know anything about amateur radio
  * May want to introduce them to it and get their feedback. 
  * Simoni could establish those connections 
  * May be helpful to talk with someone who uses a HamPod regularly. 
* Problem again about the speech synthesizer. 
  * Speech synthesis hardware does not make since to Simoni.
  * There should be open-source test to speech software

* What is Evan's role in this going to be
  * It will make it be easier to change. 
* How to produce documentation for the visually blind / impaired.
  * Pictures do not really help them, so we need to think about how to adapt the documentation, like for an API.
  * Rob's stuff was all either just text files or just bare bones HTML website 
  * Universal design for learning, lets you make materials for blind people. 
  * a lot of the documentation may be very dull to look at since the users can not see 
  * Users may have someone who is not visually impared helping them.
  * We need to have a contact with the school to get validation on our choices. 
  * Could show it as a proposal. 

## Meeting Three
Date: September 17th, 4:00 PM

Attending: William Gardner, Perez Brendan, Evan Slater

Location: Lakeside 2
* Third party handler
  * Switch the order for the plugins mostly
  * All of the translation can be done in Python
  * Rest of the communication would all be C calls
    * Examples: Telling the firmware to transmit something would be C call interacting with C call
  * Firmware is all specific to the neo
* Does the firmware handle communication with the radio?
  * Firmware does handle communication with the radio
  * Works with Hamlib
* Swap out Hamlib for something else
  * Could have a plugin system to allow for different communication libraries
* Plugin file
  * Lint the filename itself
  * Include in file what radio it's meant for
  * For radio that's handled outside of Hamlib and still have it work maybe without all the modes
  * Have config for the plugin
    * When you load up the plugin uses this to set up the plugin 
      * Config use this file to aid in making it
  *  Have Hamlib put in what it wants to have the translator translated into bytes and send it through the firmware
  * Python would be the config file as well, which will list what c files are used for that plugin
  * C files would also be used for handlinging adding of new modes to a radio
  * This could be set up to also be able to add new modes to hamlib supported radios
* C vs Python
  * C is terrible passing through text while python is really good at
  * Python is not good at bit manipulation, but C is fantastic
  * Have C do all the lower-level communication or hamlib or firmware calls
  * Have Python so that you can do data manipulation very easily
  * Adds new mode then let me move within a bit get really into this this area just control and then works just like easy
* Numberpad planning
  * Imagining the number pad as a variable in a threaded program
  * Control over the number pad can be assigned to different sections of code
  * In normal mode, the Hampod controls the number pad for extra features
  * Route button inputs to plugins for additional functionality
* One goal is to make it easier for users to recognize missing functionality
* Plugins that build upon the existing ones
* Configuring Plugins
  * Use RC (Run Commands) files for configuring Hamlib plugins
  * Creating a list of potential Hamlib plugins or configuring them as needed.
  * Offering users choice to configure all plugins during startup if there are many
  * Keeping a log of user-configured plugins for future sessions
  * Users won't have many plugins unless they are included by default
* Important of tracking plugin names, radio names, and associated files
* Text-to-speech takes up memory and might be memory-intensive
  * Festival
* Plugin overhead and Memory Usage
  * Overhead of plugins is expected to be introduced when they are actually run
  * Struct defining the plugin itself is not likely to be memory-intensive
  * Memory usage depends on the size of each plugin; small plugins = negligible, but large ones = concern
  * Idle plugin not doing anything
    * Unlikely to cause memory issues
  * Make a list of all possible radios and let the user specify which one they are using
  * Plugins are loaded into memory only when called
  * Role of the controller is a middleman in communication
  * Uncertainty about how Linux handles running out of memory
* NanoPi Replacement? 
  * Possibility of upgrading the hardware for more memory
  * Current cost estimate for the project is around $60-70
  * Nano Pi is $20, and a $60 model exists
  * Keep the project under $300
  * Most of the parts are inexpensive
* Firmware
  * Firmware needs to be tailored to specific hardware
* amendments
* Plugins
  * python file will be used for both the translation and the config with one per plugin
    * This would include saying what other C files are included with this plugin
  * C files are used to add hamlib commands like new modes to the plugin and can have multiple per plugin
    * there should be a way to add new modes to hamlib-supported radios that are outside the common modes we provide.

## Meeting Four
Date: September 19th, 2:00 PM

Attending: William Gardner, Perez Brendan, Evan Slater, Simoni Mario, Wayne Paget (through teams) 

Location: F105 A
* Feedback
  * Milestones are not SMART (acronym)
  * Wording is sort of value
  * What does structure mean (answer: for the file structure)
  * Design all components meaning: 
    * Need to have both hardware and software block diagram
    * Ambiguous
  * Main feedback is wording is vague, meaning it could mean numerous things. 
  * What is missing is list of features and requirements. 
  * Thinking about all tasks in a SMART way
    * What is JUnit mean
    * What does getting nanopi connected to radio
  * Think about defining many of these
  * Get list of features and requirements done (they are) 
* PlantUML
  * Functionality
    * Basic functionality
      * Hampod is the device
      * When you plug it in, hampod will get feedback from the radio
      * What you do with it, supply power, on start up, install all the required software
      * Find radios, manual plug in
      * Plugin will be formatted to give instruction
    * User interface within the diagram
    * Need audio returned to user
* Block Diagram
  * Input for power (12 volt DC input)
    * Keep it the same to rob
    * Also allows it to be transportable
    * Consistency is key :)
    * Mention of dropping down to 5V
    * Ability for reverse polarity protection
    * WIP moment
  * IO Stuff
    * Keeping backwards compatibility
    * Serial RS232 and USB
    * NanoPi has two USB pin headers, one usb exists on actual pcb
    * Make general compatability feature
    * Feedback: Need to account for future of amateur radio ports (USB-C?)
  * Audio
    * Already has line out
    * Go through 1 watt speaker amplifier
    * Headphone jack
    * Need to account for headphones
      * Bluetooth? 
    * NanoPi does not have wireless communication
  * Custom PCB that is hat or connected by ribbon
  * Feedback
    * Think about what will be easier for hobbyists to assemble. 
* Good comments
  * Documenting everything down
  * Working early on it
  * Team is quite agile
* Team questions
  * William contributed adapter concept
  * Evan contributed with the third party plugins in Python and how C and Python would communicate with each other. 
    * Python needs to be easy for user to understand
  * Big concern is the communication between C and Python
    * C can pipe, can Python? 
    * "How are you going to ramp up your expertise for these?" ~Simoni
  * Share what you're doing (example: what is considered firmware and program? where is that divide?)
  * What requirements do you have for the interface? 

## Meeting Five

## Meeting Six
Date: September 26th, 2:00 PM - 3:00 PM

Attending: William Gardner, Simoni, Perez Brendan, Evan Slater

Location: F105 A
* Feedback
  * What is Junior study
  * What does "Learning stuff" and coming back from it mean
  * What does current progress mean? 
  * Vague
  * Need to be more specific
  * What do you need to learn Evan? 
    * Need to learn initial HamPod
    * Learn what the core goals of the project that were decided on last year
    * Understand what the current functionality of the original Hampod v1.0
      * Simoni liked that, specific enough to understand what the goal is.
  * What are the initial models
    * Evan comments that points 4 and beyond were created week one as an "overall category."
  * Liked the "Create a high level..."
  * What are core components? 
    * core components, more like desired functionality. Gottem
  * What are the core components hierarchy? 
    * Firmware
      * User interface
        * Keypad
        * Audio
      * IO
        * Serial
        * USB
    * Radio interface
    * Plugin interface
  * Its about sending a discussion ~Simoni
* Pipe
  * Software would write to pipe, and firmware would read pipe
  * Central firmware possibly? 
  * What is minimal amount of effort to test pipe? 
  * Waits for keypad signal. 
* NanoPi
  * Components of Linux accessible? 
    * Possibly, assuming it would (parallel computing)
  * When Simoni thinks of Nano, he thinks of small, reduced, less resources
    * Needs to be aware of limitations
  * Padgett states that if NanoPi doesn't work, there are 
* Hamlib
  * Create several questions to ask while 
* Hampod instruction
  * Excel spreadsheet questions are great
  * There is overlap on the manuals
  * Look at need
  * Do validation of all instructions
    * Ask if there is a better way to do this. 
    * Understand the list better
* Milestone SMART
  * Goal is Milestone overview

## Meeting Seven
Date: October 3rd, 2:00 PM - 3:00 PM

Attending: William Gardner, Wayne Pagett, Perez Brendan, Evan Slater, Simoni, Rob Santello

Location: F105A

* Buttons and Modes (And keyboards...)
  * Talked about switching modes
  * Change mode set up slightly
  * Mode select state
  * Paging gives convenience of having a lot more modes available
  * Rob says if key layout is more efficient, use it
    * He came up with the original on the fly
  * One long press will typically take
  * Minimal key stroke, but likes the flexibility. 
    * Can always expand keypad from numberpad to small qwerty board. 
  * Show the keypad setup with users. 
  * History
    * Computer industry has changed
    * Many Hampod users don't want to fire up a computer
      * Not having to play around with programs
    * Reason Hampod came along with simplicity, more rapid
    * Starts to become mushy between a hampod with keyboard and computer
    * When Rob created the drivers for the K3, tried to mimic the button layout
      * Changed with ICOM and Yaesu
      * There is however stuff that is consistent
  * Users that have used Hampod much, they began memorizing the layout
    * Don't always have to refer to manual
    * MINIMAL CHATTER (Only when you're doing something not common)
    * Minimal amount of response
  * Can possibility forget what state it is
    * Possibly have button to state current mode
  * Make it an option to input keyboard
  * Have keypad timeout in configuration menu (after x time, take you out back to normal mode)
    * Setting in config to alter the timeout or just disable
* Hampod Bootup Process
  * LED indicates on
  * Lets them know which radio is connected
  * Continuously pull every second from the radio
  * Go into main loop to wait for send/receive
    * Varies from manufacturer
    * Some encoders will automatically output data and some won't
  * Most of the original initialization was automatically set up
* Has all the protocols
  * Almost all manufacturers have the protocols and queries
  * Hamlib possibly? 
* Radio output
  * ICOM is hex
    * But varies between radios
    * Original sends ID and get model back
    
## Meeting Eight
Date: October 10th, 2:00 PM - 3:00 PM

Attending: William Gardner, Wayne Pagett, Perez Brendan, Evan Slater, Simoni

Location: F105A

* Make sure to add all details in the memo notes
  * Action items for next week
* Tasks
  * Write serial firmware should be SMART
  * What are you going to do differently for clocking in more time
    * Last few weeks have been planning
    * Up ahead consists of much more physical work
  * Adjust tasks accordingly with schedule
* High level UML
  * Skeleton code Evan created
  * Main files include: 
    * File for firmware communication (make softer on software side) ( )
    * State control - Bootup mode, modes, modes, modes, etc
      * UML Diagrams don't show state flow
      * UML is to show whos calling who
      * State control is triggered on when user is pressing a button
      * Issue: Overall state control should be calling firmware communication
      * Hampod needs to send and receive to and from radio
        * mutex lock
        * Kick off threads
        * State is the top level
  * Arrows? 
    * Solid arrow = has object of that
    * Star = Multiple
    * ? = who is holding mode
    * Dashed lines = Doesn't hold it but refers to it
      * Reads from it, but does not store it
    * Have state control holding the modes
    * Reason for confusion - Not all radios will use all modes
  * Modes? 
    * These refer to the mode of the HamPod
    * Mainly asking about the structure of the Hampod
    * Have state changing modes
    * Have another state communicating with the radio (depends on the mode)
    * Calling modes needs to be ambiguous
      * Function points a possibility
      * Have it in a way where user can go in and easily understand how it works
    * How far down the rabbit hole until structure doesn't fit the problem anymore (modes, radio objects, more modes, more objects) (the mode experience)
    * If I had a nickel for every time someone says mode... 
    * Rather than starting from general going to specifics
      * Begin missing things, leading to reorganization of the system
* Firmware
  * Dotted blue line is different process
  * Threads exist to avoid blocking
    * Have serial communication
  * Software will interrupt through two pipes
  * Thread waits for it to get something
    * Send it to queue
    * Firmware will read and decode from queue
  * Feedback
    * Have a particular example
      * Hampod is talking to radio
      * Sending data
      * In same nanosecond, user pushes button
    * Setup state of the firmware
  * Firmware controller is the main state (main loop)
    * Got child thread
    * Pipes go to the main software
    * Is software interface sending commands? 
      * Do this
    * Can queue them up so multiple commands can be hit
      * Label other as input queue
  * Three processes down below
    * Keypad, audio, serial
    * No blocking
    * Continuously sending data
    * Time sharing in a controlled way
    * Processes are buffered in same way
  * Devils always in the details he said
  * Missing features?
    * Features seem to all be there
    * Linux commands are all there
  * How are you going to handle communication
    * Serial communication
      * Get it formatted 
  * If there is decision making process, place it in the software
  * Test this design! 

## Meeting Nine
Date: October 17th, 2:00 PM - 3:00 PM

Attending: William Gardner, Perez Brendan, Evan Slater, Simoni

Location: F105A
* NanoPi and Hamlib
  * Research memos
    * have a journal to write down memory of things done
    * websites looked at
  * Wait for os to be given
  * Do not go down path of not used os

* Firmware
  * Did you walk through step by step or validate it with teammates. 
    * Are there any holes in the process of firmware
* State Diagram
  * Standard modes would sent data to be said to hampod
  * What all a standard mode is allowed to do? 
    * Letters used for next/previous page and increment/decrement value
  * Intuitive Change
  * User testing 
  * Plan to learn C for communication with firmware
    * Ability to change minimum amount of files
  * Want to compare 
  * What kind of model should be used for firmware and state diagrams
    * Handshaking? Token-sharing? 
  * Break down to hierarchy? Would help. 
* Gotten to point where complexity has increased. 
* Need to start planning how to handle all information. 

# Term 2
## Meeting one
Date: November 29th, 10:00 AM - 11:00 PM

Attending: William Gardner, Perez Brendan, Evan Slater, Simoni, Rob Santello

Location: F105A
* Quarter Plan
  * Competent
  * Everything is laid out
* Documentation
  * Have you thought about place to source code? 
    * Github
  * Put PCB files up there on the documentation
    * Yes, since it might possibly be sold as a kit
  * Possibly different levels for stakeholders
    * No need to withhold information
* No Weekly Report
  * Sprint Plan and Quarter Report prime information holder
  * Do status category column (Complete, partially complete, and not started)
* Where do you want to be by Christmas break? 
  * Follow the sprint plan
    * Firmware and software connected
    * Hamlib connection
    * Save files
* Config Mode: Where there things you wanted to add that were not there
  * No, not any comments about anything missing
  * Speech was the only criticism
  * Stakeholders have never had any other option thus why no feedback
* Weird stuff won't catch it all. As a minimum get it working so people can expand it all. 