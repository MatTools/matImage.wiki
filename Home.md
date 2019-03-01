**MatImage** is a Matlab library for analysis and processing of digital images.
It contains functions for processing, analysis, and exploration of 2D, 3D, 
grayscale or color images. It is built as a complement to the Image Processing
Toolbox (IPT), and provides additional features as well as integration of IPT
functions into more elaborate functions.

## Installation

To install the library, with all sub-directories, run the script `installMatImage.m`. 

## Organization 

The library is organised into several modules.
* **[[imFilters]]**       - Image filtering (smooth, enhance, gradient...)
* **[[imMeasures]]**      - Measurement of various parameters in digital images
* **[[imShapes]]**        - Generation of images representing geometric shapes
* **[[imStacks]]**        - Functions for manipulation and display of 3D images. Contains the [[Slicer]] GUI application.
* **[[imMinkowski]]**     - Geometric measures (Surface area, Perimeter...) in 2D or 3D
* **[[imGeodesics]]**     - Geodesic distance transform for 2D/3D binary images
* **[[imGranulometry]]**  - Computation of gray-level granulometry curves with mathematical morphology
* **[[util]]**            - General purpose functions
A comprehensive help is provided in each module directory.

## Dependencies

Some functions need the **[MatGeom](http://github.com/dlegland/matGeom)** library, also available on GitHub
(http://github.com/mattools/matGeom)
