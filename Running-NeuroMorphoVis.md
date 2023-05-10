## Table of Contents 
- [Linux & Windows](#linux--windows)
- [macOSX](#macosx)
- [Navigation](#navigation)

# Linux & Windows

> **NOTE:** The following steps are tested on Windows 10, __Ubuntu__ and __RedHat__ only.

1. Open the directory where you downloaded and extracted your package.
<p align="center">
	<img src="images/installation/linux/install-linux-1.jpeg" width=800>
</p>

> **NOTE:** The package will be extracted in a directory whose name contains the version of Blender, for example, if users select installing _NeuroMorphoVis_ with Blender 2.80, the directory name will be ```neuromorphovis-blender-2.80```.

2. Afterwards, open the Blender directory ```blender-neuromorphovis```. 

3. Double click on the **blender** executable. 
<p align="center">
	<img src="images/installation/linux/install-linux-2.jpeg" width=800>
</p>

4. The user interface of Blender will pop up on your screen. At this moment all you have to do is to load the add-on.  
<p align="center">
	<img src="images/installation/linux/install-linux-3.jpeg" width=800>
</p>

5. Go to the __Edit__ menu and click on it. The select __Preferences__, which is the last element in the menu. 
<p align="center">
	<img src="images/installation/linux/install-linux-4.jpeg" width=800>
</p>

6. The __Blender Preferences__ panel will pop up. From there, click on the __Add-ons__ button on the left. 

<p align="center">
	<img src="images/installation/linux/install-linux-5.jpeg" width=800>
</p>

7. Load _NeuroMorphoVis_ by clicking on the __3D View: NeuroMorphoVis__ add-on. If the checkbox is ticked, this means that _NeuroMorphoVis_ is loaded in Blender. Then close the __Blender Preferences__ panel.

<p align="center">
	<img src="images/installation/linux/install-linux-6.jpeg" width=800>
</p>

5. Once you click the **N** key on your keyboard, _NeuroMorphoVis_ tab will appear on the right side of Blender (only for Blender 2.8X or later, otherwise it will appear on the right).
<p align="center">
	<img src="images/installation/linux/install-linux-8.jpeg" width=800>
</p>

6. Click on the **Morphology File dialogue** button to select an input morphology and then click on the **Load** button, et viola.
<p align="center">
	<img src="images/installation/linux/install-linux-9.jpeg" width=800>
</p>

7. After loading the morphology, you can switch between the different toolboxes (or panels) to perform different operations on the morphology (analysis, visualization, rendering, meshing, etc...)  

# macOSX
1. Open the directory where you downloaded and extracted your package.
<p align="center">
	<img src="images/installation/mac/install-mac-1.jpg" width=800>
</p>

2. Normally, you can run Blender by double clicking on the **Blender.app** file. But this approach might not be valid due to macOSX security restrictions. If this approach doesn't work, we recommend to proceed to the alternative step in 3.

<p align="center">
	<img src="images/installation/mac/install-mac-2.jpg" width=800>
</p>

3. If the Blender application does not start, you can run Blender from your terminal. We have added a shell script that you can execute as follows 
```
./run-blender-neuromorphovis.sh
```

4. The user interface of Blender will pop up on your screen.
<p align="center">
	<img src="images/installation/mac/install-mac-3.jpg" width=800>
</p>

5. Once you click the **N** key on your keyboard, _NeuroMorphoVis_ addon will appear on the right side of Blender.
<p align="center">
	<img src="images/installation/mac/install-mac-4.jpg" width=800>
</p>

6. Click on the **Morphology File dialogue** button to select an input morphology and then click on the **Load** button, et viola!
<p align="center">
	<img src="images/installation/mac/install-mac-5.jpg" width=800>
</p>

7. After loading the morphology, you can switch between the different toolboxes (or panels) to perform different operations on the morphology (analysis, visualization, rendering, meshing, etc...)  

> **NOTE:** By default, the output directory will be set to your home directory, but you can change it from the **Output Options**.

# Navigation 

+ Starting 
  + [Home](https://github.com/BlueBrain/NeuroMorphoVis/wiki)
  + [Downlading NeuroMorphoVis](https://github.com/BlueBrain/NeuroMorphoVis/wiki#downloading-package)
  + [Installing NeuroMorphoVis](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Installation)
  + [Running NeuroMorphoVis](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Running-NeuroMorphoVis)
  + [FAQs](https://github.com/BlueBrain/NeuroMorphoVis/wiki/FAQs)

+ Panels 

  + [Input / Output](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Input-&-Output)
  + [Morphology Analysis](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Morphology-Analysis)
  + [Morphology Editing](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Morphology-Editing)
  + [Soma Reconstruction](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Soma-Reconstruction)
  + [Morphology Reconstruction](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Morphology-Reconstruction)
  + [Synaptics](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Synaptics)
  + [Mesh Reconstruction](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Mesh-Reconstruction)
  + [About NeuroMorphoVis](https://github.com/BlueBrain/NeuroMorphoVis/wiki/About)

+ Other Links 

  + [Analysis Kernels](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Analysis)
  + [Colors & Shading](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Colors-&-Shading)
  + [Configuration File](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Configuration-File)

--- 

<p align="center">
  <img src="images/logos/neuromorphovis-logo.png" width=500>
</p>

<p align="center">
  <img src="images/logos/epfl-logo.png" width=200>
</p>

