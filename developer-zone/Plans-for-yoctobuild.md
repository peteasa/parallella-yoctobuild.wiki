<sup>[[Home]] / [Developers notes](Developers-notes) / How to get involved / Plans</sup>

What would you like to see here?

## Next steps

Confirm Poky changes adding Epiphany are good and submit these to Yocto

- Once confirmed, remove Poky copy from project

Create new branch "next" and 

- TODO create autotoolsTarget.bbclass<br>
 modify epiphany-elf-binutils.inc<br>
 modify epiphany-elf-gcc-common.inc<br>
 modify epiphany-elf-newlib-common.inc<br>
- TODO create crossTarget.bbclass<br>
 modify epiphany-elf-binutils-cross.inc<br>
 modify epiphany-elf-gcc-cross.inc<br>
- TODO create cross-canadianTarget.bbclass<br>
 modify epiphany-elf-binutils-cross-canadian.inc<br>
 modify epiphany-elf-gcc-cross-canadian.inc<br>
- TODO for Epiphany SDK create <br>
 epiphany-elf-libgloss-crosssdk.bb<br>
 epiphany-elf-newlib-crosssdk.bb<br>
 epiphany-elf-gcc-runtime-crosssdk.bb<br>
 epiphany-elf-libgcc-crosssdk.bb<br>
- TODO build Epiphany SDK in target build
- TODO build Epiphany SDK in pokysdk build
