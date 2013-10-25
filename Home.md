# XRMC: X-Ray Monte Carlo #

__XRMC__ is a Monte Carlo program for accurate simulation of X-ray imaging and spectroscopy experiments in heterogeneous samples. The use of the Monte Carlo method makes the code suitable for the detailed simulation of complex experiments on generic samples. Variance reduction techniques are used for reducing considerably the computation time compared to general purpose Monte Carlo programs. The program is written in C++ and has been tested on Linux, Mac OS X and MS Windows platforms.

The source code and the binary packages come with several examples and a detailed tutorial describing how to use the package.

XRMC is released under the terms of the [GPLv3](http://www.gnu.org/copyleft/gpl.html)

The software package is being developed at the University of Sassari by Bruno Golosio, Tom Schoonjans, Antonio Brunetti, Giovanni Luca Masala and Piernicola Oliva

## Installation instructions

* [Compiling from source](#compile_from_source)  
* [Windows installer](#windows_binaries)  
* [Linux binary packages](#linux_packages): [Fedora, Centos and Scientific Linux](#rpm_packages) and [Debian and Ubuntu](#deb_packages)
* [Mac OS X](#macports)  

### <a id="compile_from_source"></a>Compiling from source

The source code can be downloaded from the **[XRMC downloads](http://lvserver.ugent.be/xrmc/files)** repository.
In order to compile the software from source, please ensure that you have [xraylib](https://github.com/tschoonj/xraylib) installed, as well as a C++ compiler with OpenMP support (3.0 or higher).
We are currently extending the functionality of the program through the use of plug-ins. So far one plug-in has been written that allows for the simulation of ED-XRF detector response functions. Support for this plug-in requires that [XMI-MSIM](https://github.com/tschoonj/xmimsim) is installed at compile time.

After downloading the tarball, unpack and compile the source code using the following commands:

> `unzip xrmc-version.tar.gz`

> `tar xvf xrmc-version.tar`

> `cd xrmc-version`

> `./configure`

> `make`

Optional, but recommended is to check if the compilation went well:

> `make check`

Depending on the requested install location, it may be necessary to perform the installation as a user with administrative privileges

> `make install`

### <a id="windows_binaries"></a>Windows installer

An installer has been written that will facilitate deployment on the Windows operating system. Currently the included binaries are 32-bit only. The installation wizard will download and install its dependencies if necessary and/or required (xraylib and XMI-MSIM).
The Windows installer can be downloaded from **[XRMC downloads](http://lvserver.ugent.be/xrmc/files)** repository.

After installation, the user can launch simulations from the command-line through executing.

> `xrmc.exe inputfile`

The software can be easily removed using the Add/Remove Software utility in Control Panel

### <a id="linux_packages"></a>Linux

#### <a id="rpm_packages"></a>Fedora, Centos, Scientific Linux

To facilitate the installation on RPM based Linux distributions, the package includes a spec file which can be used to produce RPM packages for linux distributions that support them (Fedora, Red Hat etc). The developers have built 64-bit RPM packages of XRMC for the Fedora 16-19 and Redhat EL/CentOS/Scientific Linux 6 distributions. These can be downloaded from the RPM repository that is hosted by the X-ray Microspectroscopy and Imaging research group of Ghent University. Access to this repository can be obtained as follows for Fedora distros:

> `su -c 'rpm -Uvh http://lvserver.ugent.be/yum/xmi-repo-key-fedora.noarch.rpm'`

and for Red Hat EL based distributions:

> `su -c 'rpm -Uvh http://lvserver.ugent.be/yum/xmi-repo-key-redhat.noarch.rpm'`

The XRMC packages themselves can then be downloaded using yum:

> `su -c 'yum install xrmc'`

Updates can be installed in a similar way:

> `su -c 'yum update xrmc'`

The XMI-MSIM plug-in can be installed with:

> `su -c 'yum install xrmc-xmimsim'`

#### <a id="deb_packages"></a>Debian and Ubuntu

Packages were created for Debian and Ubuntu. Currently the following flavors are supported: Debian Squeeze, Ubuntu 12.04 Precise (LTS), Ubuntu 12.10 Quantal and Ubuntu 13.04 Raring.
In order to access these packages using your favorite package manager, execute the following command to import our public key:

> `curl http://lvserver.ugent.be/apt/xmi.packages.key | sudo apt-key add -`

Next, add the package download location corresponding to your distribution to the /etc/apt/sources.list file (as root):

Debian Squeeze:

    deb http://lvserver.ugent.be/apt/debian squeeze stable  
    deb-src http://lvserver.ugent.be/apt/debian squeeze stable

Ubuntu Precise 12.04:

    deb [arch=amd64] http://lvserver.ugent.be/apt/ubuntu precise stable  
    deb-src http://lvserver.ugent.be/apt/ubuntu precise stable

Ubuntu Quantal 12.10:

    deb [arch=amd64] http://lvserver.ugent.be/apt/ubuntu quantal stable  
    deb-src http://lvserver.ugent.be/apt/ubuntu quantal stable  

Ubuntu Raring 13.04:

    deb [arch=amd64] http://lvserver.ugent.be/apt/ubuntu raring stable  
    deb-src http://lvserver.ugent.be/apt/ubuntu raring stable  

When the sources.list file contains the correct download locations, update the apt cache by running:

> `sudo apt-get update`

After this, one can install XRMC by executing the following command:

> `sudo apt-get install xrmc`

The XMI-MSIM plug-in can be installed by executing 

> `sudo apt-get install xrmc-xmimsim`

### <a id="macports"></a>Mac OS X

A request has been submitted to [Macports](www.macports.org) for inclusion of XRMC into their repository. Installation instructions will be given when the package has been accepted. Until then, please compile XRMC from source according to the instructions in 


## Features

### Source

* Monochromatic or polychromatic
* Spectrum and polarization read from datafile
* Position and divergence can be defined
* X-ray tube systems as well as synchrotron sources can be defined

### Sample: geometric description

* Geometric shapes defined using QUADRICS (planes, cylinders, ellipsoids,…)
* Objects defined by specifying the quadrics at their boundaries
* Composition and density defined for each object

### Detector

* Single element or detector array
* Detector position, orientation, pixel size
* Minimum energy, maximum energy and binning can be defined
* Each pixel can emulate a MCA
* ED-XRF detector convolution routines using the [XMI-MSIM plug-in](https://github.com/tschoonj/xmimsim)

### Interaction types

* Photoelectric absorption, fluorescent emission: K and L lines
* Rayleigh (elastic) scattering
* Compton (inelastic) scattering
* Data and calculations based on [xraylib](https://github.com/tschoonj/xraylib)

### Upcoming

* [Graphical User Interface](https://github.com/golosio/XRayStudio)
* Voxel based description of the sample
* Phase contrast imaging simulation
* Dose calculation

## Example of simulated radiographic images

![Example of simulated radiographic images](http://lvserver.ugent.be/xrmc/XRMC_files/examples.png)

## Comparison between the simulated and the measured spectrum in a fluorescence spectroscopy experiment

![Comparison between the simulated and the measured spectrum in a fluorescence spectroscopy experiment](http://lvserver.ugent.be/xrmc/XRMC_files/fluor.png)