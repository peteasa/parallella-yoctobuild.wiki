<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|Home]] / [[Developer notes|Developer-notes]] / Basic syntax</sup>

- **Basic syntax** - http://www.yoctoproject.org/docs/current/bitbake-user-manual/bitbake-user-manual.html#basic-syntax - variables +=, .=, =. etc <br>
- **Variables** https://devmanual.gentoo.org/ebuild-writing/variables/index.html - ${PN} etc <br>
 - RDEPEND https://devmanual.gentoo.org/eclass-reference/ebuild/index.html - run time dependencies<br>
- **Cookbooks** https://wiki.yoctoproject.org/wiki/Cookbook:Appliance:Startup_Scripts<br>
- **Style Guide** http://openembedded.org/wiki/Styleguide
- **Creating layers** http://www.openembedded.org/wiki/Creating_a_new_Layer

####Scope

Configuration is global ie `conf/local.conf` will be read for all layers.  See `poky/meta/conf/bitbake.conf` to find the order that the various `.conf` files are parsed<br>
Variables defined in `.bb`, `.bbclass` or `.inc` files are local to that recipe.<br>

####Sharing layer definitions

Recipe can inherit from a class http://www.yoctoproject.org/docs/current/bitbake-user-manual/bitbake-user-manual.html#inherit-directive or require a file http://www.yoctoproject.org/docs/current/bitbake-user-manual/bitbake-user-manual.html#require-inclusion 

####Basics

Machine ([MACHINE_FEATURES](http://www.yoctoproject.org/docs/current/ref-manual/ref-manual.html#var-MACHINE_FEATURES)) - available in the file system of the target<br>
Distribution ([DISTRO_FEATURES](http://www.yoctoproject.org/docs/current/ref-manual/ref-manual.html#var-DISTRO_FEATURES)) - available and configured in the distribution<br>

####Overrides

Ref: http://www.crashcourse.ca/wiki/index.php/BitBake_Overrides<br>
These can be used to provide either a default value or specific values for particular machines for example:<br>
```
SRCREV_machine ?= "${SRCREV}"
```
To better understand the variable overrides search for the variable of interest in the output of the [bitbake -e](http://www.yoctoproject.org/docs/current/bitbake-user-manual/bitbake-user-manual.html#usage-and-syntax) command for that recipe (for example `bitbake -e gcc` will show all the variables used in the gcc build).

