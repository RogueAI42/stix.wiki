## Tools Needed

### Wine

This can be obtained from http://winehq.org. Most distros also have a package for it in their repositories. Don't worry! You only need Wine at compile time - the result is a native Linux executable.

### TASM32

This is Borland's assembler. It is now officially distributed bundled with other software by Embarcadero. I found a working copy in this package: http://altd.embarcadero.com/download/radstudio/10.1/radstudio10_1_upd2_esd.exe, which is an Inno Setup installer. You can extract it using innoextract, and TASM32 will be found at app/bin/tasm32.exe, ready to be launched using Wine. Alternatively, you can probably just run the installer with Wine, but I haven't tried.

### Virtual Pascal

This is the only Linux-compatible Pascal compiler which can build stix. It can be found at http://outpostbbs.net/files/vp21b279.zip, but the install program doesn't work anymore, so you have to install everything manually, which is unintuitive and tedious. If you're on Arch, you should use the PKGBUILD I made for Virtual Pascal, which can be found in the AUR as "vp". If you're not on Arch, you should probably still look at the PKGBUILD to see how you can install it for yourself on your distro.

## Compiling

First, you'll need to assemble EXP32.ASM. Take your copy of tasm32.exe and place it in EXP_32, open up a terminal in that directory and run:

`wine tasm32.exe EXP32.ASM`

which will produce EXP32.OBJ. Now,

`cd ..`

to go back to the main source of stix. Run

`vp`

to open up the Virtual Pascal IDE. Unless you're running as root (don't do that), you will need to change some configuration options under Options>Directories to make it compile programs somewhere where you have write access. I use ~/vp/out.%p for my "Exe output directory" and ~/vp/out.%p/units for my "Output directory" - %p will translate to "w32", "os2", or (as in our case) "lnx", depending on the target of your program. Whatever you choose, make sure both locations exist and are writable by your current user, then click OK. From the File menu, choose Open and open stix.pas. Then choose Build from the Run menu. You should get an "Error 14: Invalid file name". Choose Exit from the File menu, then change to your output directory. Run

`pe2elf stix.exe`

and a new file called "stix" will be produced. Run

`chmod +x stix`

to make it executable, and you now have a native Linux binary of stix.