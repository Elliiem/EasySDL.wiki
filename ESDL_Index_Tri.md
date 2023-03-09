## ESDL_Index_Tri
ESDL_Index_Tri is the same as a normal [ESDL_Tri](), exept it stores indexes in a point list.

### Fields:
* Uint8 p0 -> first index
* Uint8 p1 -> second index
* Uint8 p2 -> third index
* ESDL_Color color -> a color value (used for [WireframeMode]())

### Constructors:
* (Uint8 P0,Uint8 P1,Uint8 P2,ESDL_Color Color)
* (Uint8 P0,Uint8 P1,Uint8 P2)
#

Its used internally to store connected points in a [ESDL_Poly]() (ESDL_Poly::tris).
If you don't specify the color it will be randomly assigned.

#
See also:

[ESDL_Poly]()

[ESDL_Tri]()