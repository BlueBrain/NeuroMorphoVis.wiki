## Table of Contents

1. [Installation](#installation)
2. [Input / Output](#input--output)
3. [Soma Reconstruction](#soma-reconstruction)
4. [Morphology Editing](#morphology-editing)
5. [Morphology Reconstruction](#morphology-reconstruction)
6. [Mesh Reconstruction](#mesh-reconstruction)
7. [General Questions](#general-questions)

## Installation 

#### How to install NeuroMorphoVis?
The download and installation instructions are available from this [page](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Installation). 


## Input / Output 

#### Is there a default output directory? 
By default, the output directory is set to your $HOME on Linux and macOSX and your current directory in Windows. Unless the user specify an exisiting output directory. 

## Soma Reconstruction 

#### Is the soma reconstructed with the MetaBall method accurate?
They are better approximations that spheres indeed. But they are less accurate than those reconstructed with the SoftBody method. 

## Morphology Editing

#### Can I use NeuroMorphoVis to reconstruct a skeleton from optical microscopy stack?
No. This feature is currently NOT supported. But you can edit or move samples that are badly reconstructed to repair the skeleton manually. 

## Morphology Reconstruction 

#### Does the resampling change the structure of the morphology?
This depends on the resampling method. Further details are explained [here](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Morphology-Reconstruction#resampling). 

#### What is the difference between plotting neurons using NeuroMorphoVis and matplotlib ?
_NeuroMorphoVis_ plots morphologies way faster than using matplotlib to reproduce the same figure. 

## Mesh Reconstruction 

#### What are the differences between the different mesh reconstruction techniques?
The different mesh reconstruction supported by _NeuroMorphoVis_ are explained in this [link](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Mesh-Reconstruction#reconstruction-methods).  

#### Can I reconstruct watertight mesh with NeuroMorphoVis?
By default, meshes reconstructed with _NeuroMorphoVis_ are not guaranteed to be watertight. Using the [MetaBalls mesh builder](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Mesh-Reconstruction#metaballs-meshing) will create a two-manifold mesh. But it is not guaranteed to have no self intersections. Further details are explained in this [link](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Mesh-Reconstruction). 

## General Questions

#### Where does the name NeuroMorphoVis come from?
_NeuroMorphoVis_ is short for **Neuro**nal **Morph**ology **Vis**ualization. 

#### Is NeuroMorphoVis free? 
Yes. _NeuroMorphoVis_ is available to download and use under the GNU General Public License (GPL, or “free software”). The code is open sourced with approval from the open sourcing committee and principal coordinators of the Blue Brain Project in December 2019. License is available [here](https://github.com/BlueBrain/NeuroMorphoVis/blob/master/LICENSE).

#### How can I report bugs?
Please refer to the [github issue tracker](https://github.com/BlueBrain/NeuroMorphoVis/issues?utf8=%E2%9C%93&q=) for fixed and open bugs. User can also report any bugs and request new features needed for their research. We are happy to provide direct [support](https://github.com/BlueBrain/NeuroMorphoVis/wiki#contact).

#### Can I request a specific feature needed for my research?
Yes. We would be happy to implement new features requested by the users.  

#### How to get the latest version of NeuroMorphoVis?
From the __About__ panel as explained [here](https://github.com/BlueBrain/NeuroMorphoVis/wiki/About#updating-neuromorhovis). 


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

