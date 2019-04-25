* **[Compiling from source](#compiling-from-source)**
* **[Windows installer](#windows-installer)**
* **[Linux binary packages](#linux): [Fedora, Centos and Scientific Linux](#fedora-centos-and-scientific-linux) and [Debian and Ubuntu](#debian-and-ubuntu)**
* **[Mac OS X](#mac-os-x)**

## Compiling from source

The source code can be downloaded from the **[XRMC downloads](http://lvserver.ugent.be/xrmc/files)** repository.
In order to compile the software from source, please ensure that you have [xraylib](https://github.com/tschoonj/xraylib) installed, as well as a C++ compiler with OpenMP support (v3.0 or higher).
We are currently extending the functionality of the program through the use of plug-ins. So far one plug-in has been written that allows for the simulation of ED-XRF detector response functions. Support for this plug-in requires that [XMI-MSIM](https://github.com/tschoonj/xmimsim) is installed at compile time.

After downloading the tarball, unpack and compile the source code using the following commands:

> `gunzip xrmc-version.tar.gz`

> `tar xvf xrmc-version.tar`

> `cd xrmc-version`

> `./configure`

> `make`

Optional, but recommended is to check if the compilation went well:

> `make check`

Finally installation is performed with:

> `make install`

The configure command takes several options (execute `./configure --help` to see a full list), the most important one being `--prefix=`, which is used to set the installation directory. The default value is `/usr/local`, which in most cases will require administrative privileges to install into.
On some Linux systems (RedHat based), you may have to run `ldconfig` after installation in order to have the xrmc executable link to the required shared libraries at runtime, provided that the xrmc shared library is installed in a location that is mentioned in `/etc/ld.so.conf`.
Otherwise you may have to adjust the LD_LIBRARY_PATH environment variable to correspond to the location where the xrmc shared library is installed (`${prefix}/lib64` or `${prefix}/lib` in most cases).
After installation, if the shell responds to the invocation of `xrmc` with a `command not found` error, you will have to modify the PATH environment variable to include the installation location of the xrmc executable, which should be `${prefix}/bin`

## Windows installer

An installer has been written that will facilitate deployment on the Windows operating system. Currently the included binaries are 32-bit only. The installation wizard will download and install its dependencies if necessary and/or required (xraylib and XMI-MSIM).
The Windows installer can be downloaded from **[XRMC downloads](http://lvserver.ugent.be/xrmc/files)** repository.

After installation, the user can launch simulations from the command-line through executing.

> `xrmc.exe inputfile`

The software can be easily removed using the Add/Remove Software utility in Control Panel

## Linux

### Fedora, Centos and Scientific Linux

To facilitate the installation on RPM based Linux distributions, the package includes a spec file which can be used to produce RPM packages for linux distributions that support them (Fedora, Red Hat etc). The developers have built 64-bit RPM packages of XRMC for the officially supported Fedora and Redhat EL/CentOS/Scientific Linux 6 and 7 distributions. These can be downloaded from the RPM repository that is hosted by the X-ray Microspectroscopy and Imaging research group of Ghent University. Access to this repository can be obtained as follows for Fedora distros:

> `su -c 'rpm -Uvh http://lvserver.ugent.be/yum/xmi-repo-key-fedora.noarch.rpm'`

for Red Hat EL 6 based distributions:

> `su -c 'rpm -Uvh http://lvserver.ugent.be/yum/xmi-repo-key-6.0-1.el6.noarch.rpm'`

and for Red Hat EL 7 based distributions:

> `su -c 'rpm -Uvh http://lvserver.ugent.be/yum/xmi-repo-key-7.0-1.el7.noarch.rpm'`

The XRMC packages themselves can then be downloaded using yum:

> `su -c 'yum install xrmc'`

Updates can be installed in a similar way:

> `su -c 'yum update xrmc'`

The XMI-MSIM plug-in can be installed with:

> `su -c 'yum install xrmc-xmimsim'`

### Debian and Ubuntu

Packages were created for Debian and Ubuntu. Currently the following flavors are supported: Debian Jessie and Stretch and several Ubuntu versions.
In order to access these packages using your favorite package manager, execute the following command to import our public key:

> `curl http://xmi-apt.tomschoonjans.eu/xmi.packages.key | sudo apt-key add -`

Next, add the package download location corresponding to your distribution to the /etc/apt/sources.list file (as root):

Debian Jessie:

      deb http://xmi-apt.tomschoonjans.eu/debian jessie stable
      deb-src http://xmi-apt.tomschoonjans.eu/debian jessie stable

Debian Stretch:

      deb http://xmi-apt.tomschoonjans.eu/debian stretch stable
      deb-src http://xmi-apt.tomschoonjans.eu/debian stretch stable

Ubuntu Trusty 14.04:

      deb [arch=amd64] http://xmi-apt.tomschoonjans.eu/ubuntu trusty stable
      deb-src http://xmi-apt.tomschoonjans.eu/ubuntu trusty stable

Ubuntu Xenial 16.04:

      deb [arch=amd64] http://xmi-apt.tomschoonjans.eu/ubuntu xenial stable
      deb-src http://xmi-apt.tomschoonjans.eu/ubuntu xenial stable

Ubuntu Bionic 18.04:

    deb [arch=amd64] http://xmi-apt.tomschoonjans.eu/ubuntu bionic stable
    deb-src http://xmi-apt.tomschoonjans.eu/ubuntu bionic stable

Ubuntu Cosmic 18.10:

    deb [arch=amd64] http://xmi-apt.tomschoonjans.eu/ubuntu cosmic stable
    deb-src http://xmi-apt.tomschoonjans.eu/ubuntu cosmic stable

Ubuntu Disco 19.04:

    deb [arch=amd64] http://xmi-apt.tomschoonjans.eu/ubuntu disco stable
    deb-src http://xmi-apt.tomschoonjans.eu/ubuntu disco stable

When the sources.list file contains the correct download locations, update the apt cache by running:

> `sudo apt-get update`

After this, one can install XRMC by executing the following command:

> `sudo apt-get install xrmc`

The XMI-MSIM plug-in can be installed by executing 

> `sudo apt-get install xrmc-xmimsim`

## Mac OS X

The easiest way to install XRMC on Mac OS X is through [Homebrew](http://brew.sh). After installing Homebrew, type in a terminal:

> `brew install homebrew/science/xrmc`

If the XMI-MSIM plug-in is required, type the following command instead:

> `brew install homebrew/science/xrmc --with-xmi-msim`


