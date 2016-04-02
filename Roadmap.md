# Roadmap
The planned features for this project are many, however it is mostly worked on in spare time, so progress is slow.  

- Planned features, should be implemented, eventually
    - Global lighting for transparent objects.
    - Search external folder for BuildWorldFunction implementing classes. 
    - Constructive Solid Geometry. This is possibly difficult and may require a rewrite of some vital interfaces.
    - Text file scene description. Needs a parser and a BuildWorldFunction implementation.  
- Possible features, would like to have, but unlikely
    - Better parallelization.
    - Real torus primitive.
    - Subsurface scattering.
    - Subdivision surfaces.
    - Volume rendering.


Some of these things are features that require somewhat large changes to the code base, other should be easy to add.  Many of the features mentioned here are implemented in the book Physically Based Rendering, another ray tracing book.  Some of the features in that book should be fairly straight forward to implement in this code base, and others may be much more difficult as the two books use pretty different architectures.  
