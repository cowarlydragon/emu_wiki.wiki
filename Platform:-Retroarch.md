Retroarch is a godsend for Linux emulation. Linux always being the afterthought for emulator developers who much preferred windows, Retroarch revolutionized Linux emulation by abstracting and repackaging existing Windows emulators as "cores" using a standard API called "libretro", and a standard UI for the cores.

One of the reasons having lots of emulators for a platform was good is that not all features were implemented by every emulator. Here's a not-comprehensive list of features that the libretro api provides:

- screenshots
- saves
- save states
- rewind
- netplay
- achievements
- cheats / hacking
- native cheats / hacking
- softpatching / dynamic patching
- standard joypad and keyboard mapping
- remapping
- mouse, multi-mouse
- rumble
- sensors
- camera
- location
- disk control

On top of that, Retroarch provides a general facilities for other emulation features that often had to be directly baked into emulators, but because Retroarch abstracts the emulation and display in separate stages:

- a standardized cli interface (very important for me)
- Video capture
- scanline / display postprocessors like CRT simulators
- a core updater for new versions

The one downside is that for emulator devs, it kind of steals their thunder, and reduces them to "core developers". Also, each core effectively hard forks the emulator from the original, so that separate maintainers and bug-fixing efforts are needed. Retroarch cores are usually a step behind their progenitor projects in accuracy and certain key feature supports, so it is generally a good idea to also try to get the original emulator's cutting edge version working. 