The output files from DOSXYZnrc and some egs++ simulations containing dose in the 3ddose format are plain-text and easy to parse. Many tools have been developed for visualization of the dose, plotting profiles, etc.

It's worth noting that EGSnrc is distributed with several tools that can understand the 3ddose format:
* dosxyz_show can load 3ddose files to plot contours overlaid on a egsphant format phantom
* statdose is a text-input based script that generates dose curves, comparisons between dose files, and can perform normalizations
* egs_view can load 3ddose files and display the dose as coloured voxels overlaid on an [XYZ geometry](https://nrc-cnrc.github.io/EGSnrc/doc/pirs898/classEGS__XYZGeometry.html#details)
    * The egsinp file must contain an [XYZ geometry](https://nrc-cnrc.github.io/EGSnrc/doc/pirs898/classEGS__XYZGeometry.html#details) that matches the phantom dimensions of the 3ddose file
    * egs++ apps can produce a 3ddose file using a [dose scoring ausgab object](https://nrc-cnrc.github.io/EGSnrc/doc/pirs898/classEGS__DoseScoring.html#details)
* The 3ddose format is quite simple. If you wish to understand it in order to write your own parsing script, a good starting point is [this python script](https://gist.github.com/ftessier/086238152486749eab2f) (there is also a matplotlib example).

# External resources
* [VICTORIA](http://web.uvic.ca/~bazalova/dose_viewer/) is a web-based dose viewer for visualizing and plotting dose, requiring no installation. The dose files never leave your computer, and are parsed in the browser. It supports 3ddose and DICOM files, data export and DVH generation.
* [3ddose-tools](https://physics.carleton.ca/clrp/3ddose_tools/3ddose-tools) can visualize isodose curves, produce plots, compare dose files, normalize results and more.
* [Profeel](https://github.com/TPakar/Profeel) is an open source tool for 1D, 2D and 3D data comparison, data processing and analytics. It supports dose profiles, gamma index, dose differences and more. Supported datatypes: IBA Omnipro (ASCII export), PTW (.mcc), PTW software exports (ASCII), EGSnrc (.3ddose) and DicomRT (RD dose).
  * https://www.sciencedirect.com/science/article/pii/S0169260721005319?via%3Dihub
* [CERR](https://github.com/cerr/CERR) is a very large tool with many applications in radiological research, and supports 3ddose files.
* [dose2msh](https://github.com/mxxo/dose2gmsh) can be used to convert 3ddose files into a mesh format.



