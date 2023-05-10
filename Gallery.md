

## Neuron Group

<p align="center">
	<img src="images/renderings/neuron-group.jpeg" width="800">
</p>


## Somata Reconstructions

### Neocortical Somata 

Aggregate plot of the reconstructed somata profiles of 55 different neocortical neuronal morphologies. 
The somata are reconstructed with the SoftBody method that uses the physics engine of Blender.

<p align="center">
	<img src="images/renderings/somata-ncc.jpeg" width="800">
</p>

### Varying SoftBody Stiffness 

The __Stiffness__ slider in the __Soma Reconstruction__ toolbox controls the spring stiffness of the soft body object. A low value creates very weak springs (more flexible "attachment" to the goal), a high value creates a strong spring (a stiffer "attachment" to the goal). The animations below demonstrate how stiffness variations impact the progressive reconstruction of the soma and its final profile.

<center>

| 0.01            | 0.10      | 0.99      |
| :----: | :----: | :----: | 
| <img src="images/modules/soma/0.01.gif" width=250> |  <img src="images/modules/soma/0.10.gif" width=250> | <img src="images/modules/soma/0.99.gif" width=250> |

</center>

### Varying Radius Scale Factor 

The initial ico-sphere used to reconstruct the final soma profile can be scaled before the pulling action is applied to it during the simulation. This scaling will impact the final profile shape as shown in the following comparison where 0.25, 0.50 and 0.9 scale factors are used. The __Radius Scale Factor__ parameter in the __Soma Reconstruction__ toolbox is used to apply this scale from the GUI. 

<center>

| 0.25      | 0.50      | 0.90      | 
| :----: |:----: | :----: |  
| <img src="images/modules/soma/scale-0.25.gif" width=250> |  <img src="images/modules/soma/scale-0.50.gif" width=250> | <img src="images/modules/soma/scale-0.90.gif" width=250> |

</center>


## Single Cell Renderings 

### From Model to Reality 

__Flat__ shading is used to render the morphology skeleton (on the left) and the __Super Electron Light__ shading is used to render the reconstructed mesh (on the right). The surface of the mesh looks very realistic when we combine the __Curvy__ edges and __Rough__ surface parameters in the __Mesh Reconstruction__ toolbox. 

<p align="center">
	<img src="images/renderings/model_to_reality_1.jpeg" width="800">
</p>

Similar to the previous rendering, the __Toon__ shader is used to create nice sketches and illustrations for your paper. 

<p align="center">
	<img src="images/renderings/model_to_reality_3.jpeg" width="800">
</p>

### Flat Shading, Toon Shading and Wax Shading 

The same morphology is rendered with __Flat__, __Toon__ and __Wax__ shading to turn a raw morphology model into a photorealistic neuron rendering. 

<p align="center">
	<img src="images/renderings/model_to_reality_2.jpeg" width="800">
</p>

### Toon Shading for a Mesh with a Rough Surface  

<p align="center">
	<img src="images/renderings/toon_shading_mesh.jpeg" width="800">
</p>

## Artistic Renderings 

### Hippocampal Neuron 

<p align="center">
	<img src="images/renderings/hippocampal_neuron.jpeg" width="600">
</p>



### Dancing Neuron

<p align="center">
	<img src="images/renderings/dancing_neuron_2.jpeg" width="600">
</p>

### Apoptic Neuron

<p align="center">
	<img src="images/renderings/apoptic_neuron.jpeg" width="800">
</p>

### Realistic Subsurface Scattering

<p align="center">
	<img src="images/renderings/detail.jpeg" width="600">
</p>


### Scary Neuron

<p align="center">
	<img src="images/renderings/scary-neuron.jpeg" width="600">
</p>

### Plastic Shader

<p align="center">
	<img src="images/renderings/artistic-neuron.jpg" width="400">
</p>

### Skinning-based Mesh

<p align="center">
	<img src="images/renderings/skinning_meshes.jpeg" width="800">
</p>


## Blood Vessels

<p align="center">
	<img src="images/renderings/vessels.jpeg" width="800">
</p>

## Repairing Artifacts 

<p align="center">
	<img src="images/renderings/repair.jpeg" width="800">
</p>

## Analysis

### Pyramidal Neuron 1 

<p align="center">
	<img src="images/renderings/analysis_1.jpeg" width="800">
</p>

### Pyramidal Neuron 2

<p align="center">
	<img src="images/renderings/analysis_2.jpeg" width="800">
</p>

### Interneuron  

<p align="center">
	<img src="images/renderings/analysis_3.jpeg" width="800">
</p>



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

