# Empire Earth Modification Tutorial

***

Authors: v1.0 - Matthew Hastings (M-J-Hastings#1986)

Date: 27.01.2021

***

## Software Tools Required

- [Empire Earth Studio II](https://github.com/EE-modders/Empire-Earth-Studio-2/releases) (EESII)
- [Blender](https://www.blender.org/)
- [GNU Image Manipulation Program](https://www.gimp.org/) (GIMP)  
  *This document was created while using EESII v0.2.2, Blender 2.91.0, and GIMP 2.10.22 and the instructions may go out of date.*

***

## Suggested folder setup for easier editing.

EE Editing  
... Game Data  
......... extracted_decompressed  
......... Modifications  
... Models  
......... Place Models in Game (shortcut to *...Empire Earth\Data\Models*)  
......... loose edited model files (*.cem* & *.blend*)  
... Textures  
......... Place Textures in Game (shortcut to *...Empire Earth\Data\Textures*)  
......... loose edited texture files (*.ssa* & *.tga* & *.xcf*) 

There is already a **Models** folder in the games **Data** folder, but the **Textures** folder will have to be created manually in the games **Data** folder.  

With this structure, when you save and export model and texture files from Blender and GIMP, you can drag them from your working folder directly to the game data folder. Also have a return shortcut to their respective editing locations (from *Empire Earth\Data...\Models...Textures* to *EE Editing...\Models...Textures*).

***

## 1 - Extracting the game data from the Stainless Steel Archive (SSA).

- In **File Explorer**  
  ...create a new folder for the soon-to-be extracted game data (put it somewhere logical, such as *Documents < EE < Game Data* as above).  
  ...open the new folder, *right click* in the **Address Bar**, select **Copy address as text**.  
  ...locate the game data archive. (If using the GOG version, it will be something like *C:\Program Files (x86)\GOG Galaxy\Games\Empire Earth Gold\Empire Earth\Data\data.ssa*)
- Run **EESII**.
- In **EESII**, select the **Archives (SSA)** tab, select the **Output folder** button (a **dialog box** will appear).
- In the **dialog box**, *right click* in the **Folder:** field and select **Paste**, then select the **Select Folder** button.
- Drag the data.ssa file from **File Explorer** and drop it onto the **Archives (SSA)** tab. (If this has worked, you will see a list of game files in the central box; for example, *civilisations\assyrian empire.civ*)
- In the **Archives (SSA)** tab, select the **UNPACK** button. (This may take several minutes; you can see the progress in the black **EESII** kernel window.)
- When the **Done!** window appears, close **EESII**.

***

## 2 - Importing Computer Graphics Metadata (CEM) files to Blender.

### 2.1 - Installing the CEM importer add-on.

*CEM files are not supported by vanilla Blender, so an import/export add-on must be installed. All credit for the import/export add-on goes to **zocker_160**.*

- Download the **Blender CEM add-on** **zip file**. (NOT PUBLISHED YET)
- Run **Blender**.
- In **Blender**, select **Edit** < **Preferences** (a **dialog box** will appear) < **Add-ons** < **Install...** (a second **dialog box** will appear.)  
- In the second **dialog box**, navigate to the location of the **zip file** and select it, select **Install Add-on**.  

### 2.2 Importing a file.

- In **Blender**, select **File** < **Import** < **Empire Earth (.cem)** (a **dialog box** will appear.)
- In the **dialog box**,  
  ... navigate to the location of the **CEM files** (The file path to the **CEM files** will be something like *C: \ ... \ New Folder \ extracted_decompressed \ models*.), select the desired **CEM file**.  
  ... select **clean whole scene (!)** on the right.  
  ...*this stops a 'collection' containing a camera and a light source from being added on import; if this 'collection' were added, it would have to be deleted manually before export for the import/export add-on to work.*  
  ... select **Import CEM**

***

## 3 - Editing models in Blender.

When it comes to actually using **Blender**, there is a wealth of indepth tutorials on the internet - to learn the basics, I turned to [this YouTube channel]( https://youtube.com/playlist?list=PLa1F2ddGya_-UvuAqHAksYnB0qL9yWDO6). It is a steep learning curve, especially for those unused to creative suites. Having started from scratch myself, I would recommend spending some hours alone with **Blender** and your chosen video tutorials, before tackling **EE** models. Once you know your way around the programme, import some of your favorite models and mess about with them.

Below are some notes about some useful commands - it is not exhaustive, so scour the internet for the other 99% of things you can do in **Blender**.

### Layout

- *Select Object* < **H** (or **Scene Collection** < **Eye**) - Hides the selected object, making assessment and manipulation of other objects easier.

### Modelling

#### Cleaning the Model

- Reducing the number of vertices in the model - **A** (or **Toolbar** < **Select** < **All**) < **Toolbar** < **Mesh** < **Clean Up** < **Merge by Distance** - This combines the sets of vertices that share the same coordinate space, making manipulation easier.
- Separate section of the model - *Select Vertex* < **L** < **P** (or *right-click* < **Separate** or **Toolbar** (Right side) < **Mesh** < **Separate**) < **Selection** - This separates the selected connected vertices into a seperate **Vertex Group**, making manipulation easier.
- Locate and delete duplicate faces (most duplicate faces are deliberate, and allow for duplicate normals of the same faces in the game, so that it displays the textures on the inside and outide where necessary. However, as you can not rotate the camera in the game, most of the duplicate faces in the original models are unnecessary and slow down performance with no benefit to the user.
- Make sure all face normals are facing outwards to start (if duplicate normals are required they can be added later). **Toolbar** < **Viewport Overlays** (Dropdown) < **Display Normals** (Button at the bottom). *Select in-wards pointing faces*  < **Alt-N** < **Flip**.
- To apply all transformations that have been made in **Object mode**, **A** < **Ctrl-A** (or **Toolbar** < **Object** < **Apply**) < **All Transforms**. [This will set the **Location**, **Rotation**, and **Scale** values to 0.](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/apply.html)

### UV Mapping

- There must be continuity between the several 2D vertices that correspond to each single (merged) 3D vertex; if there is a discontinuity, then the texture will tear or not display at all.
- If the texture is not complete (for example, a repeating pattern that is mapped onto more than one face), then the model must be wrapped back in the oposite direction when it reaches the edge of the texture.
- If the model is meant to be open, such as a tent, then the face(s) that can be seen on the inside and the outside needs to point inwards and outwards. Each face can only have one normal, so the face(s) must be duplicated and then inverted; this will result in two faces that are completely indentical (material, texture, and so on)other than that their normals are opposite. *Select Face(s)* < **Shift-D** (or **Toolbar** < **Mesh** < **Duplicate**), *Right-Click* (so that the duplicate is created in the same place as the original), **Alt-N** < **Flip** (the normal of the duplicate faces will now be opposite to that of the original face).
- So you can see that the normals are as you intend, select **Toolbar** < **Viewport Shading** (dropdown on far right of **Toolbar**) < **Backface Culling**. Textures now only display on the positive normal side of faces, instead of on both sides.

## 4 - Editing Textures in GIMP

- To blend the edges of a model texture into the other game textures, add partial transparency...  
  ... **Toolbar** < **Layer** < **Mask** < **Add Layer Mask...**  
  ... When you have finished, *Right-Click* **Active Layer** < **Apply Layer Mask...**  
  *While editing the mask, transparency is determined by drawing over the image in grey scale (black-transparent to white-opaque).*
- To export an edited or new **Texture** from **GIMP**...  
  ... **CTRL-E** (or **Toolbar** < **File** < **Export...**) (a **Dialog Box** will appear)  
  ... in the **Dialog Box**, rename as *[Name]*_**.tga**_ < **Export** (a second **Dialog Box** will appear)  
  ... in the second **Dialog Box**, deselect **RLE Compression** < **Export**  
  *For an edited .tga file to be converted back to an .sst by **EESII**, it must not be compressed when exported from **GIMP**.*
