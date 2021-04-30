![Icon](Images/IconPrefab_32x32.png)
# Summary
Searches for Mesh Renderers on the current GameObject and its children. For each Renderer found the set of Mesh Instructions will be run.

# Fields
* **Lock / Unlock:** This disables or enables editing on the element. 
* **Notes:** All elements have a notes field for recording decisions.
* **Include Inactive:** When searching for Renderers this option forces the search to look in inactive children.
* **Default Sub-Mesh Mode:** Controls what to do with Sub-Meshes. _Default_ (Sub-Mesh), Ignore (effectively delete), Main (merge into the main mesh), Sub-Mesh (create a sub-mesh), Extract (the Sub-Meshes are extracted as separate meshes)
* **Save Sub-Meshes As Child Assets:** If the Sub-Mesh mode is _Extract_ then the extracted mesh will be added as a child asset. 
* **Replace Materials:** Replace the material with those named by the Sub-Mesh.
* **Instructions:** The [Mesh Instructions](Meshes) to run for each Mesh. These are run in order. **[Note]** the list can be reordered by dragging the line number.
* **Named Mesh Mode:** Should Named Meshes be _Included_ or _Excluded_
* **Named Meshes:** A list of Mesh names. These support [Regular Expressions](String-Matching) and [limited Wildcards](String-Matching)  

# Tools
* **Drop Mesh to add to named list**: Drag and Drop a Mesh to add its name to the Name list.

***
[Home](Home) - [Recipes](Recipes) - [Instructions](Instructions)
