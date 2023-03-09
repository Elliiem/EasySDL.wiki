## ESDL_Poly
ESDL_Poly stores and handles data for polygons. It's main functionality is to triangulate Polygons and store the relevant data to draw these.
#

### Fields:
* std::vector<[ESDL_Index_Tri]()> tris -> the triangles the polygon consist of
* std::vector<[ESDL_Point]()> points -> the points of the polygon in clockwise order
* std::vector<[ESDL_Polar_Point]()> polar -> the polar points of the polygon in clockwise order

### Constructor:
* (std::vector<[ESDL_Point]()> Points)

### Functions:
* int [ResetTris()]()
* int [ResetPolar()]();
* int [Reset()]();
* int [Rotate(float deg)]();
* [ESDL_Vector]() [GetForward()]();

#
You can use one with [ESDL_DrawPoly]() or [ESDL_DrawPolyF](). It's values can be changed on the fly just make sure to call the corresponding reset function. 
#
See also:

[ESDL_Index_Tri]()

[ESDL_Point]()

[ESDL_Polar_Point]()

[ESDL_Vector]()

[ESDL_Poly::Rotate]()

[ESDL_Poly::GetForward]()

[ESDL_Poly::ResetTris]()

[ESDL_Poly::ResetPoly]()

[ESDL_Poly::Reset]()