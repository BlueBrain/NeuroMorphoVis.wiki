## Table of Contents

- [Morphology Editing Panel](#morphology-editing-panel)
  * [User Interface](#user-interface)
  * [Opening the Morphology Editing Panel](#opening-the-morphology-editing-panel)
  * [Editing Morphology](#editing-morphology)
  * [Notes](#notes)

# Morphology Editing Panel
In certain cases, in particular, when a morphology file is downloaded from an open database, this morphology could be broken, i.e. self-intersecting branches or overlapping samples on any of its arbors. For such reasons, we have added a little utility that allows the user to sketch the morphology skeleton and edit the skeleton samples by moving the samples from one point to another. Then, the user can either export this modified morphology skeleton or to use it for other toolboxes in _NeuroMorphoVis_.

## User Interface 
<p align="center">
  <img src="images/modules/panels/editing-panel.png" width=800>
</p>

## Opening the Morphology Editing Panel

<p align="center">
  <img src="images/modules/panels/all-tabs-closed.png" width=400>
</p>

When you toggle (or click on) the __Morphology Editing__ tab highlighted above, the following panel, or a similar one depending on the version of _NeuroMorphoVis_, will appear.

<p align="center">
  <img src="images/modules/panels/editing-panel-open.png" width=400>
</p>


## Editing Morphology 

After opening the __Morphology Editing__ panel, the user can sketch the a tube representation of the morphology to visualizae and analyze its three-dimensional structure by clicking on __Sketch Skeleton__ button. This will draw the entire morphology skeleton as a group of disconnected sections, where each section is drawn as an independent polyline. 

<p align="center">
  <img src="images/modules/editing/1-sketch-skeleton.jpeg" width=800>
</p>

The user can navigate in the scene and select a specific section to edit, given that the section has an obvious artifact.

<p align="center">
  <img src="images/modules/editing/2-select-arbor.jpeg" width=800>
</p>

After the selection of the arbor of interest, it is better to enlarge the view by zooming in the scene using the mouse.

<p align="center">
  <img src="images/modules/editing/4-select-arbor-for-processing.jpeg" width=800>
</p>

The user can then modify the skeleton by clicking on the __Edit Coordinates__ button on the __Morphology Editing__ panel, which will convert the tubes representation into a skeleton with a series of points connected with poly-lines. Note that all the arbors of this morphology are all connected to the origin. 
When the outline of the morphology skeleton will appear, every sample in the skeleton will be clearly visible as a solid dot.

<p align="center">
  <img src="images/modules/editing/5-edit-skeleton.jpeg" width=800>
</p>

After identifying a broken sample from the sketched skeleton, the user can move it from one point to another. Select on the point (or sample) of interest using the right mouse click. 

<p align="center">
  <img src="images/modules/editing/6-select-sample.jpeg" width=800>
</p>

From the left side of Blender, switch from the select mode to the move mode by clicking on the arrows icon. Then the corrdinates will appear on the selected sample.  
<p align="center">
  <img src="images/modules/editing/7-move-sample.jpeg" width=800>
</p>

You can then move this sample to repair the morphology skeleton. 
<p align="center">
  <img src="images/modules/editing/8-move-sample.jpeg" width=800>
</p>

Once done and you are satisfied with the new position, you click on the __Update Corrdinates__ button in the __Morphology Editing__ panel.
<p align="center">
  <img src="images/modules/editing/8-update-coordinates.jpeg" width=300>
</p>

The outline view of the morphology will disappear and the polylines will re-appear after editing the morphology skeleton. 
<p align="center">
  <img src="images/modules/editing/9-branch-edited.jpeg" width=800>
</p>

A comparison between the section before and after the editing is shown in the following figure. 
<p align="center">
  <img src="images/modules/editing/10-comparison.jpeg" width=800>
</p>

You can export this modified skeleton by clicking on the __SWC(.swc)__ export button in the __Morphology Editing__ panel. 

A comparison between the section before and after the editing is shown in the following figure. 
<p align="center">
  <img src="images/modules/editing/11-swc.png" width=300>
</p>

From then you can use the updated skeleton to visualize the morphology from the __Morphology Toolbox__ or create a mesh from the __Mesh Toolbox__. 

## Notes

+ This toolbox is only valid to change the positions of the morphological samples only and cannot be used to scale their radii or remove any samples for the moment. 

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
  <img src="images/logos/epfl-logo.jpg" width=200>
</p>