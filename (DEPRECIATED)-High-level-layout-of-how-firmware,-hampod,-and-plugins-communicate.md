!IMPORTANT! THIS IS A DEPRECIATED DESIGN CHOICE. THE HAMPOD PROJECT NO LONGER USES THIS. 

[Plugins, Firmware, and Software interface UML](http://www.plantuml.com/plantuml/uml/POyzQiGm48LxdM9GjIbqXR0Xov9q9ZXiFQ29BQ8V8ur9VFlO5l4OkvAAxxtlpRKmPXw3LtUNmmCpWJ6UljYOPz0VDFW9BgzF6jumDCcg-inCTbrVePVolH9RWMhysBt7FGIwpHYBHtOfWYjWKoIuD1FtAPxQXIPe-vaMKCP1jOZibdxYEkYHtH8KeOQMVldkFAd_pt8RMhWX8t3QO5eCdyEk_v0GieQ5FznmsdDMoQehHJi6_mS0)
<br>
[PNG version of above diagram](https://www.plantuml.com/plantuml/png/POyzQiGm48LxdM9GjIbqXR0Xov9q9ZXiFQ29BQ8V8ur9VFlO5l4OkvAAxxtlpRKmPXw3LtUNmmCpWJ6UljYOPz0VDFW9BgzF6jumDCcg-inCTbrVePVolH9RWMhysBt7FGIwpHYBHtOfWYjWKoIuD1FtAPxQXIPe-vaMKCP1jOZibdxYEkYHtH8KeOQMVldkFAd_pt8RMhWX8t3QO5eCdyEk_v0GieQ5FznmsdDMoQehHJi6_mS0)

The FirmWare uses C
HamPod uses C to communicate with FirmWare and uses Python to communicate with the plug-in
The PlugIn uses Python
For C to Python communication, there is a text file used to populate with the data that we want to translate, and then the data after being translated

## Frimware
The firmware of the Hampod is defined to be programs written that interface with the hardware on the board / Nanopi Neo with one exception. Anytime the Hamlib library is capable of communicating with a radio over serial (either USB or Serial over the DB9 port), Hamlib will be doing the serial communication. The firmware has three purposes, each of which will be listed below. To access these functions, the Hampod software will instruct the firmware through function calls. The reason for trying to keep a clear divide between the firmware and software is so that hardware changes only affect the firmware and not the entire program. The three utilities of the firmware are the keypad, audio, serial communication when Hamlib is unavailable.
### Keypad
When instructed to read the keypad, the firmware will return the value of what key was pressed. If two or more buttons are pressed, then an invalid code will be returned. If no buttons are pressed, then an invalid code will be returned. The value of the buttons are mapped based on their row and column position. The top most row labeled with 1, 2, 3, a is row 0 and increases by one going down. The left most column labeled with 1, 4, 7, * is column 0 and increases by one going right. The button's value is calculated as `(4 * row number) + column number`.
### Audio
When instructed to play audio (either speech or some other sound) the firmware will either play audio or instruct the text to speech synthesizer to speak. If multiple sounds try to play concurrently, then the firmware will either ignore commands until the current sound is finished or queue the sounds to be played depending on its configuration. 
### Serial
When instructed to communicate over serial, the firmware is responsible for establishing and maintaining the session. The firmware will then send any data it receives from the software over the serial and buffer any data it receives for the software to read.
## Firmware Communication with software
Firmware process will open a named pipe and block on reads from the pipe. When the software wants to issue a firmware command, it will put the data into the named pipe for the firmware. The firmware will write to a second named pipe when finished to send either data or return status. The software *must* read this return code before issuing another command to that part of the firmware since the write command for the firmware is also blocking.