## ESDL_Tri
ESDL_Tri is used to store three Points

### Fields
* ESDL_Point p0 -> first point
* ESDL_Point p1 -> second point
* ESDL_Point p2 -> third point
* ESDL_Color color -> a color value (not used)
#

### Constructors:
* (int x0,int y0,int x1,int y1,int x2,int y2) 
* (ESDL_Point P0,ESDL_Point P1,ESDL_Point P2)
* (ESDL_Point P0,ESDL_Point P1,ESDL_Point P2,ESDL_Color Color)
* (int x0,int y0,int x1,int y1,int x2,int y2,ESDL_Color Color)
#

Its used for the ESDL_DrawTri function.

#
See also:

[ESDL_Point](https://github.com/Elliiem/EasySDL/wiki/ESDL_Point)

[ESDL_Poly]()

[ESDL_Index_Tri]()