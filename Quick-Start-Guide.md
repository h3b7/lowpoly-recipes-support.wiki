**This is still under construction...**

# Anatomy of a Recipe
[Recipes](Recipe) and their components ([Instructions](Instructions), [Requirements](Requirements), etc) are derived from from ScriptableObjects. 

A recipe runs a set of [Instructions](Instructions). Some instruction are general others require a target GameObject via an Instruction such as [Process Prefabs](Instruction-Process-Prefabs).

Elements are color coded to indicate their function:
* ![Recipe Icon](Images/IconRecipe_32x32.png) [Recipes](Recipe)
* ![Icon](Images/IconInstructions_32x32.png) General [Instructions](Instructions)
* ![Icon](Images/IconRequirement_32x32.png) [Requirements](Requirements)
* ![Icon](Images/IconPrefab_32x32.png) GameObject [Instructions](Instructions)
* ![Icon](Images/IconExtractors_32x32.png) [Mesh Instructions](Meshes)

All these elements are created via Unity's _Create_ menu.   

All Elements share some common features:
* **Lock:** An icon in the top right of the inspector window. Use this to enable of disable editing on the Element. There is a label to indicate the locked status.
* **Notes:** Use the Notes field to record any design decisions or the reasoning behind some settings.
* **Lists:** These have row numbers and are usually reorderable (When unlocked). Drag the row number to reorder.
* **Tools** Some Elements have tools at the bottom of their Inspector window. These are usually only available when the Element is unlocked.

# A Simple Recipe



***
[Home](Home)