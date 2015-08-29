<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|Home]] / [Developers notes](Developers-notes) / How to get involved / Plans</sup>

What would you like to see here?

## Next steps

Confirm Poky changes adding Epiphany are good and submit these to Yocto

- DONE Patches submitted to Yocto for inclusion in some future build
- TODO Once confirmed, remove Poky copy from project

- DONE At least one other person has confirmed the numbers

TODO Create example epiphany-example project - for example hello-world
TODO Create example project - for example a DMA tutorial

DONE Create new branch "RefactorAndYoctoSDK" and 

- DONE create autotoolsTarget.bbclass<br>
 modify epiphany-elf-binutils.inc<br>
 modify epiphany-elf-gcc-common.inc<br>
 modify epiphany-elf-newlib-common.inc<br>
- DONE create crossTarget.bbclass<br>
 modify epiphany-elf-binutils-cross.inc<br>
 modify epiphany-elf-gcc-cross.inc<br>
- DONE create cross-canadianTarget.bbclass<br>
 modify epiphany-elf-binutils-cross-canadian.inc<br>
 modify epiphany-elf-gcc-cross-canadian.inc<br>
- DONE for Yocto SDK create <br>
 epiphany-elf-libgloss-nativesdk.bb<br>
 epiphany-elf-newlib-nativesdk.bb<br>
 epiphany-elf-gcc-runtime-nativesdk.bb<br>
 epiphany-elf-libgcc-nativesdk.bb<br>
- DONE build Epiphany SDK in target build
- DONE build Epiphany SDK in pokysdk build
- DONE merge RefactorAndYoctoSDK -> yoctobuild