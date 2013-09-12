* **[Getting started](#getting_started)**
* **[Using the program](#using_the_program)**





## <a id="getting_started"></a>Getting started

This section contains some basic recommendations for new XRMC users.

* It can be useful to start working with existing examples, which are described in section 6. You should select the example that is the closest to the experimental conditions that you want to simulate. First, run the example as is and analyze the obtained results. Next, modify the example in order to replicate the desired simulation conditions. It is better that you modify one device file at a time, so that in case something does not work as expected, it should not be too hard to track down the origin of the problem.
* The current version of XRMC does not include tools to visualize the experimental setup. However, you can use the program itself to visualize radiographic projections of the sample. Even if you want to run a simulation with a single element detector (for instance if you are simulating a spectroscopy measurement) it can be useful to define also a second source and an array detector, such as those used in the imaging examples, loaded by a second input file, used only for visualization purpose. This way you can verify the sample geometry.
* If the sample geometry does not look as expected, try to visualize only one three-dimensional object at a time. You can do this easily by commenting all the lines corresponding to the other objects in the _geom3d_ file, as described in section 5.8.
* When defining the geometric description of the sample, pay particular attention to XRMCs limitations in defining three-dimensional objects, as outlined in section 5.8.

## <a id="using_the_program"></a>Using the program

Before running XRMC, you must prepare the input files that describe the experimental setup that you want to simulate. Those files include a main input file, a parameter file and some device files. The term device refers to a C++ object that is created to be used by the simulation and whose parameters are loaded from the corresponding file. It is not necessarily a physical device. For instance, the phase (material) array and the sample are considered to be devices. Each device file consists of a header that specifies the type and name of the device, a list of commands or variable names, and finally the “End” command. The order of commands/variable names is generally not important, unless they are part of the same group (for instance, the atomic number and weight percent of the elements in a material), as described in the following paragraphs. Each command/variable name can be followed by one or more arguments (real values, integer values or strings, depending on the command). Command/variable names need not to be in the same line. Comments can be inserted in all input files by preceding them by any of the following characters: ';', '!' or '#'. XRMC is case sensitive. Most commands and variable names in the input files follow the CamelCase convention, i.e. the first letter of each concatenated word is capitalized. The following paragraphs describe the commands that can be used in all device files used by the program. Although all variables have a default value, and therefore most commands are not mandatory, it is strongly recommended to explicitly assign a value to all variables in the input files. 

### <a id="main_input_file"></a>The main input file

The main input file specifies the commands for loading all device files, the command for running the simulation and the command for saving the output in a file. 
A device is created, and its parameters are loaded from a file, through the command:
> Load _filename_

where _filename_ is the name of the device file.  
The typical setup for x-ray imaging/spectroscopy simulations include the following devices:

* a source ( _source_ device);
* a spectrum ( _spectrum_ device);
* a detector ( _detectorarray_ device);
* a sample ( _sample_ device);
* a phase (material) composition array ( _composition_ device);
* a quadric array ( _quadricarray_ device);
* a three-dimensional object geometric description ( _geom3d_ device).

The associated input files are described in the following sections.
The order of the “Load” commands is not relevant.
After such commands, the simulation can be started by the command
> Run _devicename_

where _devicename_ corresponds to the name of the device that controls the acquisition of the simulation results, i.e. in x-ray imaging/spectroscopy simulations the name of the _detectorarray_ device, as specified in the header of the corresponding file.
Finally, the result of the simulation is saved by the command
> Save _devicename_ _dataname_ _filename_

where _devicename_ has the same meaning as described for the previous command, _dataname_ is a name associated to the data that should be saved, and _filename_ is the name of the file used to save the results. The allowed entries for _dataname_ depend on the device; for the _detectorarray_ device  the only allowed entry is _Image_.

### <a id="spectrum_file"></a>The spectrum file

The source spectrum is modeled as the sum of two components: a set of discrete lines and a continuous component. The radiation can be unpolarized, partially polarized or totally polarized. The lines can have a Gaussian or a Dirac &delta; distribution (the latter one being simply a particular case of Gaussian distribution with &sigma; = 0).  Each line is specified by its mean energy E<sub>l</sub>, by its intensity I<sub>l</sub> and by &sigma;<sub>l</sub>.

In case of (partially or totally) polarized radiation, the intensity of the two components polarized along the local x and y directions are specified separately for each line.
The continuous component is defined by N samples at arbitrary energies  E<sub>1</sub>,... , E<sub>N</sub>, by specifying for each sample the corresponding height of the spectral distribution I<sub>1</sub>,... ,I<sub>N</sub>. The height of the distribution in the interval between two consecutive energies of the sample E<sub>i</sub>, E<sub>i+1</sub> is approximated by a linear function of E that goes from I<sub>i</sub> to I<sub>i+1</sub>, therefore the spectrum in each interval between two consecutive samples has a trapezoidal shape. The area of the trapezium (E<sub>i+1</sub> - E<sub>i</sub>)x(I<sub>i</sub> + I<sub>i+1</sub>)/2 represents the intensity of the interval. In case of (partially or totally) polarized radiation, the height of the x and y components are specified separately for each sample of the continuous component.
There are two possible ways of extracting the initial energy of x-ray photons produced by the source:

1. extract random energies on the whole spectrum: the photon initial energy is extracted using the whole spectrum itself as a probability distribution;
2. loop on all lines and on all intervals of the spectrum: a loop is made on all lines and on all intervals of the spectrum; the initial energy of the photon is extracted according to the probability distribution limited to the single line or to the single interval; the event is assigned a weight proportional to the line/interval intensity.

he first is the traditional Monte Carlo approach. Lines or regions of the spectrum with lower intensity are less represented in the generated statistic, no matter how important is the contribution that they give to the detected signal. There can be some drawback in this approach. For instance, if the spectrum has a relative low intensity at higher energies and if the sample is a strongly absorbing object, the statistic of events with higher energies will be low even though they give the most important contribution to the detected signal.
The second approach is closer to deterministic integration methods and should normally be preferred to the first one. All lines and all interval are equally represented in the generated statistic, and their relative probability is corrected by using the method of weighting the event.
If the second method is chosen, than for each interval of the continuous component there are two possible ways of extracting the photon energy:

1. extract the energy randomly according to the probability distribution inside the interval itself (which is modeled by a linear function, as discussed previously);
2. force the photon energy to be equal to the central energy of the interval.

The second method is the pure deterministic approach, and normally it should not be used. 
The program offers the opportunity to resample the continuous component after its definition. In this case, the user must specify the starting energy, the energy step and the number of points used for the resampling. The intensities Ii are then recalculated for the new values of E<sub>i</sub>. Normally this option will not be used, however it may be useful for variance reduction if the space between sampling energies in the continuous component definition is too large and a finer separation is desired or, in the opposite case, if the energy step in the initial definition of the spectrum is unnecessarily too small.

#### spectrum device file header

* Newdevice spectrum     ;Device type
* name ( _string_ )      ;Device name

#### commands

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
...
* E<sub>Nl</sub> &sigma;<sub>Nl</sub> I<sub>Nl</sub> (real values): energy, width (rms) and intensity of the N-th line
	+ for polarized beams, or
* E<sub>1</sub> &sigma;<sub>1</sub> I<sub>x1</sub> I<sub>y1</sub> (real values): energy, width (rms) and intensities of the two polarization components of the 1st line
...
* E<sub>Nl</sub> &sigma;<sub>Nl</sub> I<sub>xNl</sub> I<sub>yNl</sub> (real values): energy, width (rms) and intensities of the two polarization components of the N-th line
*ContinuousSpectrumFile
	+ continuous component of the spectrum;
* N<sub>l</sub> (integer): Number sampling points in the continuous spectrum
* _filename_: name of the file containing the continuous spectrum;
	+ in the case of unpolarized beam, the file has the following format:
* E<sub>1</sub> I<sub>1</sub> (real values): energy and intensity of the 1st sampling point
...
* E<sub>Nl</sub> I<sub>Nl</sub> (real values): energy and intensity of the N-th sampling point
	+ while for polarized beam it has the following format:
* E<sub>1</sub> I<sub>x1</sub> I<sub>y1</sub> (real values): energy and intensities of the two polarization components of the 1st sampling point
...
* E<sub>Nl</sub> I<sub>xNl</sub> I<sub>yNl</sub> (real values): energy and intensities of the two polarization components of the N-th sampling point
* ContinuousSpectrum
	+ same as ContinuousSpectrumFile, but the spectrum is loaded inline rather than from an external file. Clearly, the _filename_ parameter is not used in this case
*Resample _val_
	+ _val_ = 0: do not resample continuous spectrum;
	+ _val_ = 1: resample continuous component of the spectrum;
	+ If _val_ = 1, the following arguments must also be provided:
* N<sub>R</sub> (integer): number of resampling points;
* E<sub>min</sub> (real): minimum resampling energy (keV);
* E<sub>max</sub> (real): maximum resampling energy (keV);
* End
	+ End of file.

The total number of generated events is given by the product of the multiplicities in the spectrum, in the interactions with the sample and in the detector pixels.


### <a id="source_file"></a>The source file

The current version of the code assumes that the x-ray beam is produced by a point source or by an extended source with a three-dimensional Gaussian distribution. A local coordinate system is associated to the source, specified by the vector position of the origin rs and by the orthonormal unit vectors *i<sub>s</sub>*, *j<sub>s</sub>* and *k<sub>s</sub>* (see Fig. 1), which are the directions of the local x, y, and z axis, respectively. The local z axis represents the main source direction, while the local x and y axes are used to define the beam polarization and angular aperture. Let &theta;<sub>s</sub> and &phi;<sub>s</sub> be the polar and azimuthal angle, respectively, relative to the source coordinate system. The user can specify the angular apertures &theta;<sub>x</sub> and &theta;<sub>y</sub> in the x and in the y direction, respectively. In general, the angular aperture of the source is elliptical and it is defined by the inequality:
	
![equation](http://latex.codecogs.com/svg.latex?%5Ctheta%5E2%5Cleq%5Ctheta_x%5E2%5Ccos%5E2%5Cphi_s%2B%5Ctheta_y%5E2%5Csin%5E2%5Cphi_s)

The source intensity distribution is assumed to be uniform within the solid angle limited by
this angular aperture.
