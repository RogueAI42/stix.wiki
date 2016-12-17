## Tools Needed

### RAD WINE Wrappers

These are another package of mine, found at https://github.com/RogueAI42/rad-wine-wrappers, and they are a collection of shell scripts which simply invoke the tools from RAD Studio under WINE. RAD Studio itself is a development package by Embarcadero, and it is useful here for the TASM32 assembler which is used to assemble EXP32.ASM.

### Virtual Pascal

This is the only Linux-compatible Pascal compiler which can build stix. It can be found at http://outpostbbs.net/files/vp21b279.zip, but the install program doesn't work anymore, so you have to install everything manually, which is unintuitive and tedious. If you're on Arch, you should use the PKGBUILD I made for Virtual Pascal, which can be found in the AUR as "vp". If you're not on Arch, you should probably still look at the PKGBUILD to see how you can install it for yourself on your distro.

## Compiling

There is now an Autotools build system for stix, making it simple to compile. Just run

`autoreconf -i`

to produce a configure script. Next, run

`./configure; make`

to compile stix. You can also run

`make install`

as root to install it system-wide.
`