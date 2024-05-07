This computer is format hell. CMD. BAS. DMK. 

----
Single file .BAS "media" (probably just a BASIC program text file) I have gotten working with trs80gp:

`<path_to_trs80gp_emulator> <path-to-BAS-file>`

at ...... prompt type:
- `BASIC -F:8`

at > prompt type:
- `RUN "START"`

----
For cmd files apparently MAME supports a "quik" option that exists in other TRS80 emulators:

`<path_to_retroarch> -L <path_to_mame_core> 'trs80l2 -rp <path_to_mame_roms> -quik <path_to_CMD_file>

----
DMK:

I have not successfully gotten retroarch to recognize any of the DMK disk images I've tried. There appears to be a lot of options on the disk drive hardware with Single Density, Double Density, and QUad Density images, as well as single/double sides. trs80gp did run the Maces-and-Magic-1 DMK I tried. 