In this section we will cover all of the C++ classes that are defined in XRMC, and that can be extended by the users in order to create custom devices.

* **[Vector and matrix operations](#vectors_and_matrices)**
* **[The photon class](#photon_class)**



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



