![Icon](Images/IconRed_32x32.png)
# Summary
Draw a set of Features at pre-defined positions relative to each other.

Used by the [Texture Builder](Instruction-Create-Texture).

# Fields
* **Lock / Unlock:** This disables or enables editing on the element. 
* **Notes:** All elements have a notes field for recording decisions.
* **Sub Features:** The child Features that make up this Feature.
* **Sub Features.Name:** The name of the child Feature.
* **Sub Features.Feature:** The Feature to draw at the supplied position. **[Note]** Nested Complex Features will be ignored.
* **Sub Features.Position:** The position in pixels of the child Feature within this Feature.

***
[Home](Home) - [Recipes](Recipes) - [Instructions](Instructions) - [Texture Builder](Instruction-Create-Texture)