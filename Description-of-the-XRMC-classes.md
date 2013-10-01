In this section we will cover all of the C++ classes that are defined in XRMC, and that can be extended by the users in order to create custom devices.

* **[Vector and matrix operations](#vectors_and_matrices)**
* **[The photon class](#photon_class)**
* **[The device and bodydevice classes](#device_bodydevice_classes)**
* **[The source class](#source_class)**
* **[The spectrum class](#spectrum_class)**
* **[The phase class](#phase_class)**
* **[The composition class](#composition_class)**
* **[The quadric class](#quadric_class)**
* **[The quadricarray class](#quadricarray_class)**
* **[The qvolume class](#qvolume_class)**
* **[The geom3d class](#geom3d_class)**
* **[The path class](#path_class)**
* **[The sample class](#sample_class)**
* **[The detectorarray class](#detectorarray_class)**




## <a id="vectors_and_matrices"/>Vector and matrix operations

Many of the calculations made by the program involve operations on three-dimensional vectors and on 3 &times; 3 or 4 &times; 4 real matrices. For such reason, three specialized classes, _vect3_, _matr3_ and _matr4_ have been implemented. Those classes exploit the operator overloading feature of the C++ programming language in order to represent vector and matrix operations in a natural and readable manner. For instance, a change of coordinates from the local coordinate system associated to a device to the absolute coordinate system of XRMC can be expressed by the vector operation:

![equation](http://latex.codecogs.com/svg.latex?%5Cmathbf%7Br%7D=%5Cmathbf%7Br_0%7D+%5Cmathbf%7Bu_i%7D%5Ccdot%20x%20+%20%5Cmathbf%7Bu_j%7D%5Ccdot%20y%20+%20%5Cmathbf%7Bu_k%7D%5Ccdot%20z)

with **r** the the position vector of a point relative to the absolute coordinate system, **r<sub>0</sub>** the position vector of the local coordinate system origin, **u<sub>i</sub>** , **u<sub>j</sub>** and **u<sub>k</sub>** the direction vectors of the local coordinate system axis and _x_, _y_ and _z_ the coordinates of the point relative to the local coordinate system. This operation can be expressed using the _vect3_ class as:

![equation](http://latex.codecogs.com/svg.latex?r=r_0+u_i%5Ccdot%20x%20+%20u_j%5Ccdot%20y%20+%20u_k%5Ccdot%20z)

with r, u<sub>i</sub>, u<sub>j</sub> and u<sub>k</sub> objects of the class _vect3_, x, y and z are of the C/C++ type _double_, and "+" and "*" are overloaded operators of the _vect3_ class.

An alternative approach was based on more general matrix and vector base classes, and derived classes for specific dimensions. However, the computation time overhead of this approach was relevant, therefore the final choice was to use specialized classes for three and four dimensions.

The _vect3_ class member variables are the three vector components, while its main member functions are:

* product/division of a vector by a scalar;
* sum and difference between vectors;
* scalar product of two vectors;
* vector product;
* modulus;
* vector normalization;

The first three are represented by the C/C++ algebraic operators, while the vector product is represented by the symbol "^".
The matr3/matr4 member variables are the 9/16 matrix elements, while their main member functions are:

* matrix multiplication;
* matrix transposition operator;
* multiplication of a matrix by a vector;
* rotation matrix of an angle &theta; around an axis with direction **u**;


## <a id="photon_class"/>The photon class

XRMC uses a specialized photon class to describe x-ray photon transport and interaction with matter. A local coordinate system is associated with the photon, with the direction of the three axes x, y, and z defined by three unit vectors **i<sub>ph</sub>**, **j<sub>ph</sub>**, **k<sub>ph</sub>** , with **k<sub>ph</sub>** the photon direction, **i<sub>ph</sub>** the polarization vector, which is always perpendicular to the photon direction, and **j<sub>ph</sub>**, the unit vector perpendicular to both **i<sub>ph</sub>** and **k<sub>ph</sub>**. The other variables that describe the photon state are its energy _E_ and its weight _w_.
The main member variables of the photon class are:

* double w: event weight;
* double E: photon energy;
* vect3 x: photon position vector;
* vect3 ui, uj, uk: direction vectors of the photon local coordinate system;

The main member functions of the photon class are:

* int MoveForward(double step_length): moves the photon in the direction uk by a distance step_length;
* int ChangeDirection(double theta, double phi): updates the photon direction using the polar angle theta and the azimuthal angle phi in the local coordinate system;
* int MonteCarloStep(sample *Sample, int *iZ, int *iType): evaluates the photon next interaction atomic number, type and position;
* int CSInteractions(int Z, double *mu_interaction, double *cs_tot): evaluates the cross sections of the three interaction types with the extracted element;
* int InteractionType(double *cs_interaction, double cs_tot): extracts the interaction type (elastic/inelastic scattering or fluorescence);
* int SetFluorescenceEnergy(int Z): set the photon energy to that of the fluorescent emission line;
* int Scatter(int Z, int interaction_type); checks the interaction type and launches the corresponding method;
* int Scatter(int Z, int interaction_type, vect3 v_r): analogous to the previous function, but with the photon forced to have the direction v_r;
* int Fluorescence(): generates a fluorescent emission process;
* int Coherent(int Z): generates an elastic scattering process;
* int Incoherent(int Z): generates an inelastic scattering process.


## <a id="device_bodydevice_classes"/>The device and bodydevice classes

In XRMC the term device refers to a C++ object that is created in order to be used by the simulation, and whose parameters are loaded from the corresponding file. It does not necessarily correspond to a physical device. For instance, the phase (material) array and the sample are considered to be devices. The term device is also the name of the abstract base class from which all concrete device classes are derived. The member variables of the device class are:

* the device name;
* the device type;
* an index for the loop on the events;

The main virtual methods of the class are:

* the _ImportDevice_ method, used to connect a device to one or more input devices through a device map;
* the _Load_ method, used to load the device parameters from an input file;
* the _SetDefault_ method, which sets default values for device parameters;
* the _Begin_, _Next_ and _End_ methods, used to control the loop on the events;
* the _Run_ method;
* the _Save_ method, which saves the device output to a file;

The last two methods are not used by all devices. Only the detectorarray device has implemented them, in the current version of the package.

Another important abstract class used in XRMC, derived from the device class, is the _bodydevice_ class. Besides the device member variables and functions, a bodydevice is characterized by a position and a local coordinate system, through the following member variables:

* vect3 X: bodydevice position;
* vect3 ui, uj, uk: local coordinate system axis directions.

The classes derived from the bodydevice class are the _basesource_ and _detectorarray_ classes. The basesource class is an abstract class for x-ray sources. It is the base class for all classes that can send x-ray photons to other devices, which in the current version of the code are the _source_ class (which can send photons to the sample or to the detector devices) and the _sample_ class (which can send photons to another sample or to a detector devices). In future releases of the program, other classes derived from the basesource class could be used to represent optical elements, such as x-ray mirrors, multilayers and x-ray lenses.

The methods of the basesource class are:

* the _ModeNum_ method, used to specify the number of modes the device can work as. With regard to the _sample_ derived class, it refers to the number of scattering orders used in the simulation;
* the _Out\_Photon_ method, used to send a photon to the output device;
* the Out\_Photon_x1_ method, used to generate an event with a photon forced to be directed toward the position x1, specified by the output device;

On the other hand, the concrete classes that are directly derived from the abstract device class are the _composition_, _spectrum_, and _geom3d_ classes.
Each device can be connected to one or more input devices. The following figure shows schematically how the concrete devices used in a standard setup are interconnected. The classes of those devices are described in the following sections.

![C++ classes associated to the main XRMC devices and connections used in a standard setup.](../wiki/figures/devicemap.pdf)

## <a id="source_class"/>The source class

The current version of the code assumes that the x-ray beam is produced by a point source or by an extended source with a three-dimensional Gaussian distribution. A local coordinate system is attached to the source, which is determined by the vector position of the origin **r<sub>s</sub>** and by the orthonormal unit vectors **i<sub>s</sub>** , **j<sub>s</sub>** and **k<sub>s</sub>** , which correspond to the directions of the local _x_ , _y_ , and _z_ axis, respectively. The local _z_ axis represents the main source direction, while the local _x_ and _y_ axes are used to define the beam polarization and angular aperture. Let &theta;<sub>s</sub> and &phi;<sub>s</sub> be the polar and azimuthal angle, respectively, relative to the source coordinate system. The user can specify the angular apertures &theta;<sub>x</sub> and &theta;<sub>y</sub> in the _x_ and in the _y_ direction, respectively. In general, the angular aperture of the source is elliptical and it is defined by the inequality:

![equation](http://latex.codecogs.com/svg.latex?%5Ctheta%5E2%5Cleq%5Ctheta_x%5E2%5Ccos%5E2%5Cphi_s%2B%5Ctheta_y%5E2%5Csin%5E2%5Cphi_s)

The source intensity distribution is assumed to be uniform within the solid angle delimited by this angular aperture.

The main member variables specific of the source class (not belonging to its base classes) are the following:

* spectrum *Spectrum: pointer to the input spectrum device;
* string SpectrumName: name of input spectrum device;
* double Thx, Thy: beam divergence (&theta;<sub>x</sub> and &theta;<sub>y</sub>);
* double Omega: source aperture solid angle;
* double Sigmax, Sigmay, Sigmaz: source size in the local coordinate system.

The main member functions specific of the source class are:

* double CosThL(double phi); maximum value of the polar angle &theta; for a specified value of &phi;;
* int PhotonDirection(photon *Photon, int pol): extract the initial direction and polarization of a photon; 
* int SetPhotonAxes(photon *Photon, int pol): build the photon local axis based on its direction and polarization;
* double POmega(vect3 vr): probability per unit solid angle that a photon has direction vr .



## <a id="spectrum_class"/>The spectrum class

The energy spectrum is modeled as the sum of two components: a set of discrete lines and a continuous component. The radiation can be unpolarized, partially polarized or completely polarized. The lines can have a Gaussian or a Dirac &delta; distribution (the latter one being simply a particular case of Gaussian distribution with &sigma; = 0).  Each line is specified by its mean energy, its intensity (two components if polarized), and its standard deviation.

The continuous component is defined by N samples at different energies and the corresponding height of the spectral distribution.

The main member variables of the spectrum class are the following:

* int PolarizedFlag: flag for polarized(1) / unpolarized(0) beam;
* int LoopFlag: flag for loop on all lines and all intervals of the spectrum;
* int RandomEneFlag: flag for extracting random energies in the intervals;
* int ResampleFlag: flag for resampling the continuous spectrum;
* int EneContinuousNum: number of sampling points in the continuous spectrum;
* double *ContinuousEne: energies of sampling points;
* double *ContSIntensity[2]: intensity at sampling points for the two polarization components;
* double ContinuousEnergyRange: energy range of the continuous spectrum;
* double ContinuousIntensity: total continuous intensity;
* double MaxIntensity: maximum continuous intensity;
* double *IntervalIntensity[2]: intensities of the intervals for the two polarization components;
* double *IntervalWeight[2]: weights of the intervals for the two polarization components;
* double *IntervalCumul: cumulative distribution  of the intervals;
* int EneLineNum: number of discrete lines of the spectrum;
* double *LineEne: energies of the discrete lines;
* double *LineSigma: widths (sigma) of the discrete lines;
* double *LineIntensity[2]: intensities of the discrete lines for the two polarization components;
* double DiscreteIntensity: total intensity of the discrete spectrum;
* double *LineWeight[2]: weights of the discrete lines for the two polarization components;
* double *LineCumul: cumulative distribution  of the lines;
* int ResampleNum: number of resampling points of the continuous spectrum;
* double Emin, Emax: minimum and maximum resampling energy;
* int ContinuousPhotonNum: number of events to be extracted for each interval;
* int ContinuousPhotonIdx: index of the event extracted for the interval;
* int LinePhotonNum: number of the events to be extracted for each discrete line;
* int LinePhotonIdx: index of the event extracted for the line;
* int PolIdx: index of polarization type (0: x, 1: y);
* int ModeIdx: mode index: continuous spectrum (0) or discrete lines(1);
* int IntervalIdx: index of the interval of the continuous spectrum;
* int LineIdx: index of the discrete line;
* double TotalIntensity: total intensity;

The main member functions specific for the spectrum class are the following:

* int ExtractEnergy(double *weight, double *Energy, int *polarization): generates a random energy value and polarization type;
* int ContinuousRandomEnergy(double *Energy, int *polarization): generates a random energy value from the continuous  spectrum;
* int ExtractSpectrum(double trial_energy, double *x_intensity, double *y_intensity): returns the intensity of the continuous spectrum at the given energy value;
* int DiscreteRandomEnergy(double *Energy, int *polarization): generates a random energy value from the discrete part of the spectrum;
* int IntervalRandomEnergy(double *E, int interval_idx, int pol_idx): extract the energy value and polarization type from a specified interval of the continuous spectrum distribution;
* int Resample(): method for resampling the continuous spectrum.


## <a id="phase_class"/>The phase class

The sample is composed of a number of materials called _phases_. Each phase is assumed to be homogeneous. Each phase is characterized by the number of atomic species that define it, through a list of the atomic numbers and weight fractions of these species, and by its mass density;

The main member variables of the phase class are:

* int Nelem: number of elements in the phase;
* double Rho: mass density of the phase in g/cm&sup3;;
* int *Z: atomic number array;
* double *W: weight fraction array;
* double *MuAtom: atomic interactions total cross section array;
* double LastMu: linear absorption coefficient calculated at the current energy.

The main member functions are:

* int Mu(double E): evaluates the absorption coefficient at energy E;
* int AtomType(int *Z, double *mu_atom): extract the atomic species with which the interaction will occur;


## <a id="composition_class"/>The composition class

The _composition_ class contains an array of the phases used by the simulation.

Its main member variables are:

* int Nphases: number of phases;
* int MaxNPhases: maximum number of phases;
* phase *Ph: phase array;
* phase_map PhaseMap: map of phases with their names.

The main member function specific of this class is:

* int Mu(double E): evaluates the absorption coefficient of each phase.


## <a id="quadric_class"/>The quadric class

The sample geometry is described through a set of quadric surfaces, which are used to define the surfaces of solid objects. A quadric is a surface in the three-dimensional space defined as the locus of zeros of a quadratic polynomial.

The main member functions of the quadric class are:

* matr4 Matr: 4 &times; 4 real matrix;
* int Ninters: number of intersection of a trajectory with the quadric;
* double tInters[2]: parametric coordinates of the intersections;
* int Enter[2]: crossing directions: from outside to inside or viceversa.

The main member functions of the quadric class are:

* double Prod3(double *x, double *y): evaluates the quadratic form _A<sub>ij</sub>x<sub>i</sub>y<sub>j</sub>_ on 3d vectors;
* double Prod4(double *x, double *y); evaluates the quadratic form _A<sub>ij</sub>x<sub>i</sub>y<sub>j</sub>_ on 4d vectors;
* int Inside(vect3 x): checks if x is inside (0) or outside (1) the quadric;
* int Ellipsoid(double *x0, double *a): builds an ellipsoid quadric;
* int Plane(double *x0, double *u): builds a plane quadric;
* int CilinderX(double *x0, double *a): builds a cylinder parallel to the x axis;
* int CilinderY(double *x0, double *a): builds a cylinder parallel to the y axis;
* int CilinderZ(double *x0, double *a): builds a cylinder parallel to the z axis;
* int Intersect(vect3 x0, vect3 u): intersections of a line with the quadric;
* int Transform(matr4 M): congruence transform of the quadric with matrix M;
* int SetElem(int i, int j, double elem): sets _A<sub>ij</sub>_ and _A<sub>ji</sub>_ to the value elem.

## <a id="quadricarray_class"/>The quadricarray class

The _quadricarray_ class contains an array of the quadrics used by the simulation. Its main member variables are:

* int Nquadr: number of quadrics in the array;
* quadric *Quadr: pointer to the quadric array;
* quadric_map QuadricMap: map of the quadrics with their names.

## <a id="qvolume"/>The qvolume class

A solid _object_ is defined as a solid shape demarcated by a set of quadric surfaces that separates the space inside from the space outside it. The quadrics limiting an object must be properly oriented, in such a way that their normal vectors are directed outward with respect to the object itself. 

In the current version of the implementation, objects must be convex: the user is expected to take care of splitting non-convex objects into convex ones when using them in the simulation.

An object may contain other objects, or it may be contained into another object, as far as their limiting surfaces are not in contact.
The class used in XRMC to represent three-dimensional objects is called _qvolume_. The member variables of this class are:

* int Nquadr: number of quadrics delimiting the object;
* int iPhaseIn: index of the phase inside the object;
* int iPhaseOut: index of the phase surrounding the object;
* string PhaseInName: name of the phase inside the object;
* string PhaseOutName: name of the phase surrounding the object;
* quadric **Quadr: array of pointers to the quadrics delimiting the object.

Its main member function is:

* int Intersect(vect3 x0, vect3 u, double *t, int *iph0, int *iph1, int *n_inters):  method for finding the intersections of a line with the object.

## <a id="geom3d_class"/>The geom3d class

The _geom3d_ class contains an array of the three-dimensional objects used in the simulation.

Its main member variables are:

* quadricarray *Qarr: array of quadrics used in the geometric description;
* string QarrName : quadricarray input device name;
* composition *Comp: input composition device;
* string CompName: composition input device name;
* int NQVol: number of 3d objects used in the geometric description;
* int MaxNQVol: maximum number of 3d objects in the geometric description;
* qvolume *Qvol: array of 3d objects;
* string **QvolMap: map of the quadrics delimiting the objects.

The main method specific for the geom3d class is:

* int Intersect(vect3 x0, vect3 u, double *t, int *iph0, int *iph1, int *n_inters): method for finding the intersections of a straight line with all quadrics demarcating the three-dimensional objects.


## <a id="path_class"/>The path class

When a photon leaves the source or when it was produced by a scattering or fluorescence emission process, it follows a straight trajectory defined by its position vector **r<sub>ph</sub>** and by its direction vector **u<sub>ph</sub>**.  The program evaluates the intersection of this trajectory with the quadric surfaces demarcating the objects, and divides it into N<sub>s</sub> steps with uniform phases. Each step is a segment of the trajectory delimited by its intersection with different objects. The path class holds information about the intersection of a trajectory with the quadrics and about the segments between consecutive intersections.

The main member variables of the path class are:

* int Nsteps: number of intersections of a trajectory with all the quadrics in the sample;
* double *t: array of the intersections (distances from the starting coordinate);
* double *Step: step lengths between consecutive intersections S<sub>i</sub>;
* int *iPh0: array of the entrance phase indexes;
* int *iPh1: array of the exit phase indexes;
* double *Mu: absorption coefficient at each step &mu;<sub>i</sub>;
* double MuL: sum of &mu;<sub>i</sub> &times; S<sub>i</sub>;
* double *SumMuS: cumulative sum of &mu;<sub>i</sub> &times; S<sub>i</sub>.

The main member functions are:

* int StepMu(composition *comp): evaluates the absorption coefficient at each step of the intersection;
* double StepLength(int *step_idx, double *weight): extracts the next interaction position using the standard MC approach;
* double WeightedStepLength(int *step_idx, double *weight): extract the next interaction position using the weighted steplength approach.


## <a id="sample_class"/>The sample class

The _sample_ class is a container used to join the information about the sample composition, the geometrical description and the type of interactions that can occur in the sample. The main member variables of this class are:

* basesource *Source: input source device;
* string SourceName: input source name;
* geom3d *Geom3D: input geom3d device;
* string Geom3DName: input geom3d name;
* composition *Comp: input composition device;
* string CompName: input composition device name.
* path *Path: object storing all info about intersections;
* int ScattOrderNum: number of scattering orders;
* int *PhotonNum: event multiplicity for each scattering order;
* int ScattOrderIdx: scattering order index;
* int PhotonIdx: event index.

The main member functions specific of the sample class are:

* int Intersect(vect3 x0, vect3 u); evaluates intersection of a trajectory with the sample objects;
* double LinearAbsorption(vect3 x0, vect3 u): evaluates the absorption coefficient at each step of the intersections;
* int Out_Photon_x1(photon *Photon, vect3 x1): generates an event with a photon forced to end on the point x1.


## <a id="detectorarray_class"/>The detectorarray class

In general, the program can simulate two-dimensional array detectors with energy binning for each pixel. A single element detector can be simulated as a special case of array detector with only one pixel. The pixel shape can be defined as rectangular or elliptical. The latter possibility is particularly useful when a round, single element detector has to be simulated.

A local coordinate system is associated with the detector, specified by the vector position of its geometric center **r<sub>d</sub>** and by the orthonormal unit vectors **i<sub>d</sub>**, **j<sub>d</sub>** and **k<sub>d</sub>** (see Fig. 2), which are the directions of the local _x_ , _y_ , and _z_ axis, respectively. The local _z_ axis is perpendicular to the detector surface, while the local _x_ and _y_ axes are parallel to the detector rows and columns, respectively.

![The standard experimental setup simulated by XRMC consists of an x-ray source, a sample and a detector (two-dimensional array or single element). A local coordinate system is attached to the source and to the detector. **r<sub>s</sub>** and **r<sub>d</sub>** are the position vector of the source and of the detector geometric center, respectively. **i<sub>s</sub>**, **j<sub>s</sub>** and **k<sub>s</sub>** are the directions of the source local _x_ , _y_ , and _z_ axis, respectively. **i<sub>d</sub>**, **j<sub>d</sub>** and **k<sub>d</sub>** are the directions of the detector local _x_ , _y_ , and _z_ axis, respectively. The detector local _z_ axis is perpendicular to the detector surface, while the local _x_ and _y_ axes are parallel to the detector rows and columns, respectively.](../wiki/figures/coordsystem.pdf)

Two acquisition methods are available:

1. fluence: each channel simply counts the number of photons that it detects;
2. energy fluence: each channel sums up the energy of the photons that it detects.

The energy response of the detector can eventually be taken into account through using the first method with a sufficient number of energy bins and if a proper postprocessing of the acquisition is performed.

The main member variables of the detectorarray class are:

* basesource *Source: input device (typically the sample device);
* string SourceName: name of the input device;
* int NX, NY, N: number of rows (NY), columns (NX) and pixels (NX &times; NY);
* double PixelSizeX, PixelSizeY, PixelSurf: pixel size and surface (cm&sup2;) ;
* int Shape: pixel shape (0: rectangular, 1: elliptical);
* vect3 *PixelX: pixel coordinates array;
* double ***Image: acquired image array;
* double ExpTime: exposure time (seconds); 
* int PhotonNum: multiplicity of simulated events per detector pixel;
* int Nbins: number of energy bins;
* int PixelType: pixel content type: 0: fluence, 1: energy fluence, 2: fluence with energy binning,   3: energy fluence with energy binning;
* int SaturateEmin: flag to saturate energies lower than Emin;
* int SaturateEmax: flag to saturate energies greater than Emax;
* double Emin, Emax: minimum and maximum bin energy

The main member functions are:

* int Acquisition(): run the acquisition;
* int Clear(): clear the detector pixel bin contents;

