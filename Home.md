# XRMC: X-Ray Monte Carlo

__XRMC__ is a Monte Carlo program for accurate simulation of X-ray imaging and spectroscopy experiments in heterogeneous samples. The use of the Monte Carlo method makes the code suitable for the detailed simulation of complex experiments on generic samples. Variance reduction techniques are used for reducing considerably the computation time compared to general purpose Monte Carlo programs. The program is written in c++ and has been tested on Linux, Mac OS X and MS Windows platforms.

## Installation instructions

### Compiling from source

In order to compile the software from source, please ensure that you have [xraylib](https://github.com/tschoonj/xraylib) installed, as well as a C++ compiler with OpenMP support (3.0 or higher).
We are currently extending the functionality of the program through the use of plug-ins. So far one plug-in has been written that allows for the simulation of ED-XRF detector response functions. Support for this plug-in requires that [XMI-MSIM](https://github.com/tschoonj/xmimsim) is installed at compile time.

### Windows binaries

An installer has been written that will facilitate deployment on the Windows operating system. Currently the included binaries are 32-bit only. The installation wizard will download and install its dependencies if necessary and/or required (xraylib and XMI-MSIM).
After installation, the user can launch simulations from the command-line through executing.

> `xrmc.exe inputfile`

The software can be easily removed using the Add/Remove Software utility in Control Panel

### Linux

#### Fedora, Centos, Scientific Linux

To facilitate the installation on RPM based Linux distributions, the package includes a spec file which can be used to produce RPM packages for linux distributions that support them (Fedora, Red Hat etc). The developers have built 64-bit RPM packages of XMI-MSIM for the Fedora 16/17/18 and Redhat EL/CentOS/Scientific Linux 6 distributions. These can be downloaded from the RPM repository that is hosted by the X-ray Microspectroscopy and Imaging research group of Ghent University. Access to this repository can be obtained as follows for Fedora distros:

> `su -c 'rpm -Uvh http://lvserver.ugent.be/yum/xmi-repo-key-fedora.noarch.rpm'`

and for Red Hat EL based distributions:

> `su -c 'rpm -Uvh http://lvserver.ugent.be/yum/xmi-repo-key-redhat.noarch.rpm'`

The XRMC packages themselves can then be downloaded using yum:

> `su -c 'yum install xrmc'`

Updates can be installed in a similar way:

> `su -c 'yum update xrmc'`

The XMI-MSIM plug-in can be installed with:

> `su -c 'yum install xrmc-xmimsim'`

#### Debian and Ubuntu

Packages were created for Debian and Ubuntu. Currently the following flavors are supported: Debian Squeeze, Ubuntu 12.04 Precise (LTS) and Ubuntu 12.10 Quantal.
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

When the sources.list file contains the correct download locations, update the apt cache by running:

> `sudo apt-get update`

After this, one can install XRMC by executing the following command:

> `sudo apt-get install xrmc`

The XMI-MSIM plug-in can be installed by executing 

> `sudo apt-get install xrmc-xmimsim`

 