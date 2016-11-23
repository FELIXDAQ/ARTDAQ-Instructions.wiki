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
* Run `checkPrerequisites`. As in the *other* instructions

## Potential Issues

### Incorrect CXX_ABI errors


## Adding additional products to the build system using the multi-repository build (MRB) system