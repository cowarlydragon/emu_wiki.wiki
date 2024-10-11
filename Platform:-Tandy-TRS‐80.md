The TRS-80 is a bit of a challenge to get working. This computer is format hell. CMD. BAS. DMK. QUIK files. headaches abound. I generally use MAME and the coco driver. The standalone emulator isn't much better. 

The websites that attempt to catalog TRS-80 software are basically trash heaps, which befits the nickname of the TRS-80 but makes use of the software that was made for it (and there was a lot) pretty difficult. The TRS-80 is among the last options I consider to try to get something to run across ported systems, but it has some exclusive adventure games and a few notable exclusives.

Much like the AppleII, the lack of a good repository for the software and its documentation is inexplicable given the popularity and importance of the platform in early home computing. 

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

----

There also is the possibility of using the trs80 DOS emulator within DOSBox to run TRS-80 games, I have done this with the Zurk games. 