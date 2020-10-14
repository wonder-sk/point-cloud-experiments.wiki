# Indexed Point Cloud Data

* New library in the new repository (or part of QGIS?)
* Shipped as part of QGIS in the external folder
* C++ interface 

## Features

1.  Read non-indexed dataset via PDAL and write and indexed dataset (initially only when number of points is less than X) 
2.  Read indexed dataset (initially EPT) and allow access to the octree structure
 
### Convertor non-indexed -> indexed

* Create shared library for building EPT
    * Initially we only need functionality from "build" command
    * Supports progress feedback
    * Supports cancellation

* Integrate to indexed point cloud library

### Reading indexed and access to octree

* Support formats
   * EPT   

* Support encodings
   * laszip (via laszip or las-perf?)
   * draco ?
   * other ?
   * PDAL (generic)

## API

TODO

## Deps

* PDAL
* Qt 
* Entwine (as app or lib?)
