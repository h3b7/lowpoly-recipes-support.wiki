![Icon](Images/IconInstructions_32x32.png)
# Summary
Loads prefabs at the specified path into the current scene.

# Fields
* **Lock / Unlock**: This disables or enables editing on the element. 
* **Notes**: All elements have a notes field for recording decisions.
* **Path:** Path to a folder with prefabs. 
* **Include Sub Folders:** Should sub-folders be searched for Prefabs to load.
* **How To Process:** Should named entries be excluded or exclusively included.
* **Named Prefabs:** provide a list of names to either include or exclude. This field supports regular expressions and wild-cards at the start and end.
* **Instructions:** A list of [Instructions](Instructions) to run for each prefab loaded

**[Note]** If the list of names is empty and How To Process is set to Include then nothing will pass. 
Instructions: Prefab instruction to run on each loaded prefab.

***
[Home](Home) - [Recipes](Recipes) - [Instructions](Instructions)
