# Roadmap
The planned features for this project are many, however it is mostly worked on in spare time, so progress is slow.  

- In progress, Book Exercise Features
    - 3.9, Error checking and handling. Currently program just prints exceptions which may not be visible to the user.
    - 4.1, Trace function 4.1: f(x,y)=1/2(1+sin(x^2y^2)) 
    - 9 Camera features
        - 9.4 Allow user to specify view direction
        - 9.5 Allow user to specify field of view in degrees
        - 9.6 Adjust camera and viewport based on field of view and resolution.
        - 9.7 (Partial, functions exist but do nothing) Implement roll angle.
        - 9.8 Implement camera-space transformations (pitch, yaw, translations)
    - 11.10 Correct square fisheye camera projection
    - 11.14 Cylindrical camera implementation.
    - 14.10 Same as 4.1
    - 14.12 Change tone mapping from constant to user specified. This will be implemented with has-a relationship rather than inheritance as the exercise mentions.
    - 15.10 Implement Blinn model highlights
    - 15.11 Implement Plastic material
    - 16.5 Clip maps, book claims website will have sample code, it does not.  Should be able to do it anyway
    - 18.10 Surface area independent area light power
    - 21.15 Transformable area lights
    - 22.11 Implement Bounding Volume Hierarchy
    - 24 Reflective features
        - 24.7 Reflective material that does not have a direct lighting component    
        - 24.19 Implement paraboloid. Book claims website will have sample, but it does not. 
    - 28 Dielectric features
        - 28.28 Glass of water with rounded bottom and rounded interior bottom
        - 28.34 Flat Bottomed fish bowl
        - 28.35 Flat bottomed rounded edged fish bowl
        - 28.36 Horizontal flat topped fish bowl
        - 28.40 Adaptive depth control or ray culling
        - 28.41 Fresnel reflector
        - 28.42 Glossy transmitter
    - 29 Texture Image Features
        - 29.2 Mappings for tiling or partially mapping an image to an object
        - 29.3 Toroidal mapping (using parametric torus primitive this may not work well)
        - 29.7 Semi-transparent earth. (Could be implemented as clip map, but says to see 31.17 which is a texture for material selection.
        - 29.10 (Partially Complete, JPEG, PNG, BMP, GIF (javax.imageio.ImageIO default readers) my own PPM reader implementation (Any BufferedImage)) Read other image types.
    - 30.9 Implement more checkered material classes.
    - 31 Procedural texture features
        - 31.15 Multiplicative texture.
        - 31.16 Texture chooser texture.
        - 31.17 31.15 and 31.16 for materials
        - 31.30 Worley noise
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

Completed:
- 9.3 (Complete) Allow user to specify up vector
- 16.7 (Complete) optional shadow cast
- 24.22 (Complete) Upgrade area light shade to work recursively. For reflective objects

