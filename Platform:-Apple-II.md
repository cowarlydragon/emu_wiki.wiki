Apple II

File formats: 
  5.25" floppy formats: .dsk .do .woz .nib 
  3.5" floppy formats: ?2mg? ?po?
  hard drive formats: hdv, po, chm

Emulators working: 

linappleii - 
- supported formats: nib, dsk, (others not yet tested)
- Installed from: I had to build this, I followed the INSTALL.md instructions and it worked
- BIOS: not needed I think
- CLI examples:
  - dsk file:   <path_to_linapple_binary> --autoboot --d1 <path_to_dsk_file>

MAME-standalone
- supported formats: 
  - 5.25 floppies: dsk, do, woz, nib (not tested)
  - 3.5 floppies: not sure, maybe 2mg / po?
  - Hard Drive: chm (not tested), hdv, po
  - run this for current info: <path_to_MAME> apple2e -listmedia
- Installed from: as part of MAME flatpak install and setup, see MAME platform notes
- BIOS: I needed a complete MAME romset, around 0.265
- CLI examples:
  - dsk file: <path_to_MAME> apple2e -rp <path_to_MAME_roms_dir> -flop1 <path_to_dsk_file> 
  - hdv file: <path_to_MAME> apple2ee -rp <path_to_MAME_roms_dir> -ramsize 8M -sl7 scsi -noautosave -hard1 <path_to_hdv_file> 
  - hdv iigs: <path_to_MAME> apple2gs -rp <path_to_MAME_roms_dir> -ramsize 8M -sl7 scsi -noautosave -hard1 <path_to_hdv_file> 

MAME-retroarch
- supported formats: 
  - 5.25 floppies: dsk, do, woz, nib (not tested)
  - 3.5 floppies: not sure, maybe 2mg / po?
  - Hard Drive: chm (not tested), hdv, po
  - run this for current info: 
    - <path_to_retroarch>  -L <path_to_retroarch_MAME_core> 'apple2e -listmedia'
- Installed from: as part of Retroarch install and setup, see Retroarch platform notes
- BIOS: I needed a complete MAME romset, around 0.265
- CLI examples:
  - dsk file: <path_to_retroarch>  -L <path_to_retroarch_MAME_core> 'apple2e -rp <path_to_MAME_roms_dir> -flop1 <path_to_dsk_file> '
  - hdv file: <path_to_retroarch>  -L <path_to_retroarch_MAME_core.so> 'apple2ee -rp <path_to_MAME_roms_dir> -ramsize 8M -sl7 scsi -noautosave -hard1 <path_to_hdv_file> '
  - hdv iigs: <path_to_retroarch>  -L <path_to_retroarch_MAME_core.so> 'apple2gs -rp <path_to_MAME_roms_dir> -ramsize 8M -sl7 scsi -noautosave -hard1 <path_to_hdv_file> '


Emulators "TODO": special forks of linapple, IIGS emulators like Kegs, WinAppleII via WINE, more

