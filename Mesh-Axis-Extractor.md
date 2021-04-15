![Icon](Images/IconExtractors_32x32.png)
# Summary
Split a mesh along X,Y,Z axis 

**[Note]** This extractor is intended for meshes that have already been extracted into a sub mesh with spatially distinct groups. E.G. A car indicator lights that have been extracted by their UVs and needs to be further extracted into Left and Right. As such it is simplified to just check the first vertex of a triangle.

# Fields
* **Lock / Unlock:** This disables or enables editing on the element. 
* **Notes:** All elements have a notes field for recording decisions.
* **X Negative:** Name given to the sub mesh.
* **X Positive:** Name given to the sub mesh.
* **Y Negative:** Name given to the sub mesh.
* **Y Positive:** Name given to the sub mesh.
* **Z Negative:** Name given to the sub mesh.
* **Z Positive:** Name given to the sub mesh.
* **Origin:** An offset for the origin of the split.

**[Note]** If you don't want an axis then set its origin to cover the entire mesh. E.G. To have just front and back set the origin something like (999,999,0)


***
[Home](Home) - [Recipes](Recipes) - [Meshes](Meshes)
