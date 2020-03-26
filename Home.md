# Introduction 

## Features

_NeuroMorphoVis_ provides four major toolboxes that can be used for 

+ Automated analysis of neuronal morphology skeletons that are digitally reconstructed from optical microscopy stacks. 
+ An easy context to load broken morphology skeletons and repair them manually. 
+ Sketching and building three-dimensional representations of the morphology skeletons using various methods for visual analytics. 
+ Automated reconstruction of accurate three-dimensional somata profiles, even with classical morphology skeletons that do not have any three-dimensional data of their somata. This approach uses the physics engine of Blender based on Hooke's law and mass spring models.
+ Automated reconstruction of polygonal mesh models that represent the membranes of the neuronal morphologies based on the piecewise meshing method presented by [Abdellah et al., 2017](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-017-1788-4).
+ Fast mesh reconstruction based on skinning and union operators for artistic rendering. 
+ Accurate mesh reconstruction with meta balls to create watertight meshes for reaction-diffusion simulations.
+ Automated generation of high quality media for scientific documents and publications using different shading styles and materials. 
+ Multiple interfaces: user-friendly graphical user interface, a rich command line interface, editable configuration files and a high level python API for python scripting.
+ Importing morphologies in multiple file formats including [SWC](http://www.neuronland.org/NLMorphologyConverter/MorphologyFormats/SWC/Spec.html), [H5](https://developer.humanbrainproject.eu/docs/projects/morphology-documentation/0.0.2/index.html) or even from a [BBP circuit](https://portal.bluebrain.epfl.ch/resources/models/microcircuits-2/) using GIDs and cell targets. 
+ Exporting the reconstructed meshes in several file formats including [PLY](https://en.wikipedia.org/wiki/PLY_(file_format)), [OBJ](https://en.wikipedia.org/wiki/Wavefront_.obj_file), [STL](https://en.wikipedia.org/wiki/STL_(file_format)) and also as a Blender file ([.blend](https://en.wikipedia.org/wiki/Blender_(software)#File_format)).
+ Parallel batch processing on multi-node visualization clusters using [SLURM workload manager](https://slurm.schedmd.com/). 

# Package Details 

## Downloading Package 


## Installation 
The end users are recommended to download the archives from the links provided in the previous section. But if the users are willing to contribute and extend _NeuroMorphoVis_, we recommend to install it as described in this installation guide.

# Modules and Panels 
_NeuroMorphoVis_ is composed of several modules exposed to the users via different panels under the _NeuroMorphoVis_ tab in Blender GUI.

The current version of _NeuroMorphoVis_ has the following panels:

+ Input / Output Panel
+ Morphology Analysis Panel
+ Morphology Editing Panel
+ Soma Reconstruction Panel
+ Morphology Reconstruction Panel
+ Mesh Reconstruction Panel
+ About Panel

## Input / Output Panel 

## Morphology Analysis Panel 

## Morphology Repair Panel 

## Soma Reconstruction Panel 

## Morphology Reconstruction Panel 

## Mesh Reconstruction Panel 

## About Panel 
