Welcome to the ARTDAQ-Instructions wiki!

This wiki is meant to introduce new (and returning) users to installation of the artdaq products via the UPS infrastructure developed by Fermilab. The UPS system is designed to install multiple versions of software on a single system in a modular and portable way.

In the UPS infrastructure a "product" is a piece of software or otherwise distributable set of files that is tagged by a version, number, machine flavor (i.e Darwin-XX for OSX machines), and qualifiers for build specification. UPS is then designed to handle interdependencies between products in order to allow the user to efficiently switch between versions and build specifications with ease.

## Directory Definitions

First, you'll need to define some directories. I've added this section in because, to a new user, the directory framework of ups products can be confusing.

## Download Source Products

## Building

## Adding additional products to the build system using the multi-repository build (MRB) system

Define the following directories:
You’ll need to stash tarballs and download scripts in a temporary directory. I typically put things in /tmp/products
A "product directory" is the top level directory for the software. I put mine in $HOME/Dev/Products
Go to this link (it’s for the wrong bundle of packages, but has the right instruction): http://scisoft.fnal.gov/scisoft/bundles/art/v2_05_00/art-v2_05_00.html
Down at the bottom is a set of instructions for Building from Source
In this set of instructions are links to three scripts. Download these scripts to the temporary directory
Run each script in sequence
Each script needs a chmod +x
The correct command for the current setup of 