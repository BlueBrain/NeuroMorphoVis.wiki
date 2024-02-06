# The OptimizationMesh Library 

## Introduction

The OptimizationMesh library -- or simply OMeh -- is an adaptive mesh optimization library used to optimize the topology and tessellation of surface meshes. It is capable of dealing with highly tessellated meshes to create a corresponding optimized models with less number of faces with high qualitative measures.   

OMesh is based on GAMer, or the Geometry-preserving Adaptive Mesher by Yu et al. 

## Installation 
OMesh is integrated as a subtree of the NeuroMorphoVis repository. The code is written in C++, but python bindings are created using pybind11. The code is available under the [deps/omesh](https://github.com/BlueBrain/NeuroMorphoVis/tree/master/deps/omesh) directory. 

To create a shared library containing the python binding, the same version of Python used to run Blender must be used to compile the OMesh code. To facilitate the installation, we added the [setup.sh](https://github.com/BlueBrain/NeuroMorphoVis/blob/master/deps/omesh/setup.sh) file, and the only parameter that should be adjusted to run the [setup.sh](https://github.com/BlueBrain/NeuroMorphoVis/blob/master/deps/omesh/setup.sh) file is the Python executable. This parameter is set in the ```PYTHON_EXECUTABLE``` field. 

Afterwards, we change the mode of the file to be executed by running the following command 

```chmod +x setup.sh```

Finally, we run the [setup.sh](https://github.com/BlueBrain/NeuroMorphoVis/blob/master/deps/omesh/setup.sh) file by running the following command

```./setup.sh```

The shared object library will be automatically installed in a common directory that can be read by NeuroMorphoVis directly without adjusting the Python paths of NeuroMorphoVis. 

## Missing Shared Library
If the shared library of OMesh is missing, then the optimization code will not executed within the Blender calling functions. 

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

