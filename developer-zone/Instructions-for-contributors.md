<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|Home]] / [Developer notes](Developer-notes) / Instructions for contributors</sup>

Wow! You want to help? That's great!

This is how I started: [Contributing to open source](https://guides.github.com/activities/contributing-to-open-source/)

It helps if you have a [Parallella board](https://www.parallella.org/board/) to work with but it all depends what you want to help with!

parallella is the main super project for this project, as the name suggests it pulls together all things to do with development activities for the parallella board [Feedback is always welcome](https://parallella.org/forums/viewtopic.php?f=49&t=3180).

parallella-fpga is the part of this super project that handles the creation of the xilinx zc7010 / zc7020 fpga bit bin file from a simple make command.  So any board that uses the xilinx zynq chip could be of use.

parallella-yoctobuild is the part of this super project that handles Linux distribution build, again it helps if you have a parallella board! 

[meta-exotic](https://layers.openembedded.org/layerindex/branch/master/layer/meta-exotic/) is part of the parallella-yoctobuild yocto project.  meta-exotic is a generic yocto layer that should help build any cross compiler for a yocto based target that has some foreign microcontroller that needs to have software to control it.  So as this is generic any board that supports a yocto distribution would be of use.

Please feel free to contact me if you find an issue or want to help.

