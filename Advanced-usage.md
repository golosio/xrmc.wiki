* **[Direction-dependent beam intensity and energy spectrum](#direction-dependent-beam-intensity-and-energy-spectrum)**
	* **[The anisotropicsource and the intensityscreen devices](#the-anisotropicsource-and-the-intensityscreen-devices)**
	* **[The beamsource and the beamscreen devices](#the-beamsource-and-the-beamscreen-devices)**
* **[Simulation of a realistic imaging detector response](#simulation-of-a-realistic-imaging-detector-response)**
* **[Radionuclide sources](#radionuclide-sources)**
* **[Free-space propagation phase contrast imaging](#free-space-propagation-phase-contrast-imaging)**
* **[The XMI-MSIM plug-in](#the-xmi-msim-plug-in)**
	* **[Energy dispersive x-ray fluorescence detector response function](#energy-dispersive-x-ray-fluorescence-detector-response-function)**
	* **[Generic x-ray tube emission spectrum: Ebel model](#generic-x-ray-tube-emission-spectrum-ebel-model)**

This section covers some advanced topics that may be of interest to expert users. Some of the devices that will be discussed here inherit (remember: all devices are C++ objects) properties from other devices that have been explained in the [User guide](../wiki/User-guide#using-the-program).

## Direction-dependent beam intensity and energy spectrum

These paragraphs describes special devices used to define a beam with direction-dependent intensity and/or spectrum.

### The anisotropicsource and the intensityscreen devices

The _anisotropicsource_ and the _intensityscreen_ devices are used to describe a source with intensity that depends on the emission direction. Note that for these devices the energy spectrum does not depend on the direction: if the user desires that not only the intensity, but also the spectrum depends on the direction, he should rather use the _beamsource-beamscreen_ devices, described in the following section.

The anisotropicsource input file has exactly the same format as the [source file](../wiki/User-guide#the-source-file), the only differences being the device type, specified after the Newdevice command, and an additional input device, of the intensityscreen type.

#### anisotropicsource device file header

* Newdevice anisotropicsource
* _name_ (string)

#### Additional command

* IntensityScreenName _name_
	+ _name_ (string): intensityscreen input device name;

The intensityscreen device represents the beam intensity distribution on an ideal screen, located in an arbitrary position and with arbitrary orientation. The ideal screen is divided in pixels. The intensity distribution is defined by specifying the number of x-ray photons per seconds impinging on each pixel.

#### intensityscreen device file header

* Newdevice intensityscreen
* _name_ (string)

#### Commands

* NPixels _val1_ _val2_
	+ pixel number (N<sub>x</sub> &times; N<sub>y</sub>);
	+ _val1_ _val2_ (integer values): number of columns (N<sub>x</sub>) and rows (N<sub>y</sub>);
* PixelSize _val1_ _val2_
	+ pixel size (L<sub>x</sub> &times; L<sub>y</sub> , cm);
	+ _val1_ _val2_ (real values): rectangle sides (L<sub>x</sub> , L<sub>y</sub>);
* X _val1_ _val2_ _val3_
	+ _val1_ _val2_ _val3_ (real values) screen geometric center coordinates x, y, z;
* uk _val1_ _val2_ _val3_
	+ orientation: **k<sub>d</sub>** components (local z axis direction, i.e. normal to the screen surface);
	+ _val1_ _val2_ _val3_ (real values): k<sub>dx</sub>, k<sub>dy</sub>, k<sub>dz</sub>
* ui _val1_ _val2_ _val3_
	+ orientation: **i<sub>d</sub>** components (local x axis direction);
	+ _val1_ _val2_ _val3_ (real values): i<sub>dx</sub>, i<sub>dy</sub>, i<sub>dz</sub>
* InterpolFlag _val_
	+ _val_ (integer): use interpolation inside pixels (0/1)
* ImageFile _filename_
	+ _filename_ (string) name of the file containing the intensity distribution on the screen pixels. The file should contain N<sub>x</sub> &times; N<sub>y</sub> entries (one for each pixel) stored in C double format (64 bit real) with the x-running-faster ordering scheme.
* Rotate _val1_ _val2_ _val3_ _val4_ _val5_ _val6_ _val7_
	+ rotation of the screen around the axis passing through **x<sub>0</sub>** and with direction **u**:
	+ _val1_ _val2_ _val3_(real values): x<sub>0</sub>, y<sub>0</sub>, z<sub>0</sub>;
	+ _val4_ _val5_ _val6_(real values): u<sub>x</sub>, u<sub>y</sub>, u<sub>z</sub>;
	+ _val7_ (real) rotation angle θ (degrees);


### The beamsource and the beamscreen devices

The _beamsource_ and the _beamscreen_ devices are used to describe a source with both the intensity and the energy spectrum that depends on the emission direction.
The beamsource input file has exactly the same format as the [source file](../wiki/User-guide#the-source-file), the only differences being the device type, specified after the Newdevice command, and the input device, which is of type beamscreen instead of spectrum.

#### beamsource device file header

* Newdevice beamsource
* _name_ (string)

#### Input device command

The following command replaces the SpectrumName command used in the source device.

* BeamScreenName _name_
	+ _name_ (string): beamscreen input device name;

The beamscreen device represents the direction-dependent beam intensity and energy spectrum on an ideal screen, located in an arbitrary position and with arbitrary orientation. The ideal screen is divided in pixels and energy bins. The intensity distribution and the spectrum are defined by specifying, for each pixel and energy bin, the number of x-ray photons per seconds impinging on that pixel with energy inside that bin.

#### beamscreen device file header

* Newdevice beamscreen
* _name_ (string)

#### Commands

* NPixels _val1_ _val2_
	+ pixel number (N<sub>x</sub> &times; N<sub>y</sub>);
	+ _val1_ _val2_ (integer values): number of columns (N<sub>x</sub>) and rows (N<sub>y</sub>);
* PixelSize _val1_ _val2_
	+ pixel size (L<sub>x</sub> &times; L<sub>y</sub> , cm);
	+ _val1_ _val2_ (real values): rectangle sides (L<sub>x</sub> , L<sub>y</sub>);
* X _val1_ _val2_ _val3_
	+ _val1_ _val2_ _val3_ (real values) screen geometric center coordinates x, y, z;
* uk _val1_ _val2_ _val3_
	+ orientation: **k<sub>d</sub>** components (local z axis direction, i.e. normal to the screen surface);
	+ _val1_ _val2_ _val3_ (real values): k<sub>dx</sub>, k<sub>dy</sub>, k<sub>dz</sub>
* ui _val1_ _val2_ _val3_
	+ orientation: **i<sub>d</sub>** components (local x axis direction);
	+ _val1_ _val2_ _val3_ (real values): i<sub>dx</sub>, i<sub>dy</sub>, i<sub>dz</sub>
* InterpolFlag _val_
	+ _val_ (integer): use interpolation inside pixels (0/1)
* PolarizedFlag _val_
	+ _val_ (integer): unpolarized/polarized beam flag (0/1)
* LoopFlag _val_
	+ energy extraction method:
	+ _val_ = 0: extract random energies on the whole spectrum;
	+ _val_ = 1: loop over all energy bins;
* PhotonNum _val_
	+ _val_ (integer): multiplicity of simulated events for each energy bin;
* Emin _val_
	+ _val_ (real): minimum binning energy;
* Emax _val_
	+ _val_ (real): maximum binning energy;
* NBins _val_
	+ _val_ (integer): number of energy bins;
* ImageFile _filename_
	+ filename (string): name of the file containing the intensity/energy spectrum distribution on the screen pixels/bins. For unpolarized beam, the file should contain N<sub>bins</sub> &times; N<sub>y</sub> &times; N<sub>x</sub> entries (one for each pixel) stored in C double format (64 bit real) with the x-running- faster ordering scheme. For polarized beam, the file should contain 2 &times; N<sub>bins</sub> &times; N<sub>y</sub> &times; N<sub>x</sub> entries, with the x-polarized component in the first half and the y-polarized component in the second half of the file.
* Rotate _val1_ _val2_ _val3_ _val4_ _val5_ _val6_ _val7_
	+ rotation of the screen around the axis passing through **x<sub>0</sub>** and with direction **u**:
	+ _val1_ _val2_ _val3_(real values): x<sub>0</sub>, y<sub>0</sub>, z<sub>0</sub>;
	+ _val4_ _val5_ _val6_(real values): u<sub>x</sub>, u<sub>y</sub>, u<sub>z</sub>;
	+ _val7_ (real) rotation angle θ (degrees);

## Simulation of a realistic imaging detector response

A realistic imaging detector response can be simulated by issuing additional commands in the detectorarray input file. Such commands are used to define the detector _point spread function_ (PSF), the source size and the detector efficiency versus energy.
The x/y projections of the detector PSF and of the source size are modeled by the superposition of one or more Gaussian functions. Those function can be fixed (not dependent on energy) or energy dependent. In the latter case, the parameters of all Gaussians (height, mean, sigma) for each energy bin are loaded from a separate file.

#### Additional commands

* ConvolveFlag _val_
	+ _val_ (integer): Generates convoluted image (0/1);
* Z12 _val_
	+ _val_ (real value): Distance between object plane and detector, used to take into account source size in detector image convolution;
* EfficiencyFlag _val_
	+ _val_ (integer): flag for using efficiency versus energy before convolution (0/1); to use it, ConvolveFlag MUST also be activated.
* EfficiencyFile _filename_
	+ _filename_: name of the input file holding the efficiency;
	+ file format (ascii):
	+ &epsilon;<sub>1</sub>: efficiency for the first energy bin
	+ ...
	+ &epsilon;<sub>Nbins</sub>: efficiency for the last energy bin
* GaussPSFx _N_
	+ Gaussian model of detector PSF (x component): superposition of _N_ Gaussian functions (_N_ = 0 : disabled);
	+ h<sub>1</sub> x<sub>1</sub> &sigma;<sub>1</sub>: height, mean and standard deviation of the first Gaussian function;
	+ ...
	+ h<sub>N</sub> x<sub>N</sub> &sigma;<sub>N</sub>: height, mean and standard deviation of the _N_-th Gaussian function;
* GaussPSFy _N_
	+ Gaussian model of detector PSF (y component): superposition of _N_ Gaussian functions (_N_ = 0 : disabled);
	+ h<sub>1</sub> x<sub>1</sub> &sigma;<sub>1</sub>: height, mean and standard deviation of the first Gaussian function;
	+ ...
	+ h<sub>N</sub> x<sub>N</sub> &sigma;<sub>N</sub>: height, mean and standard deviation of the _N_-th Gaussian function;
* GaussPSFxBinFile _N_ _filename_
	+ Energy dependent Gaussian model of detector PSF (x component): superposition of _N_ Gaussian functions (_N_ = 0 : disabled);
	+ _filename_ (string): name of the input file holding Gaussian function parameters; input file format (ascii): 3 _N_ columns with height, mean and sigma of the _N_ Gaussian functions for each energy bin:
	+ h<sub>1</sub> x<sub>1</sub> &sigma;<sub>1</sub> h<sub>2</sub> x<sub>2</sub> &sigma;<sub>2</sub> ... h<sub>N</sub> x<sub>N</sub> &sigma;<sub>N</sub>: first energy bin
	+ ...
	+ h<sub>1</sub> x<sub>1</sub> &sigma;<sub>1</sub> h<sub>2</sub> x<sub>2</sub> &sigma;<sub>2</sub> ... h<sub>N</sub> x<sub>N</sub> &sigma;<sub>N</sub>: last energy bin
* GaussPSFyBinFile _N_ _filename_
	+ Energy dependent Gaussian model of detector PSF (y component): superposition of _N_ Gaussian functions (_N_ = 0 : disabled);
	+ _filename_ (string): name of the input file holding Gaussian function parameters; input file format (ascii): 3 _N_ columns with height, mean and sigma of the _N_ Gaussian functions for each energy bin:
	+ h<sub>1</sub> x<sub>1</sub> &sigma;<sub>1</sub> h<sub>2</sub> x<sub>2</sub> &sigma;<sub>2</sub> ... h<sub>N</sub> x<sub>N</sub> &sigma;<sub>N</sub>: first energy bin
	+ ...
	+ h<sub>1</sub> x<sub>1</sub> &sigma;<sub>1</sub> h<sub>2</sub> x<sub>2</sub> &sigma;<sub>2</sub> ... h<sub>N</sub> x<sub>N</sub> &sigma;<sub>N</sub>: last energy bin
* GaussSourceX _N_
	+ Gaussian model or source x size: superposition of _N_ Gaussian functions (_N_ = 0 : disabled);
	+ h<sub>1</sub> x<sub>1</sub> &sigma;<sub>1</sub>: height, mean and standard deviation of the first Gaussian function;
	+ ...
	+ h<sub>N</sub> x<sub>N</sub> &sigma;<sub>N</sub>: height, mean and standard deviation of the _N_-th Gaussian function;
* GaussSourceY _N_
	+ Gaussian model or source y size: superposition of _N_ Gaussian functions (_N_ = 0 : disabled);
	+ h<sub>1</sub> x<sub>1</sub> &sigma;<sub>1</sub>: height, mean and standard deviation of the first Gaussian function;
	+ ...
	+ h<sub>N</sub> x<sub>N</sub> &sigma;<sub>N</sub>: height, mean and standard deviation of the _N_-th Gaussian function;
* GaussSourceXBinFile _N_ _filename_
	+ Energy dependent Gaussian model of source x size: superposition of _N_ Gaussian functions (_N_ = 0 : disabled);
	+ _filename_ (string): name of the input file holding Gaussian function parameters; input file format (ascii): 3 _N_ columns with height, mean and sigma of the _N_ Gaussian functions for each energy bin:
	+ h<sub>1</sub> x<sub>1</sub> &sigma;<sub>1</sub> h<sub>2</sub> x<sub>2</sub> &sigma;<sub>2</sub> ... h<sub>N</sub> x<sub>N</sub> &sigma;<sub>N</sub>: first energy bin
	+ ...
	+ h<sub>1</sub> x<sub>1</sub> &sigma;<sub>1</sub> h<sub>2</sub> x<sub>2</sub> &sigma;<sub>2</sub> ... h<sub>N</sub> x<sub>N</sub> &sigma;<sub>N</sub>: last energy bin
* GaussSourceYBinFile _N_ _filename_
	+ Energy dependent Gaussian model of source y size: superposition of _N_ Gaussian functions (_N_ = 0 : disabled);
	+ _filename_ (string): name of the input file holding Gaussian function parameters; input file format (ascii): 3 _N_ columns with height, mean and sigma of the _N_ Gaussian functions for each energy bin:
	+ h<sub>1</sub> x<sub>1</sub> &sigma;<sub>1</sub> h<sub>2</sub> x<sub>2</sub> &sigma;<sub>2</sub> ... h<sub>N</sub> x<sub>N</sub> &sigma;<sub>N</sub>: first energy bin
	+ ...
	+ h<sub>1</sub> x<sub>1</sub> &sigma;<sub>1</sub> h<sub>2</sub> x<sub>2</sub> &sigma;<sub>2</sub> ... h<sub>N</sub> x<sub>N</sub> &sigma;<sub>N</sub>: last energy bin

## Radionuclides sources

XRMC provides access to xraylib's database of commonly used X-ray and gamma emitting radionuclides. Instead of defining all the emitted energies and corresponding intensities in a _spectrum_ device, use the _radionuclide_ device, which inherits from the former.

#### radionuclide device file header

* Newdevice radionuclide
* _name_ (string)

#### Commands

* Unit _val_
	+ Radioactive activity unit
	+ _val_ (string): must be either mCi, Ci, GBq or Bq. mCi is the default.
* Activity _val_
	+ _val_ (strictly positive real number): number of desintegrations per second. 100 is the default.
* RadioNuclideSource _val_
	+ _val_ (string): type of source. For a list of available sources, check out the [xraylib online calculator](http://lvserver.ugent.be). 
* LoopFlag _val_
	+ energy extraction method:
	+ _val_ = 0: extract extract random energies on the whole spectrum;
	+ _val_ = 1: loop on all lines and sampling points;
* LinePhotonNum _val_
	+ _val_ (integer): multiplicity of events for each line in spectrum;
* End
	+ End of file.

## Free-space propagation phase contrast imaging

The x-ray phase contrast imaging techniques are based on the observation of interference patterns produced when an x-ray beam partially or totally coherent crosses an object characterized by variation in the real part of the refractive index with position. In a typical setup for this type of experiment, the radiation produced by a relatively small x-ray source acquires partial coherence during propagation in free space, crosses an object placed at relatively large distance from the source, and produces an image on an observation plane (screen).

The method used by XRMC for phase contrast imaging simulation is described in ref. [4]. Such method can be used for monochromatic as well as for polychromatic sources. Furthermore, while other methods are valid only in the approximation of relatively large source-object distance, the method used by XRMC is suitable also in the case of small source-object distance. On the other hand, the thin-sample approximation is used: assuming that the object is thin along the radiation propagation direction, the deviation of the x-ray paths inside the object from straight lines can be neglected.

Phase contrast imaging experiments can be simulated in XRMC by using the special device _phcdetector_, which inherits all the variable names and commands of the [detectorarray](../wiki/User-guide#the-detector-file) device, but has additional commands specific for phase contrast imaging. All the devices that can be used for imaging experiments can also be used for phase contrast imaging, except for the detectorarray device, which is replaced by the phcdetector device.

**Note**: the detector pixel size Lx × Ly must satisfy the inequality:

![equation](http://latex.codecogs.com/svg.latex?L_x%5Ctimes%20L_y%5Cll%20Z_%7B12%7D%5Ctimes%5Clambda)

where Z<sub>12</sub> is the object detector distance and &lambda; is the radiation wavelength;

#### phcdetector device file header

* Newdevice phcdetector
* _name_ (string)

#### Additional commands

* Z<sub>12</sub> _val_
	+ _val_ (real value): Distance between object plane and detector;
* NScreenBorder _val1_ _val2_
	+ additional rows and columns at the top, bottom, left and right sides of the detector (NB<sub>x</sub> &times; NB<sub>y</sub>);
	+ _val1_ _val2_ (integer values): number of additional columns (NB<sub>x</sub>) at the left and right sides, and additional rows (NB<sub>y</sub>) at the top and bottom of the detector; the simulation is extended to those additional pixels in order to avoid discontinuities at the border in the simulated phase contrast image. If you are not sure of which values you should use, simply do not use this command, so that the default values will be used.
* NInterpBorder _val1_ _val2_
	+ additional rows and columns at the top, bottom, left and right sides of the detector, used for interpolation (NIB<sub>x</sub> &times; NIB<sub>y</sub>);
	+ val1, val2 (integer values): number of additional columns (NIB<sub>x</sub>) at the left and right sides, and additional rows (NIB<sub>y</sub>) at the top and bottom of the detector; those additional pixels are not included in the simulation, but they are used to interpolate the complex values of the transmission function from the border of the simulated image to the flat field values, to avoid discontinuities at the border in the simulated phase contrast image. If you are not sure of which values you should use, simply do not use this command, so that the default values will be used. 

## The XMI-MSIM plug-in

A plug-in was developed that allows xrmc to exploit some of the capabilities of the [XMI-MSIM](https://github/tschoonj/xmimsim/wiki) package. This requires however, that when compiling XRMC, a full installation of XMI-MSIM is already present on the system. In order to obtain XMI-MSIM, the user is referred to XMI-MSIMs [Download and installation instructions](https://github.com/tschoonj/xmimsim/wiki/Installation-instructions).

For users interested in writing plug-ins for XRMC, it is highly recommended to have a look at the source code of the XRMC-XMI-MSIM plug-in for inspiration.

### Energy dispersive x-ray fluorescence detector response function

XMI-MSIM contains a number of routines that allow one to generate a detector response function for energy-dispersive x-ray fluorescence (ED-XRF) detectors. This is includes support for the Gaussian detector broadening, escape peaks (fluorescence and Compton) as well as peak pile-up (sum peaks).

For a full description, the reader is referred to [Schoonjans et al (2012)](http://dx.doi.org/10.1016/j.sab.2012.03.011).

Invoking this detector response function is done in XRMC through defining a _detectorconvolute_ device, which inherits from [detectorarray](../wiki/User-guide#the-detector-file).

#### detectorconvolute device file header

* Newdevice detectorconvolute
* _name_ (string)

#### Additional commands

* CrystalPhase _name_
	+ _name_ (string): name of the phase (material) of the detector crystal;
* WindowPhase _name_
	+ _name_ (string): name of the phase (material) of the detector window;
* CrystalThickness _val_
	+ _val_ (real value): thickness (cm) of the phase (material) of the detector crystal;
* WindowThickness _val_
	+ _val_ (real value): thickness (cm) of the phase (material) of the detector window;
* PulseWidth _val_
	+ _val_ (real value): the time (s) necessary for the detector electronics to process one incoming pulse.
	+ This parameter is optional: leave it out if the simulation of the pulse pile-up is not required;
* FanoFactor _val_
	+ _val_ (real value): measure of the dispersion of a probability dis- tribution of the fluctuation of an electric charge in the detector. Very much detector type dependent;
* Noise _val_
	+ _val_ (real value): the result of random fluctuations in thermally generated leakage currents within the detector itself and in the early stages of the amplifier components. Contributes to the Gaussian broadening (keV);

### Generic x-ray tube emission spectrum: Ebel model

The _spectrum\_ebel_ device offered by the XMI-MSIM plug-in allows the user to generate x-ray tube emission spectra based on a number of parameters. The model that is implemented in XMI-MSIM is based on the work of Prof. Horst Ebel. More information can be found in his [1999](http://dx.doi.org/10.1002%2F%28SICI%291097-4539%28199907%2F08%2928%3A4%3C255%3A%3AAID-XRS347%3E3.0.CO%3B2-Y) and [2003](http://dx.doi.org/10.1002/xrs.610) papers.

This device inherits from the [spectrum](../wiki/User-guide#the-spectrum-file) device.

#### spectrum_ebel device file header

* Newdevice spectrum_ebel
* _name_ (string)

#### Additional commands

* TransmissionFlag (0/1)
	+ Setting this parameter to 1 will assume that the tube is of the transmission type, i.e. with cathode and window on opposing sides of the anode.
* TubeCurrent _val_
	+ _val_ (real value): the current of the x-ray tube (mA);
* TubeVoltage _val_
	+ _val_ (real value): the operating voltage of the x-ray tube (V);
* ElectronAngle _val_
	+ _val_ (real value): angle of electron incidence with respect to the anode target surface (degrees);
* XrayAngle _val_
	+ _val_ (real value): angle of x-ray take-off with respect to the anode target surface (degrees);
* IntervalWidth _val_
	+ _val_ (real value): width in keV of the intervals that make up the continuous part of the generated spectrum;
* AnodeMaterial _element_
	+ _element_ (string): the material that the anode is made of;
* AnodeDensity _val_
	+ _val_ (real value): the density of the anode material (g/cm&sup3;);
* AnodeThickness _val_
	+ _val_ (real value): the thickness of the anode material (cm);
	+ This parameter is only used when operating in transmission mode
* WindowMaterial _element_
	+ _element_ (string): the material that the tube window is made of;
* WindowDensity _val_
	+ _val_ (real value): the density of the tube window material (g/cm&sup3;);
* WindowThickness _val_
	+ _val_ (real value): the thickness of the tube window material (cm);
* FilterMaterial _element_
	+ _element_ (string): the material that the tube filter is made of;
* FilterDensity _val_
	+ _val_ (real value): the density of the tube filter material (g/cm&sup3;);
* FilterThickness _val_
	+ _val_ (real value): the thickness of the tube filter material (cm);





