<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / parallella-yoctobuild</sup>

### Introduction

This project uses [Yocto](http://www.yoctoproject.org/docs/latest/yocto-project-qs/yocto-project-qs.html) to provided an easy to use Linux build environment for the [Parallella board](https://www.parallella.org/) that includes a 16 core [Epiphany processor](http://www.adapteva.com/epiphanyiii).  Rather than leave the user to select the various meta-layers required, this project includes submodules with the required meta-layers.  This is important for the Parallella project where, for example, the oh ([Open Hardware](https://github.com/parallella/oh)) xilinx fpga is rapidly changing and it is sometimes difficult to get all the desired functionallity working.

One choice that has been made with this project is to build the Epiphany SDK ([libs](https://github.com/adapteva/epiphany-libs), [binutils](https://github.com/adapteva/epiphany-binutils-gdb), [gcc](https://github.com/adapteva/epiphany-gcc) and [newlib](https://github.com/adapteva/epiphany-newlib)) from source using the [meta-epiphany](https://github.com/peteasa/meta-epiphany/tree/elink-redesign) and [[meta-exotic|https://github.com/peteasa/meta-exotic/wiki/Home]] layers.  Alternatively the user may select to use the binary release of the Epiphany SDK by bitbaking the appropriate image from [meta-parallella](https://github.com/nathanrossi/meta-parallella).

Three branches are significant in this repository:

1. [elink-redesign branch](https://github.com/peteasa/parallella-yoctobuild/tree/elink-redesign) - latest working version using whatever it takes, perhaps using my build of the oh fpga
2. [parallella-elink-redesign branch](https://github.com/peteasa/parallella-yoctobuild/tree/parallella-elink-redesign) - adds a demonstration of how to add a new layer ([meta-example](https://github.com/peteasa/meta-example)) to modify the Yocto build
3. [yoctobuild](https://github.com/peteasa/parallella-yoctobuild/tree/yoctobuild) - (now rather dated) latest working version using official release of the fpga

The top level repository is [parallella](https://github.com/peteasa/parallella/wiki). I realise there is a lot to take in with this project so I have create a [Getting Started Guide](https://github.com/peteasa/parallella/wiki/Getting-started) and [Quick Start](https://github.com/peteasa/parallella/wiki/Quick-start) list of instructions.  [Feedback is always welcome](https://parallella.org/forums/viewtopic.php?f=49&t=3180), or if there is a specific issue with one of the repositories please create a new Issue on github.

### Navigation

| The Yocto Project | Troubleshooting notes | Developer notes | meta-exotic | Instructions for <br>contributors |
|:---:|:---:|:---:|:---:|:---:|
| [[images/nuvola/source_py.png]] | [[images/nuvola/core.png]] | [[images/nuvola/package_development.png]] | [[images/nuvola/source_py.png]] | [[images/nuvola/readme.png]] |
| [Yocto default project](https://github.com/peteasa/parallella-yoctobuild) | [[Troubleshooting notes|Troubleshooting-notes]] | [[Developer notes|Developer-notes]] | [[meta-exotic layer|https://github.com/peteasa/meta-exotic/wiki/Home]] | [[Instructions for contributors|Instructions-for-contributors]] |
