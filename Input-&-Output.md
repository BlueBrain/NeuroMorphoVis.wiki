## Function

The _Input / Output_ panel of _NeuroMorphoVis_ allows users to import a morphology skeleton and set the output path where the different artifacts - such as analysis files, images, meshes, repaired morphology skeletons and even performance statistics - will be generated.   

This panel is as displayed in the GUI is shown below. 

<p align="center">
<img src="images/modules/io/io-panel.png" width=400>
</p>

## Input Data Options 
The current version of _NeuroMorphoVis_ can read morphologies stored in the following file formats:

+ The standard [SWC](http://www.neuronland.org/NLMorphologyConverter/MorphologyFormats/SWC/Spec.html) file format. 

+ [H5](https://developer.humanbrainproject.eu/docs/projects/morphology-documentation/0.0.2/index.html) file format. This format is specific to the [Blue Brain Project (BPP)](https://bluebrain.epfl.ch/) and [Human Brain Project (HBP)](https://www.humanbrainproject.eu/en/), but the python bindings of [HDF5](https://www.h5py.org/) library must be installed to the system to load it.

> We are currently extending _NeuroMorphoVis_ to add support to read standrd [Neurolucida](https://www.mbfbioscience.com/neurolucida) ASCII morphologies that are directly generated from microscopic reconstruction software solutions.   

## GUI 

## User Interface 
<p align="center">
  <img src="images/modules/panels/io-panel.png" width=800>
</p>

<p align="center">
  <img src="images/modules/panels/input-panel-open.png" width=400>
</p>



Once a morphology is loaded for a given input file, the output path is set by default to the following path under your home directory `$HOME/neuromorphovis-output` as shown below.

<p align="center">
	<img src="images/modules/io/io-default-output-paths.png" width=400>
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

