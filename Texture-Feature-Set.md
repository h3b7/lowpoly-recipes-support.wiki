![Icon](Images/IconRed_32x32.png)
# Summary
A Feature Set contains the bounds of features such as swatches within a Texture. They are used by the [UV Remap](Mesh-UV-Remap) Mesh Processor to remap Mesh UVs to a different texture. 

To create a Set from an existing Texture follow these steps:
1. Duplicate the Texture (CTRL+D).
2. Change the Texture Type to _Sprite_.
3. Change the Sprite Mode to _Multiple_.
4. Apply Changes.
5. Open the Sprite Editor (You may need to add the package)
6. Create Sprites for the features.
7. Create a new Texture Feature Set via the menu `Create->Recipes->Other->Texture Feature Set`
8. Drag and Drop the texture onto the Tool **Drop Sprite Texture to add as Features**

A Texture Feature Set will be created automatically by the [Texture Builder](Instruction-Create-Texture)

# Fields
* **Lock / Unlock:** This disables or enables editing on the element. 
* **Notes:** All elements have a notes field for recording decisions.
* **Features:** The named features in this set.
* **Features.Name:** The name of the feature.
* **Features.Bounds:** The bounds of the feature in a Texture .

# Tools
* **Drop Sprites to add as Features:** Add Sprites as Features. 
* **Drop Sprite Texture to add as Features:** Add all the child Sprites of a Sprite Texture. 

***
[Home](Home) - [Recipes](Recipes)
