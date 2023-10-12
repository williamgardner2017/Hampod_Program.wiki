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