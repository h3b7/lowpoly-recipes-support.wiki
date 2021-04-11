# Description
Loads prefabs at the specified path into the current scene.

# Fields
* **Path:** Path to a folder with prefabs. 
* **Include Sub Folders:** Should sub-folders be searched for Prefabs to load.
* **Named Prefabs:** provide a list of names to either. This field supports regular expressions and wild-cards at the start and end.
* **How To Process:** Should named entries be exclude or exclusively include.

**[Note]** If the list of names is empty and How To Process is set to Include then nothing will pass. 
Instructions: Prefab instruction to run on each loaded prefab.
