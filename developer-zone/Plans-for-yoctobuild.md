<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|Home]] / [Developer notes](Developer-notes) / Plans</sup>

What would you like to see here?

## Next steps

Confirm Poky changes adding Epiphany are good and submit these to Yocto

- DONE Patches submitted to Yocto for inclusion in some future build
- INPROGRESS Once confirmed, remove Poky copy from project

- DONE At least one other person has confirmed the numbers

TODO Create example epiphany-example project - for example hello-world
TODO Create example project - for example a DMA tutorial

Make as much as possible of the Epiphany gcc build generic and submit new layer to Yocto

- DONE Prove meta-epiphany gcc and elib on target and in SDK
- DONE Split generic parts into meta-exotic
- DONE Submit meta-exotic and meta-epiphany to Yocto project as new layers
- TODO Create meta-avr or some other layer and prove meta-exotic with a second CPU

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