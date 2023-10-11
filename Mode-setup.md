Mode class instanced are allowed to have internal paging.

Modes can keep track of temporary information and it will be reset upon re-entering said mode.

Modes mainly are responsible for running the commands so they should not need to return any value.

Any information about the current state of the radio like the current frequency will be gotten via asking the physical radio for said data

Normal mode will be treated like any other regular mode.

DTMF and Config Mode will are special modes that have their own handler