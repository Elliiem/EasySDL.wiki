## ESDL_Polar_Point
ESDL_Polar_Point can be used to store the radius and angle of a polar coordinate

### Fields
* int r -> the radius of the point
* int deg -> the angle of the point
#
It will only be used internally to rotate a poly

The degree will be limited to 360°

the constructor takes two arguments (int deg, int r)
#
See also: 

ESDL_Point -> the same for Cartesian points

[ESDL_Point](https://github.com/Elliiem/EasySDL/wiki/ESDL_Point)