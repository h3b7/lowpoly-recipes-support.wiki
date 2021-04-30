# Summary
The Texture Inspector tool is used to quickly visualise a texture and see how a Model's UV channel maps onto the Texture.
Also provides tools for inspecting color and UV coordinates.

# Quick Start
1. Drag and drop a Texture onto the main area.
2. Centre Click & Drag the mouse to Pan the texture.
3. Scroll Wheel to Zoom. 
4. Left click to add Selection Points.
5. Drag a GameObject from the hierarchy to show its UVs. 

**[Note]** The last point selected will be a larger symbol and will remain after clearing. This is to allow you to keep track when copying points.

# Layout
* **Texture Info:** The current texture and its size
* **Restore:** Button to restore the current texture (remove UV overlays)
* **Color Format:** Output format for the 'Copy and Clear' button. 
   _Hex_: "#707C84FF"
   _Float_: (0.3529412f, 0.3764706f, 0.4f,1f)
* **Color Data:** Displays the color for the selected points 
* **Copy And Clear:** Copies the content of the Color Data to the clipboard and clears the points. 
* **UV Data:** Displays the UV coordinates for the selected points 
* **Copy And Clear:** Copies the content of the UV Data to the clipboard and clears the points. 
* **Reset Pan and Zoom:** Restores Pan and Zoom settings. 
* **Clear Color Points:** clears the selected points. 
* **Help:** Opens this page. 

# Settings
The settings for this window are stored in _Assets/H3B7/TextureInspector/Settings.asset_.

***
[Home](Home)