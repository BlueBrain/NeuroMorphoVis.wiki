# Synaptics Panel

This panel gives access to the __Synaptics__ toolbox. This toolbox is used either to visualize the synapses of an _individual neuron_ or to display, and highlight, the _shared synapses_ between a _pre- and post-synaptic pair_ in a digitally reconstructed circuit.

## Panel Description 
In several cases, neuroscientists are interested to visualize the distributions of the synapses on a specific neuron in a digitally reconstructed circuit. We therefore implemented a light synapses visualization utility in _NeuroMorphoVis_ to load (i) all the synapses of an individual neuron specified by its GID in the circuit and (ii) the shared synapses between a pre- and post-synaptic neurons. The loaded synapses can then color coded based according to the selected use case that matches the requirements of the user. After the reconstruction of the synaptics scene, the user can change colors, display/hide specific branches, for example the axons of the post-synaptic cell, change the size of the synapses, and finally render the scene to high resolution transparent images that can be used for their scientific publications.   

The current version of _NeuroMorphoVis_ supports the following use cases: 

1. Visualizing the _afferent synapses_
2. Visualizaing the _efferent synapses_ 
3. Visualizing the _afferent_ and _efferent synapses_
4. Visualizing the _excitatory synapses_ 
5. Visualizing the _inhibitory synapses_ 
6. Visualizing the _excitatory_ and _inhibitory synapses_ 
7. Visualizing the _shared synapses with a pre-synaptic neuron_
8. Visualizing the _shared synapses with a post-synaptic neuron_ 
9. Visualizing a _customized synapse list_

In the following part of this page, we provide detailed description of every use case. 

## Visualization Utilities

The panel has several visualization utilities that would make it easy for the end user to create customized renderings matching their requirements. For example, users can select to visualze the dendrites and axons with the synapses in the same rendering or hide a specific type of arbors. 

### Branches Radii 

Neurons are known to have large spatial extent and thin branches; axons are extremely thin and could reach sub-micron resolution. Therefore, we added a feature to allow the user to use a unifying radius for all the arbors.  

# Synaptics Use Cases 

## Visualizing Afferent Synapses (on the dendrites of the neuron)

Set the **Use Case** option to **Afferent Synapses**. 

## Visualizing Efferent Synapses (on the axons of the neuron)

The afferent synapses are displayed on the axons of the neuron. 

Set the **Use Case** option to **Efferent Synapses**.

## Visualizing Afferent and Efferent Synapses 

Set the **Use Case** option to **Afferent and Efferent Synapses**.

## Visualizing Excitatory Synapses 

Set the **Use Case** option to **Excitatory Synapses**.

## Visualizing Inhibitory Synapses 

Set the **Use Case** option to **Inhibitory Synapses**.

## Visualizing Excitatory and Inhibitory Synapses 

Set the **Use Case** option to **Excitatory and Inhibitory Synapses**.


## Visualizing Shared Synapses with a Pre-synaptic Neuron

Set the **Use Case** option to **Shared Synapses with a Pre-synaptic Neuron**.


## Visualizing Shared Synapses with a Post-synaptic Neuron

Set the **Use Case** option to **Shared Synapses with a Post-synaptic Neuron**.


## Visualizing A Customized Synapse List

Set the **Use Case** option to **Customized Synapse List**.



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
  <img src="images/logos/epfl-logo.png" width=200>
</p>
