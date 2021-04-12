![Recipe Icon](Images/IconRecipe_32x32.png)

Recipes are constructed from reusable ScriptableObjects. These all inherit from the Element class which provides some base functionality. Further classes provide base support for different types of instruction: Instructions, Prefabs, Meshes etc.  

* **Lock / Unlock**: This disables or enables editing on the element. 

* **Notes**: All elements have a notes field for recording decisions.

**[Note]** Most Lists are reorderable by drag and drop.

The [Recipe](Recipe) is the root object and is what lists the [Instructions](Instructions) to run. It also references [Requirements] (Requirements) that must be met before the [Recipe](Recipe) can be built.

***
[Home](Home)