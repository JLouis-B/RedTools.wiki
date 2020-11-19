### Prepare your models

In the first place, you have to export your 3D models in a format supported by the converter.
The list of the supported formats is the list of the formats supported by the Irrlicht engine or by the Assimp, you can find these list [here](http://irrlicht.sourceforge.net/?page_id=45) and [here](https://github.com/assimp/assimp) (There's also 3D World Studio (.smf) and other formats because these lists aren't up to date).

About the textures of your model :
- Don't use capital letters in the name of the textures, it can cause problems
- For a normal map, set the same name than the diffuse map, but with a "_n" suffix. For the specular maps, use the "_s" suffix
- If the textures are not loaded correctly in the Redkit, you can (re)set the textures manually.

If you use more than one LOD, you should set each LOD at the same position in your 3D software and export each LOD in a separated file (one file per LOD).
If you use a collision mesh, it works exactly like the LODs, set your collision mesh at the position of the object and export the collision mesh in a separated file.

In this example, I have made a 3D model in Blender (with 2 LOD), and I exported it in the .obj format, because it's a very simple format well supported by Blender and Irrlicht.

![](http://jlouisb.users.sourceforge.net/img/tuto_redkit_blender.png)

### Usage of the converter

After this, I import these files in the converter. To do this :
- Start the converter
- Click on the "Select 3D models" button, and I load my LOD0 (the most detailed LOD) model.

![](http://jlouisb.users.sourceforge.net/img/tuto_redkit_modelInRedtools.png)

- To add the LOD1 (less detailed), I go to Redkit tools/LOD/LOD/LOD1 to select the LOD1 layer, and I load the LOD1 model with the "Select 3D models" button.

![](http://jlouisb.users.sourceforge.net/img/tuto_redkit_lodMenu.png)

- Now, I will set the size of my object. I go to Redkit tools/Size, and I set the size of the object. This will be the size of the object in the Redkit.

![](http://jlouisb.users.sourceforge.net/img/tuto_redkit_sizeOriginal.png)

- To ensure that the model scale stays the same, copy the last three numbers of one the values and bring them behind the comma eg. 0.21774 meters is not the actual size of the church that is 21,774 meters high in the 3D program

![](http://jlouisb.users.sourceforge.net/img/tuto_redkit_sizeFixed.png)

- After this, select "RedEngine (.re)" in the format selector, set the name of your file, and click on the "Export" button.

Now you have your .re file.

### Import in the Redkit

Open the Redkit, and import the textures before the .re file. Import your .re file (right click/import/mesh), and your model is ready in the Redkit.

![](http://jlouisb.users.sourceforge.net/img/tuto_redkit_redkitImport.png)
![](http://jlouisb.users.sourceforge.net/img/tuto_redkit_redkitImported.png)
