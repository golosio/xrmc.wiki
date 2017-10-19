* **[Getting started](#getting-started)**
* **[Using the program](#using-the-program)**
	* **[The main input file](#the-main-input-file)**
	* **[The spectrum file](#the-spectrum-file)**
	* **[The source file](#the-source-file)**
	* **[The detector file](#the-detector-file)**
	* **[The composition file](#the-composition-file)**
	* **[The quadric array file](#the-quadric-array-file)**
	* **[The three-dimensional object geometry description file](#the-three-dimensional-object-geometry-description-file)**
	* **[The sample file](#the-sample-file)**
	* **[The output file](#the-output-file)**




## Getting started

This section contains some basic recommendations for new XRMC users.

* It can be useful to start working with existing examples, which are described in section 6. You should select the example that is the closest to the experimental conditions that you want to simulate. First, run the example as is and analyze the obtained results. Next, modify the example in order to replicate the desired simulation conditions. It is better that you modify one device file at a time, so that in case something does not work as expected, it should not be too hard to track down the origin of the problem.
* The current version of XRMC does not include tools to visualize the experimental setup. However, you can use the program itself to visualize radiographic projections of the sample. Even if you want to run a simulation with a single element detector (for instance if you are simulating a spectroscopy measurement) it can be useful to define also a second source and an array detector, such as those used in the imaging examples, loaded by a second input file, used only for visualization purpose. This way you can verify the sample geometry.
* If the sample geometry does not look as expected, try to visualize only one three-dimensional object at a time. You can do this easily by commenting all the lines corresponding to the other objects in the _geom3d_ file, as described in the [section covering the three-dimensional object geometry description file](#the-three-dimensional-object-geometry-description-file).
* When defining the geometric description of the sample, pay particular attention to XRMCs limitations in defining three-dimensional objects, as outlined in a [later section](#the-three-dimensional-object-geometry-description-file).

## Using the program

Before running XRMC, you must prepare the input files that describe the experimental setup that you want to simulate. Those files include a main input file, a parameter file and some device files. The term device refers to a C++ object that is created to be used by the simulation and whose parameters are loaded from the corresponding file. It is not necessarily a physical device. For instance, the phase (material) array and the sample are considered to be devices. Each device file consists of a header that specifies the type and name of the device, a list of commands or variable names, and finally the “End” command. The order of commands/variable names is generally not important, unless they are part of the same group (for instance, the atomic number and weight percent of the elements in a material), as described in the following paragraphs. Each command/variable name can be followed by one or more arguments (real values, integer values or strings, depending on the command). Command/variable names need not to be in the same line. Comments can be inserted in all input files by preceding them by any of the following characters: ';', '!' or '#'. XRMC is case sensitive. Most commands and variable names in the input files follow the CamelCase convention, i.e. the first letter of each concatenated word is capitalized. The following paragraphs describe the commands that can be used in all device files used by the program. Although all variables have a default value, and therefore most commands are not mandatory, it is strongly recommended to explicitly assign a value to all variables in the input files. 

### The main input file

The main input file specifies the commands for loading all device files, the command for running the simulation and the command for saving the output in a file. 
A device is created, and its parameters are loaded from a file, through the command:

* Load _filename_

where _filename_ is the name of the device file.  
The typical setup for x-ray imaging/spectroscopy simulations include the following devices:

1. a source ( _source_ device);
2. a spectrum ( _spectrum_ device);
3. a detector ( _detectorarray_ device);
4. a sample ( _sample_ device);
5. a phase (material) composition array ( _composition_ device);
6. a quadric array ( _quadricarray_ device);
7. a three-dimensional object geometry description ( _geom3d_ device).

The associated input files are described in the following sections.
The order of the “Load” commands is not relevant.
After such commands, the simulation can be started by the command

* Run _devicename_

where _devicename_ corresponds to the name of the device that controls the acquisition of the simulation results, i.e. in x-ray imaging/spectroscopy simulations the name of the _detectorarray_ device, as specified in the header of the corresponding file.
Finally, the result of the simulation is saved by the command

* Save _devicename_ _dataname_ _filename_

where _devicename_ has the same meaning as described for the previous command, _dataname_ is a name associated to the data that should be saved, and _filename_ is the name of the file used to save the results. The allowed entries for _dataname_ depend on the device; for the _detectorarray_ device  the only allowed entry is _Image_.

### The spectrum file

The source spectrum is modeled as the sum of two components: a set of discrete lines and a continuous component. The radiation can be unpolarized, partially polarized or totally polarized. The lines can have a Gaussian or a Dirac &delta; distribution (the latter one being simply a particular case of Gaussian distribution with &sigma; = 0).  Each line is specified by its mean energy E<sub>l</sub>, by its intensity I<sub>l</sub> and by &sigma;<sub>l</sub>.

In case of (partially or totally) polarized radiation, the intensity of the two components polarized along the local x and y directions are specified separately for each line.
The continuous component is defined by N samples at arbitrary energies  E<sub>1</sub>,... , E<sub>N</sub>, by specifying for each sample the corresponding height of the spectral distribution I<sub>1</sub>,... ,I<sub>N</sub>. The height of the distribution in the interval between two consecutive energies of the sample E<sub>i</sub>, E<sub>i+1</sub> is approximated by a linear function of E that goes from I<sub>i</sub> to I<sub>i+1</sub>, therefore the spectrum in each interval between two consecutive samples has a trapezoidal shape. The area of the trapezium (E<sub>i+1</sub> - E<sub>i</sub>)&times;(I<sub>i</sub> + I<sub>i+1</sub>)/2 represents the intensity of the interval. In case of (partially or totally) polarized radiation, the height of the x and y components are specified separately for each sample of the continuous component.
There are two possible ways of extracting the initial energy of x-ray photons produced by the source:

1. extract random energies on the whole spectrum: the photon initial energy is extracted using the whole spectrum itself as a probability distribution;
2. loop on all lines and on all intervals of the spectrum: a loop is made on all lines and on all intervals of the spectrum; the initial energy of the photon is extracted according to the probability distribution limited to the single line or to the single interval; the event is assigned a weight proportional to the line/interval intensity.

The first manner corresponds to the traditional Monte Carlo approach. Lines or regions of the spectrum with lower intensity are less represented in the generated statistic, no matter how important is the contribution that they give to the detected signal. There can be some drawback in this approach. For instance, if the spectrum has a relative low intensity at higher energies and if the sample is a strongly absorbing object, the statistic of events with higher energies will be low even though they give the most important contribution to the detected signal.
The second approach is closer to deterministic integration methods and should usually be preferred to the first one. All lines and all interval are equally represented in the generated statistic, and their relative probability is corrected by using the method of weighting the event.
If the second method is chosen, than for each interval of the continuous component there are two possible ways of extracting the photon energy:

1. extract the energy randomly according to the probability distribution inside the interval itself (which is modeled by a linear function, as discussed previously);
2. force the photon energy to be equal to the central energy of the interval.

The second method is the pure deterministic approach, and normally it should not be used. 
The program offers the opportunity to resample the continuous component after its definition. In this case, the user must specify the starting energy, the energy step and the number of points used for the resampling. The intensities Ii are then recalculated for the new values of E<sub>i</sub>. Normally this option will not be used, however it may be useful for variance reduction if the space between sampling energies in the continuous component definition is too large and a finer separation is desired or, in the opposite case, if the energy step in the initial definition of the spectrum is unnecessarily too small.

#### spectrum device file header

* Newdevice spectrum
* name (string)

#### Commands

* PolarizedFlag _val_
	+ specifies is the beam is polarized;
	+ _val_ = 0: unpolarized beam;
	+ _val_ = 1: polarized beam;
* LoopFlag _val_
	+ energy extraction method:
	+ _val_ = 0: extract extract random energies on the whole spectrum;
	+ _val_ = 1: loop on all lines and sampling points;
* ContinuousPhotonNum _val_
	+ _val_ (integer): multiplicity of events for each interval in spectrum;
* LinePhotonNum _val_
	+ _val_ (integer): multiplicity of events for each line in spectrum;
* RandomEneFlag _val_
	+ enable/disable random energy in each interval of the continuous spectrum;
	+ _val_ = 0: random energy disabled;
	+ _val_ = 1: random energy enabled (recommended);
* Lines
	+ specifies the discrete energy lines of the spectrum;
	+ energies and &sigma; are expressed in keV:
* N<sub>l</sub> (integer): Number of lines in the spectrum
* E<sub>1</sub> &sigma;<sub>1</sub> I<sub>1</sub> (real values): energy, width (rms) and intensity of the 1st line
* ...
* E<sub>Nl</sub> &sigma;<sub>Nl</sub> I<sub>Nl</sub> (real values): energy, width (rms) and intensity of the N-th line
	+ for polarized beams, or
* E<sub>1</sub> &sigma;<sub>1</sub> I<sub>x1</sub> I<sub>y1</sub> (real values): energy, width (rms) and intensities of the two polarization components of the 1st line
* ...
* E<sub>Nl</sub> &sigma;<sub>Nl</sub> I<sub>xNl</sub> I<sub>yNl</sub> (real values): energy, width (rms) and intensities of the two polarization components of the N-th line
* ContinuousSpectrumFile
	+ continuous component of the spectrum;
* N<sub>l</sub> (integer): Number sampling points in the continuous spectrum
* _filename_: name of the file containing the continuous spectrum;
	+ in the case of unpolarized beam, the file has the following format:
* E<sub>1</sub> I<sub>1</sub> (real values): energy and intensity of the 1st sampling point
* ...
* E<sub>Nl</sub> I<sub>Nl</sub> (real values): energy and intensity of the N-th sampling point
	+ while for polarized beam it has the following format:
* E<sub>1</sub> I<sub>x1</sub> I<sub>y1</sub> (real values): energy and intensities of the two polarization components of the 1st sampling point
* ...
* E<sub>Nl</sub> I<sub>xNl</sub> I<sub>yNl</sub> (real values): energy and intensities of the two polarization components of the N-th sampling point
* ContinuousSpectrum
	+ same as ContinuousSpectrumFile, but the spectrum is loaded inline rather than from an external file. Clearly, the _filename_ parameter is not used in this case
* Resample _val_
	+ _val_ = 0: do not resample continuous spectrum;
	+ _val_ = 1: resample continuous component of the spectrum;
	+ If _val_ = 1, the following arguments must also be provided:
* N<sub>R</sub> (integer): number of resampling points;
* E<sub>min</sub> (real): minimum resampling energy (keV);
* E<sub>max</sub> (real): maximum resampling energy (keV);
* End
	+ End of file.

The total number of generated events is given by the product of the multiplicities in the spectrum, in the interactions with the sample and in the detector pixels.


### The source file

The current version of the code assumes that the x-ray beam is produced by a point source or by an extended source with a three-dimensional Gaussian distribution. A local coordinate system is associated to the source, specified by the vector position of the origin rs and by the orthonormal unit vectors **i<sub>s</sub>**, **j<sub>s</sub>** and **k<sub>s</sub>** (see Fig. 1), which are the directions of the local x, y, and z axis, respectively. The local z axis represents the main source direction, while the local x and y axes are used to define the beam polarization and angular aperture. Let &theta;<sub>s</sub> and &phi;<sub>s</sub> be the polar and azimuthal angle, respectively, relative to the source coordinate system. The user can specify the angular apertures &theta;<sub>x</sub> and &theta;<sub>y</sub> in the x and in the y direction, respectively. In general, the angular aperture of the source is elliptical and it is defined by the inequality:
	
![equation](http://latex.codecogs.com/svg.latex?%5Ctheta%5E2%5Cleq%5Ctheta_x%5E2%5Ccos%5E2%5Cphi_s%2B%5Ctheta_y%5E2%5Csin%5E2%5Cphi_s)

The source intensity distribution is assumed to be uniform within the solid angle limited by this angular aperture.

#### source device file header

* Newdevice source
* _name_ (string)

#### Commands

* SpectrumName _name_
	+ _name_ (string): spectrum input device name;
* X _val1_ _val2_ _val3_
	+ _val1_ _val2_ _val3_ (real values) source x, y, z coordinates
* uk _val1_ _val2_ _val3_
	+ source orientation: **k<sub>s</sub>** components (local z axis direction, i.e. main source direction);
	+ _val1_ _val2_ _val3_ (real values): k<sub>sx</sub>, k<sub>sy</sub>, k<sub>sz</sub>
* ui _val1_ _val2_ _val3_
	+ source orientation: **i<sub>s</sub>** components (local x axis direction);
	+ _val1_ _val2_ _val3_ (real values): i<sub>sx</sub>, i<sub>sy</sub>, i<sub>sz</sub>
* Divergence _val1_ _val2_
	+ beam divergence;
	+ _val1_ _val2_ (real values): &theta;<sub>x</sub>, &theta;<sub>y</sub>
* Size _val1_ _val2_ _val3_
	+ Source size; the source is modeled as a three-dimensional Gaussian distribution:
	+ _val1_ _val2_ _val3_ (real values): &sigma;<sub>x</sub>, &sigma;<sub>y</sub>, &sigma;<sub>z</sub>;
* Rotate _val1_ _val2_ _val3_ _val4_ _val5_ _val6_ _val7_
	+ rotation of the source around the axis passing through **x<sub>0</sub>** and with direction **u**:
	+ _val1_ _val2_ _val3_ (real values): x<sub>0</sub>, y<sub>0</sub>, z<sub>0</sub>;
	+ _val4_ _val5_ _val6_ (real values): u<sub>0</sub>, u<sub>0</sub>, u<sub>0</sub>;
	+ _val7_ (real value) rotation angle &theta; (degrees);
* End
	+ End of file.

If **i<sub>s</sub>** is not perpendicular to **k<sub>s</sub>**, then xrmc will replace it with a vector parallel to the same plane, but perpendicular to **k<sub>s</sub>**. If **k<sub>s</sub>** or **i<sub>s</sub>** are not unit vectors then they will be normalized by the program. The vector **j<sub>s</sub>** is computed by the program, so that **i<sub>s</sub>**, **j<sub>s</sub>** and **k<sub>s</sub>** constitute an orthonormal basis set.

### The detector file

In general, the program can simulate two-dimensional array detectors with energy binning for each pixel. A single element detector can be simulated as a special case of array detector with only one pixel. The pixel shape can be defined as rectangular or elliptical. The latter possibility is particularly useful when a round, single element detector has to be simulated.
A local coordinate system is associated to the detector, specified by the vector position of its geometric center rd and by the orthonormal unit vectors **i<sub>d</sub>**, **j<sub>d</sub>** and **k<sub>d</sub>** (see Fig. 1), which are the directions of the local x, y, and z axis, respectively. The local z axis is perpendicular to the detector surface, while the local x and y axes are parallel to the detector rows and columns, respectively.
According to a variance reduction technique used in the code, each event is forced to end with a photon that reaches a pixel of the detector (and its weight is multiplied by a proper probability factor). The intersection between the last photon trajectory and the pixel can be a random position on the pixel surface, or it can be forced to be the midpoint of the pixel. The latter method is a _purely deterministic_ approach, and normally it should not be used.
The user has the possibility to simulate a statistical uncertainty on pixel counts based on Poisson statistics. In the traditional Monte Carlo approach the number of photons detected by each channel of each pixel is always an integer number. Using variance reduction techniques the events are weighted, therefore the estimated number of detected photons is a real number. However it is possible to round it to the closest integer number.
The weight associated to the probability that the last photon of an event reaches a detector pixel is proportional to a geometric efficiency factor &epsilon;<sub>&Omega;</sub>, which is related to the solid angle from the interaction point to the pixel surface. If the last interaction occurs at a distance from the pixel that is comparable or smaller than the pixel size, &epsilon;<sub>&Omega;</sub> can become very large. In order to avoid spikes in the signal on single pixels, it is useful to restrict &epsilon;<sub>&Omega;</sub>. The default value is 2&pi;. 
Two acquisition modalities are available:

1. fluence: each channel simply counts the number of photons that it detects;
2. energy fluence: each channel sums up the energy of the photons that it detects.

The energy response of the detector can eventually be taken into account by using the first modality with a sufficient number of energy bins and by a proper postprocessing of the acquisition.

#### detectorarray device file header:

* Newdevice detectorarray
* _name_ (string)

#### Commands

* SourceName _name_
	+ _name_ (string): source input device name;
* NPixels _val1_ _val2_
	+ pixel number (N<sub>x</sub> &times; N<sub>y</sub>);
	+ _val1_ _val2_ (integers): number of columns (N<sub>x</sub>) and rows (N<sub>y</sub>);
* PixelSize _val1_ _val2_
	+ pixel size (L<sub>x</sub> &times; L<sub>y</sub>, cm);
	+ _val1_ _val2_ (real values): rectangle sides (L<sub>x</sub>, L<sub>y</sub>);
* Shape _val_
	+ pixel shape:
	+ _val_ = 0: rectangular;
	+ _val_ = 1: elliptical;
* dOmegaLim _val_
	+ cut on &epsilon;<sub>&Omega;</sub> (if this entry is 0, then &epsilon;<sub>&Omega;</sub> is set to the default value 2&pi;);
	+ _val_ (real value) &epsilon;<sub>&Omega;</sub>;
* X _val1_ _val2_ _val3_
	+ _val1_ _val2_ _val3_ (real values) detector geometric center coordinates x, y, z;
* uk _val1_ _val2_ _val3_
	+ detector orientation: **k<sub>d</sub>** components (local z axis direction, i.e. normal with respect to the detector surface);
	+ _val1_ _val2_ _val3_ (real values): k<sub>dx</sub>, k<sub>dy</sub>, k<sub>dz</sub>
* ui _val1_ _val2_ _val3_
	+ detector source orientation: **i<sub>d</sub>** components (local x axis direction);
	+ _val1_ _val2_ _val3_ (real values): i<sub>dx</sub>, i<sub>dy</sub>, i<sub>dz</sub>
* ExpTime _val_
	+ _val_ (real value): exposure time (seconds)
* PhotonNum _val_
	+ _val_ (integer): multiplicity of simulated events per pixel;
* RandomPixelFlag _val_
	+ _val_ (integer): enable random point on pixels (0/1)
* PoissonFlag _val_
	+ _val_ (integer): enable Poisson noise on pixel counts (0/1)
* RoundFlag _val_
	+ _val_ (integer): round pixel counts to integer (0/1)
* HeaderFlag _val_
	+ _val_ (integer): use header in output file (0/1)
* AsciiFlag _val_
	+ _val_ (integer): use binary or ascii output file format (0/1)
* Rotate _val1_ _val2_ _val3_ _val4_ _val5_ _val6_ _val7_
	+ rotation of the detector around the axis passing through **x<sub>0</sub>** and with direction **u**:
	+ _val1_ _val2_ _val3_(real values): x<sub>0</sub>, y<sub>0</sub>, z<sub>0</sub>;
	+ _val4_ _val5_ _val6_(real values): u<sub>x</sub>, u<sub>y</sub>, u<sub>z</sub>;
	+ _val7_ (real) rotation angle θ (degrees);
* PixelType _val_
	+ Pixel content type:
	+ _val_ (integer): 0, 1, 2 or 3;
	+ 0: fluence;
	+ 1: energy fluence;
	+ 2: fluence with energy binning;
	+ 3: energy fluence with energy binning;

Only if energy binning is used, i.e. if pixel content type is 2 or 3:

* Emin _val_
	+ _val_ (real): minimum binning energy;
* Emax _val_
	+ _val_ (real): maximum binning energy;
* NBins _val_
	+ _val_ (integer): number of energy bins;
* SaturateEmin _val_
	+ _val_ (integer): saturate energies lower than Emin (0/1)
* SaturateEmax _val_
	+ _val_ (integer): saturate energies greater than Emax (0/1)
* End
	End of file.

If **i<sub>d</sub>** is not perpendicular to **k<sub>d</sub>**, then xrmc will replace it with a vector parallel to the same plane, but perpendicular to **k<sub>d</sub>**. If **k<sub>d</sub>** or **i<sub>d</sub>** are not unit vectors then they will be normalized by the program. The vector **j<sub>d</sub>** is computed by the program, so that **i<sub>d</sub>**, **j<sub>d</sub>** and **k<sub>d</sub>** constitute an orthonormal basis set.

### The composition file

The materials that compose the sample are called _phases_. A composition file is used to list all the phases and to characterize them by their mass density and by their composition, i.e. the chemical formulas and weight fractions of the compounds that compose them. Each phase is assumed to be homogeneous. Phases are referred to by their user-defined names. There is a predefined phase named _Vacuum_ with mass density equal to zero and no elements. This is the phase that fill the _universe_. If the user wants to simulate an experiment in a different medium (e.g. in air) he should first define it. However, only a finite region of space can be filled by a phase different from vacuum. The chemical formulas are parsed with the [CompoundParser](https://github.com/tschoonj/xraylib/wiki/The-xraylib-API-list-of-all-functions#wiki-compoundparser) function of _xraylib_: examples of accepted formulas are `H20` (water) and `Ca5(PO4)3F` (fluor apatite).

#### composition file header

* Newdevice composition
* _name_ (string)

#### Commands

* Phase _name_
	+ _name_ (string): material name; define a new material;
* NCompounds _val_
	+ _val_ (integer): number of compounds N<sub>e</sub> in the phase;
* Compound<sub>1</sub> w<sub>1</sub> (string, real): chemical formula and weight percent of the 1st compound;
* ...
* Compound<sub>Nc</sub> w<sub>Nc</sub> (string, real): chemical formula and weight percent of the N-th compound;
* Rho _val_
	+ _val_ (real): mass density of the phase (g/cm&sup3;);
* End
	+ End of file.

### The quadric array file

The sample geometry is described through a set of quadrics, which are used to define the surfaces of solid objects. A quadric is a surface in the three-dimensional space defined as the locus of zeros of a quadratic polynomial. The general quadric is defined by the algebraic equation:

![equation](http://latex.codecogs.com/svg.latex?%5Csum_%7Bi%2Cj%3D1%7D%5E3x_iQ_%7Bij%7Dx_j%2B%5Csum_%7Bi%3D1%7D%5E3P_ix_i%2BR%3D0)

If we define _x<sub>4</sub>_ = 1, then the general quadric may be compactly written in vector and matrix notation as:

![equation](http://latex.codecogs.com/svg.latex?xAx%5ET%3D0)

where _x_ =( _x<sub>1</sub>_ , _x<sub>2</sub>_ , _x<sub>3</sub>_ , _x<sub>4</sub>_ ), _x<sup>T</sup>_ the transpose of _x_ (a column vector) and _A_ is a 4 x 4 matrix with _A<sub>ij</sub>_ for _i_, _j_ = 1,...,3, _A<sub>4i</sub>_ = _A<sub>i4</sub>_ = _P<sub>i</sub>_ and _A<sub>44</sub>_ = _R_. The matrix _A_ must be symmetric, thus _A<sub>ij</sub>_ = _A<sub>ji</sub>_, &forall; _i_, _j_ = 1,...,4.
A quadric divides the space in two regions, one with _xAx<sup>T</sup>_ &gt; 0, the other with _xAx<sup>T</sup>_ &lt; 0.
We will call those two regions space _outside_ the quadric (or _external_ space) and space _inside_ the quadric (or _internal_ space), respectively, no matter whether the quadric is closed or not. Whenever a unit vector normal to the quadric surface has to be defined, by default we will assume that is is oriented toward the external space. Examples of quadrics are planes, ellipsoids, cylinders.

#### quadricarray file header

* Newdevice quadricarray
* _name_ (string)

#### Commands

* Quadric _A<sub>11</sub>_ _A<sub>12</sub>_ _A<sub>13</sub>_ _A<sub>14</sub>_ _A<sub>22</sub>_ _A<sub>23</sub>_ _A<sub>24</sub>_ _A<sub>33</sub>_ _A<sub>34</sub>_ _A<sub>44</sub>_ _[BlockTransformAll]_
    + Generic quadric defined by its elements contents. Since the matrix has to be symmetric, only 10 elements are used.
    + If the _BlockTransformAll_ keyword is added at the end of this command, then this quadric will be not be affected by any future _RotateAll_ or _TranslateAll_ commands.
* Plane _x<sub>0</sub>_ _y<sub>0</sub>_ _z<sub>0</sub>_ _u<sub>x</sub>_ _u<sub>y</sub>_ _u<sub>z</sub>_ _[BlockTransformAll]_
    + Plane containing the point ( _x<sub>0</sub>_ , _y<sub>0</sub>_ , _z<sub>0</sub>_ ) with normal vector ( _u<sub>x</sub>_ , _u<sub>y</sub>_ , _u<sub>z</sub>_ ).
    + If the _BlockTransformAll_ keyword is added at the end of this command, then this plane will be not be affected by any future _RotateAll_ or _TranslateAll_ commands.
* Ellipsoid _x<sub>0</sub>_ _y<sub>0</sub>_ _z<sub>0</sub>_ _R<sub>x</sub>_ _R<sub>y</sub>_ _R<sub>z</sub>_ _[BlockTransformAll]_
    + Ellipsoid with principal axis parallel to the main axis, centered in ( _x<sub>0</sub>_ , _y<sub>0</sub>_ , _z<sub>0</sub>_ ) with semi-axes _R<sub>x</sub>_ , _R<sub>y</sub>_ , _R<sub>z</sub>_ .
    + If the _BlockTransformAll_ keyword is added at the end of this command, then this ellipsoid will be not be affected by any future _RotateAll_ or _TranslateAll_ commands.
* CylinderX _y_ _z_ _R<sub>y</sub>_ _R<sub>z</sub>_ _[BlockTransformAll]_
    + Cylinder having the main axis parallel to the x axis with coordinates y, z on the yz plane, and having elliptical section with semi-axes _R<sub>y</sub>_ , _R<sub>z</sub>_ .
    + If the _BlockTransformAll_ keyword is added at the end of this command, then this cylinder will be not be affected by any future _RotateAll_ or _TranslateAll_ commands.
* CylinderY _x_ _z_ _R<sub>x</sub>_ _R<sub>z</sub>_ _[BlockTransformAll]_
    + Cylinder having the main axis parallel to the y axis with coordinates x, z on the xz plane, and having elliptical section with semi-axes _R<sub>x</sub>_ , _R<sub>z</sub>_ .
    + If the _BlockTransformAll_ keyword is added at the end of this command, then this cylinder will be not be affected by any future _RotateAll_ or _TranslateAll_ commands.
* CylinderZ _x_ _y_ _R<sub>x</sub>_ _R<sub>y</sub>_ _[BlockTransformAll]_
    + Cylinder having the main axis parallel to the z axis with coordinates x, y on the xy plane, and having elliptical section with semi-axes _R<sub>x</sub>_ , _R<sub>y</sub>_ .
    + If the _BlockTransformAll_ keyword is added at the end of this command, then this cylinder will be not be affected by any future _RotateAll_ or _TranslateAll_ commands.
* Translate _&Delta;x_ _&Delta;y_ _&Delta;z_
	+ Translate the position of the last defined quadric by ( _&Delta;x_ _&Delta;y_ _&Delta;z_ ).
* Rotate _x<sub>0</sub>_ _y<sub>0</sub>_ _z<sub>0</sub>_ _u<sub>x</sub>_ _u<sub>y</sub>_ _u<sub>z</sub>_ _&theta;_
	+ Rotate the last defined quadric around the axis passing through the point ( _x<sub>0</sub>_ , _y<sub>0</sub>_ , _z<sub>0</sub>_ ) and directed as ( _u<sub>x</sub>_ , _u<sub>y</sub>_ , _u<sub>z</sub>_ ) by an angle _&theta;_ (expressed in degrees).
* TranslateAll _&Delta;x_ _&Delta;y_ _&Delta;z_ 
	+ Translate the position of all previously defined quadrics by ( _&Delta;x_ _&Delta;y_ _&Delta;z_ ).
* RotateAll _x<sub>0</sub>_ _y<sub>0</sub>_ _z<sub>0</sub>_ _u<sub>x</sub>_ _u<sub>y</sub>_ _u<sub>z</sub>_ _&theta;_
	+ Rotate all previously defined quadrics around the axis passing through the point ( _x<sub>0</sub>_ , _y<sub>0</sub>_ , _z<sub>0</sub>_ ) and directed as ( _u<sub>x</sub>_ , _u<sub>y</sub>_ , _u<sub>z</sub>_ ) by an angle _&theta;_ (expressed in degrees).
* End
	+ End of file.

### The three-dimensional object geometry description file

A solid _object_ is defined as a solid shape delimited by a set of quadric surfaces that separates the space inside from the space outside it. The quadrics delimiting an object must be properly oriented, in such a way that their normal vectors are directed outward with respect to the object itself.

* __Only convex objects are allowed in XRMC__. Non-convex shapes can be built by combining convex objects. The demo files show some examples of how to build non- convex shapes.
* __The surfaces delimiting different objects can not be in contact with each other.__ The users have to pay particular attention to this point, because the code does not make any check on it. If the user wants two objects to be in contact with each other (for instance when building non-convex shapes by joining convex objects) a workaround is to separate them using two different quadrics, very close to each other but separated by a small gap, in such a way that the effect of the intermediate space on the radiation is negligible. The demo files show some examples of this trick.
* An object may contain other objects, or it may be contained in another object, as far as their delimiting surfaces are not in contact.

All objects must be contained in a finite region of space, called sample region.
The user is required to assign the phases (see [the composition file](#the-composition-file)) that are found inside and outside the object. For this purpose one can use the phases defined in the composition file, or from the [NIST materials database](http://physics.nist.gov/cgi-bin/Star/compos.pl). In the latter case, make sure that all spaces are preceded by a backslash. This functionality is offered through xraylibs `GetCompoundDataNISTByName` function.

#### geom3d device file header

* Newdevice geom3d
* _name_ (string)

#### Commands

* QArrName _name_
	+ _name_ (string): quadricarray input device name;
* CompName _name_
	+ _name_ (string): composition input device name;
* Object _name_
	+ _name_ (string): 3d object name; defines a new object;
* _phase-in-name_
	+ name of the phase (material) inside the object;
* _phase-out-name_
	+ name of the phase (material) surrounding the object;
* _N<sub>q</sub>_
	+ number of quadrics that define the object surface;
* _quadric-name-1 quadric-name-2 ... quadric-name-N<sub>q</sub>_
	+ names of the quadrics that define the object surface;
* End
	+ End of file.

### The sample file

When a photon exits from the source or when it is produced by a scattering or fluorescence emission process, its trajectory is characterized by its position vector **r<sub>ph</sub>** and by its direction vector **u<sub>ph</sub>**. The program evaluates the intersection of this trajectory with the quadric surfaces delimiting the objects, and divide it in N<sub>s</sub> steps with uniform phases. Each step is a segment of the trajectory delimited by its intersection with different objects. There are two possible modalities of extracting the next interaction position:

1. extract the interaction position according to the interaction probability distribution along the trajectory, which is evaluated from the linear absorption coefficient of the phases and from the steplengths of the paths;
2. extract a step at random using a random integer number 0 &le; m &lt; N<sub>s</sub> , Extract a random position on step m using a uniform probability distribution, and multiply the weight associated to the event by a proper factor;

The first option reflects the traditional Monte Carlo approach. The second is sometimes used for variance reduction. It may be useful, for instance, when an object that emits a relevant fluorescence signal, is surrounded by a strongly absorbing material, in such a way that the probability of the incident radiation reaching such an object is relatively low.

#### sample device file header

* Newdevice sample
* _name_ (string)

#### Commands

* SourceName _name_
	+ _name_ (string): source input device name;
* Geom3DName _name_
	+ _name_ (string): geom3d input device name;
* CompName _name_
	+ _name_ (string): composition input device name;
* WeightedStepLength _val_
	+ setting that determines the algorithm used for the extraction of the next interaction position:
	+ _val_ = 0 : method 1 described above;
	+ _val_ = 1: method 2) described above;
* FluorFlag _val_
	+ activate Fluorescence (0/1); it can be useful to deactivate it in imaging experiments where fluorescent emission is not relevant, and thereby to save computational time;
* ScattOrderNum _N<sub>I</sub>_
	+ _N<sub>I</sub>_ (integer): maximum scattering order (0: transmission, 1: first order scattering or fluorescence emission, 2: second order scattering or fluorescence emission, ...)
* _M<sub>1</sub>_
	+ multiplicity of simulated events for order 0;
* ...
* _M<sub>NI</sub>_
	+ multiplicity of simulated events for order N<sub>I</sub>;
* End
	+ End of file.

As discussed previously, the total number of generated events is given by the product of the multiplicities in the spectrum, in the interactions with the sample and in the detector pixels.

### The output file

By default, the output file is saved in raw binary format. The detector bin contents are written in C _double_ format (64 bit real). If you prefer to save the data in ascii format, you can use the _AsciiFlag_ command, which is described in the [_detectorarray_](#the-detector-file) file section.

The total number of entries is:

> N. of scattering orders &times; N. of energy bins &times; N. of columns &times; N. of rows

with the rows _running faster_.

If the _HeaderFlag_ is set to 1 in the detector file, then the bin contents are preceded by a 60- bytes-long header, also in binary format, containing the following information:

* N. of scattering orders (C int format, 32 bit integer)
* N. of columns (C int format, 32 bit integer)
* N. of rows (C int format, 32 bit integer)
* Pixel size Sx (C double format, 64 bit real)
* Pixel size Sy (C double format, 64 bit real)
* Exposure time in sec. (C double format, 64 bit real)
* Pixel content type (C int format, 32 bit integer)
* N. of energy bins (C int format, 32 bit integer)
* Minimum bin energy (C double format, 64 bit real)
* Maximum bin energy (C double format, 64 bit real)


