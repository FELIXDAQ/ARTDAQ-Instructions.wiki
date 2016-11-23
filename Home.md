Welcome to the ARTDAQ-Instructions wiki!

This wiki is meant to introduce new (and returning) users to the installation of the artdaq products via the UPS infrastructure developed by Fermilab. The UPS system is designed to install multiple versions of software on a single system in a modular and portable way.

In the UPS infrastructure a "product" is a piece of software or otherwise distributable set of files that is tagged by a version, number, machine flavor (i.e Darwin-XX for OSX machines), and qualifiers for build specification. UPS is then designed to handle interdependencies between products in order to allow the user to efficiently switch between versions and build specifications with ease.

## Directory Definitions

First, you'll need to define some directories. I've added this section in because, to a new user, the directory framework of ups products can be confusing.

To UPS, products live in top level directories. For now, we'll assume that your system will only have a single product directory, which we'll denote by PRODUCTS, and I'll assume that an environment variable of the same name has been set to a sensible location. For my personal machine, I set the directory to `$HOME/Dev/Products`. For production machines, I've seen locations such as `/protodune/felix/products/`.

For future use, software products that end up in this directory have a structure of:

~~~ bash
    INSTALL_PREFIX=$PRODUCTS/software_name/version/flavor_qualifiers/
~~~

While, this definition is not useful for setting up products, it's helpful to become familiar with how software will eventually be setup.

Finally, we need a temporary directory to use when downloading the tarballs that contain the software products. Once again, for personal use, I typically create a directory called `/tmp/products` when starting the build procedure, and I delete this once I am finished.

## Download Source Products and Building

* Open up a terminal and cd into the temporary directory. 
* Go to this link (it’s for the wrong bundle of packages, but has the right instructions and scripts): http://scisoft.fnal.gov/scisoft/bundles/art/v2_05_00/art-v2_05_00.html
* Download the three scripts found in the `Building From Source` section into your temporary directory. I like to use `wget` or `curl -OL`.
    * checkPrerequisites
    * pullProducts
    * buildFW
* As mentioned, you will need to `chmod +x` the scripts
* Before building, check out the version of artdaq you wish to build. The versions are listed [here](http://scisoft.fnal.gov/scisoft/bundles/artdaq/). Make sure that `buildcfg` and `manifest/*source*` are listed in the subdirectories. These contain the instructions for building the software.
* Run `checkPrerequisites`. As in the *other* instructions, you will need to fix any system dependencies.
* Run `pullProducts`.
    * Example: for a product directory: `/Users/kwierman/Dev/Products`, an artdaq version of `v1_13_03`, the command is:
        * `./pullProducts /Users/kwierman/Dev/Products/ source artdaq-1.13.03`
    * This will take some time. For me, this is equivalent to 1 coffee break.
* Run `buildFW`.
    * Example:
        * `./buildFW -b e10 /Users/kwierman/Dev/Products/ debug artdaq-1.13.03`
        * The `-b e10` flag is the current build system. You can find which one to use by looking in the manifest subdirectory of the [bundle version](http://scisoft.fnal.gov/scisoft/bundles/artdaq/), and seeing which flag the binary distributables are using.
        * The directory is the same one as before
        * The build specification is because I run `debug` on my personal machine and `prof` on my production machines.
        * The last argument is the product that I want to setup and the version number. This can once againbe found on scisoft.
        * I could have optionally added in more flags

## Known Issues

### Incorrect CXX_ABI errors
This bug requires time to replicate. I'll come back to this once I have time.

## Adding additional products to the build system using the multi-repository build (MRB) system