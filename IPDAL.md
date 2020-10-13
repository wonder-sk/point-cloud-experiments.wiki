# Indexed Point Cloud Data

library or part of QGIS. if part of QGIS, how much separated?

## Features

1.  Read non-indexed dataset via PDAL and write and indexed dataset (initially only when number of points is less than X) 
2.  Read indexed dataset (initially EPT) and allow access to the octree structure
 
### Convertor non-indexed -> indexed

- entwine -> exectable(s) to convert the files (or entwine library -> not present)

### Reading indexed and access to octree

- LasZIP reader (via PDAL?, via laszip direclty?)
- EPT reader (via entwine --> needs API and refactoring?, new implementation)
- OctTree browser 

## API



## Deps

* PDAL
* Qt 
* Entwine (as app or lib?)
