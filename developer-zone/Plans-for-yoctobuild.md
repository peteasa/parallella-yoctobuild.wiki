<sup>[[Home]] / [Developers notes](Developers-notes) / How to get involved / Plans</sup>

What would you like to see here?

## Next steps

Confirm Poky changes adding Epiphany are good and submit these to Yocto

:Once confirmed, remove Poky copy from project

Create new branch "next" and 

- TODO create autotoolsTarget.bbclass
..* modify epiphany-elf-binutils.inc
..* modify epiphany-elf-gcc-common.inc
..* modify epiphany-elf-newlib-common.inc
- TODO create crossTarget.bbclass
..* modify epiphany-elf-binutils-cross.inc
..* modify epiphany-elf-gcc-cross.inc
- TODO create cross-canadianTarget.bbclass
..* modify epiphany-elf-binutils-cross-canadian.inc
..* modify epiphany-elf-gcc-cross-canadian.inc
- TODO for Epiphany SDK create 
..* epiphany-elf-libgloss-crosssdk.bb
..* epiphany-elf-newlib-crosssdk.bb
..* epiphany-elf-gcc-runtime-crosssdk.bb
..* epiphany-elf-libgcc-crosssdk.bb
- TODO build Epiphany SDK in target build
- TODO build Epiphany SDK in pokysdk build