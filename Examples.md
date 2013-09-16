The examples can be found after unpacking the tarball in the subdirectories of examples. The examples are described by comments in the corresponding input files. To run an example, go to the corresponding subdirectory and type the command:

> `xrmc input.dat`

At the end of the simulation, the output will be stored in the file _image.dat_ (or _output.dat_ for the fluor_layers example). The output of the examples are either images in raw binary format or measured spectra in ascii format. The raw binary images can be opened with any image visualization program able to import such format. For instance, the figures in this document have been produced using ImageJ, which is a public domain image processing program, freely available for several platforms. In case you want to open the output images of the examples using this program, select from the menu:

> file &rarr; import &rarr; raw...

Select the image and use the following settings in the import form:

* Image type: 64-bit real;
* Width: N. of columns;
* Height: N. of rows;
* Offset to first image: 60 if the image contains the header, 0 otherwise;
* Number of images: N. of scattering orders (1 if only transmission was simulated);
* Little endian byte order: depends on the architecture of your system;

## Cylindrical shell

**Directory**: cylind_shell

To simulate a cylindrical shell using only convex objects, two objects have been used:

* An external full cylinder, delimited by two planes;
* An internal empty cylinder (the phase inside it is vacuum, phase index=0), delimited by other two planes very close to those of the external cylinder but separated from them by a small gap

The following figure shows the output image. Image size: 400 &times; 400

![Example of simulation of radiographic images of a cylindrical shell. This example is described by comments in the corresponding input files.](../wiki/figures/cylindshell.pdf)

## Star shapes

**Directory**: star1 and star2

In this example we will demonstrate two ways to generate a five-pointed star shape.

![Schematic representations of two ways of building a star shape by combining convex objects. In the quadric definition files, the planes between adjacent objects are separated by a very small gap, however in this figure their separation is increased for clarity.  (a) Geometrical objects used to compose the star shape described in example 2. (b) Planes used to define the geometrical object surfaces described in example 2. (c) Geometrical objects used to compose the star shape described in example 3. (d) Planes used to define the geometrical object surfaces described in example 3. All objects are delimited by two planes parallel to the figure plane. Those examples are described by comments in the corresponding input files.](../wiki/figures/stars.pdf)

A first method consists of defining an outer pentagon (0 on the subfigure a) that receives the phase with the composition of interest. Next, five triangles are defined that are positioned within the pentagon, and are associated with the Vacuum phase. After ensuring that the gap between the pentagon and the adjacent sides of the triangles is sufficiently small, the simulation yields the expected five-pointed star.
Subfigure b shows the different planes that were required to obtain this model. All objects are delimited by two planes parallel to the plane of the figure. The output image is shown in the next figure. Image size: 400 &times; 400

The second method considers a different approach (subfigures c and d): the concave star is assembled from 6 convex objects (5 triangles and 1 pentagon). All 6 are associated with the phase with the composition of interest. As with the first method, all objects are delimited by two planes parallel to the plane of the figure.

![Example of simulation of a radiographic image: star shape](../wiki/figures/star.pdf)


## Different types of quadrics

**Directory**: quadrics

Shown in the next figure. Image size: 400 &times; 400

![Example of simulation of a radiographic image: a thin spherical shell containing different types of quadrics](../wiki/figures/quadrics.pdf)

## A wheel shape

**Directory**: wheel

A wheel is built by combining different cylinders and using the rotation commands.
The output image is shown in the next figure. Image size: 400 &times; 400

![Example of simulation of a radiographic image: a wheel](../wiki/figures/wheel.pdf)

## Objects with different compositions

**Directory**: materials

Four cylinders having different compositions (polymethyl methacrylate, adipose tissue, water, bone-equivalent plastic) and placed inside a  polymethyl-methacrylate frame, are simulated.
The following figure shows the output image. Image size: 400 &times; 400

![Example of simulation of a radiographic image: four cylinders having different compositions and placed inside a frame.](../wiki/figures/materials.pdf)

## Anisotropicsource and intensityscreen

**Directory**: anisotropicsource 

The sample simulated here is a cylinder, as was already discussed in a previous section. The intensity distribution is produced by a program in the sample directory that can obtained by compiling the _intensityscreen_image.c_ file. In this case it is assumed that the (ideal) screen is placed at 115 cm removed from the source and divided in 100 &times; 100 pixels. The intensity on this ideal screen is distributed according to a two-dimensional Gaussian function with &sigma;<sub>x</sub> = 4 cm and &sigma;<sub>y</sub> = 2 cm. A README file can be found in the directory of this example containing instructions on how to compile and run the program.

The output image is shown in the following figure. Image size: 400 &times; 400.

![Example of image produced using the anisotropicsource/intensityscreen devices. This example is described by comments in the corresponding input files.](../wiki/figures/cylindiscreen.pdf)

## Beamsource and beamscreen

**Directory**: beamsource

The sample simulated here is a cylinder, as was already discussed in a previous section. The program _beamscreen_image.c_ produces the file with the intensity and energy distribution on an ideal screen placed at 115 cm distance from the source and divided in 100 &times; 100 pixels. The intensity on this ideal screen is distributed according to a two-dimensional Gaussian function, with &sigma;<sub>x</sub> = 4 cm and &sigma;<sub>y</sub> = 2 cm. The energy spectrum depends on the radial distance r from the screen center, and it is a gaussian function with &sigma; = 4 keV and centered in

![equation](http://latex.codecogs.com/svg.latex?E_c+%3D+E_%7Bc0%7D%2B%28E_%7Bc1%7D-E_%7Bc0%7D%29%5Ctimes%5Cfrac%7Br%7D%7BL%7D)

where E<sub>c0</sub> = 50 keV, E<sub>c1</sub>=100 keV and L is the half-side of the screen. A README file in the same directory explains how to compile and run the program _beamscreen_image.c_.

The simulation can be run by typing the command:

> xrmc input.dat

The output image is stored in the file _image.dat_.

The file _spectrum_detector.dat_ defines an energy sensitive detector with 25 energy bins, which can be used to visualize the intensity as a function of the energy. The simulation can be run by typing the command:

> xrmc input_spectrum.dat

The results are stored in the file _image_spectrum.dat_, which contains a stack of 25 images, one for each energy bin. The following igure shows the output image for the central bin (energy between 74 and 76 keV). Image size: 400 &times; 400

![Example of image produced using the beamsource/beamscreen devices. This image represents the  central energy bin (energy between 74 and 76 keV). This example is described by comments in the corresponding input files.](../wiki/figures/cylindbscreen.pdf)

## Free-propagation phase contrast imaging

**Directory**: 

The sample is a 100 mm diameter PMMA (Polymethyl methacrylate) wire. The source-object distance z<sub>1</sub> and the object-detector distance z<sub>12</sub> are 23 m and 3.5 m, respectively. The source size is 100 mm FWHM (42.5 mm standard deviation). The detector pixel size is 0.5 mm. The source is monochromatic, with E = 17 keV. The unconvoluted image is stored in the file _image.dat_. The image convoluted to take into account the source size is stored in the file _convoluted_image.dat_ . The following figure shows the unconvoluted and the convoluted images. Image size: 800 × 800

![Example of phase-contrast imaging experiment simulation. The sample is a 100 mm diameter PMMA (Polymethyl methacrylate) wire. The source-object distance z1 and the object-detector distance z12 are 23 m and 3.5 m, respectively. The source size is 100 mm FWHM (42.5 mm standard deviation). The detector pixel size is 0.5 mm. The source is monochromatic, with E = 17 keV. Figure (a) represents the unconvoluted image, while figure (b) represents the image convoluted to take into account the source size. Image size: 800 × 800. Figures (c) and (d) represent the intensity profile for the unconvoluted and for the convoluted images, respectively.](../wiki/figures/phasecontrast.pdf)





