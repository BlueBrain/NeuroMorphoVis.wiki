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

This use case allows the user to visualize the afferent synapses on the dendrites of the loaded neuron as follows: 
1. Set the **Use Case** option to **Afferent Synapses**.
2. Select a color scheme to color the synapses. The following color schemes are available:  
    - **Unified Color**, in which all the afferent synapses will be colored with the same color. This color can be set from the _color_ parameter in the _Afferent Synapses_ option. 
    - **Pre-synaptic Morphological Type**, in which the synapses will be color-coded based on the morphological type of the pre-synaptic neuron. It has to be noted that all the morphological types (mtypes) existing in the circuit will be retrieved upon loading the circuit given by the user in the **Circuit File** parameter in the Input / Outout Panel. 
    - **Pre-synaptic Electrical Type**, in which the synapses will be color-coded based on the electrical type of the pre-synaptic neuron. It has to be noted that all the electrical types (etypes) existing in the circuit will be retrieved upon loading the circuit given by the user in the **Circuit File** parameter in the Input / Outout Panel. 
3. Set the radius of the synapse in the **Synapse Radius** parameter. A convenient value can be between 1.5 - 4. If the spatial extent of the neuron is extremely large, the synapses might not appear in the final rendering, therefore, we recommend using a value of 5 microns to make it easy to see the distribution of the synapses in the scene, and also to make it visually appealing. 
4. Users can select to visualize a random subset of all the synapses for convenience. This subset is randomly selected based on the value of the **Synapses Percentage** parameter. 
5. Users can select to display the morphology of the neuron along with the synapses or to hide it, and even select the type of arbors that can be displayed. Particulary when the users are interested to visualize the afferent synapses, axons have might not be useful to include in the rendering. Therefore, we added the option to display the dendrites and axons of the neurons by checking or unchecking the **Dendrites** and **Axons** checkboxes.
6. The colors of the arbors can also be updated from the corresponding color fields.
7. Users can also select to display the arbors of the neuron using a unified radius or to use the actual radii from the loaded morphology by checking the **Unify Branches Radii** option. The unified value can be set by the **Neuron Radius** parameter.
8. The user can then select the most convenient shader that would fit the requested rendering type. We recommend using the **Flat** shader. 
9. After adjusting all the parameters, the scene is reconstructed by clikcing on the **Reconstruct Synaptics** button.   
10. After the reconstruction, the synapse count (number of afferent synapses) will be displayed next to the color field.        

## Visualizing Efferent Synapses (on the axons of the neuron)

This use case allows the user to visualize the efferent synapses on the axon of the loaded neuron as follows: 
1. Set the **Use Case** option to **Efferent Synapses**.
2. Select a color scheme to color the synapses. The following color schemes are available:  
    - **Unified Color**, in which all the efferent synapses will be colored with the same color. This color can be set from the _color_ parameter in the _Afferent Synapses_ option. 
    - **Post-synaptic Morphological Type**, in which the synapses will be color-coded based on the morphological type of the post-synaptic neuron. It has to be noted that all the morphological types (mtypes) existing in the circuit will be retrieved upon loading the circuit given by the user in the **Circuit File** parameter in the Input / Outout Panel. 
    - **Post-synaptic Electrical Type**, in which the synapses will be color-coded based on the electrical type of the post-synaptic neuron. It has to be noted that all the electrical types (etypes) existing in the circuit will be retrieved upon loading the circuit given by the user in the **Circuit File** parameter in the Input / Outout Panel. 
3. Set the radius of the synapse in the **Synapse Radius** parameter. A convenient value can be between 1.5 - 4. If the spatial extent of the neuron is extremely large, the synapses might not appear in the final rendering, therefore, we recommend using a value of 5 microns to make it easy to see the distribution of the synapses in the scene, and also to make it visually appealing. 
4. Users can select to visualize a random subset of all the synapses for convenience. This subset is randomly selected based on the value of the **Synapses Percentage** parameter. 
5. Users can select to display the morphology of the neuron along with the synapses or to hide it, and even select the type of arbors that can be displayed. Efferent synapses will be displayed on the axon, so the user has the freedom to visualize the dendrites as well or not. Therefore, we added the option to display the dendrites and axons of the neurons by checking or unchecking the **Dendrites** and **Axons** checkboxes.
6. The colors of the arbors can also be updated from the corresponding color fields.
7. Users can also select to display the arbors of the neuron using a unified radius or to use the actual radii from the loaded morphology by checking the **Unify Branches Radii** option. The unified value can be set by the **Neuron Radius** parameter.
8. The user can then select the most convenient shader that would fit the requested rendering type. We recommend using the **Flat** shader, particularly if the arbors are displayed using their actual radii. 
9. After adjusting all the parameters, the scene is reconstructed by clikcing on the **Reconstruct Synaptics** button.   
10. After the reconstruction, the synapse count (number of efferent synapses) will be displayed next to the color field.    

## Visualizing Afferent and Efferent Synapses 

This use case (**Afferent and Efferent Synapses**) combines the two previous ones. It allows the user to visualize the two sets of synapses _afferent_ and _efferent_ in the same rendering and setting a specific color to every set, but it only supports the **Unified Color** scheme.

## Visualizing Excitatory Synapses 

This use case allows the user to visualize the distribution of the excitatory synapses on the loaded neuron as follows:  

1. Set the **Use Case** option to **Excitatory Synapses**. 
2. Set the radius of the synapse in the **Synapse Radius** parameter. A convenient value can be between 1.5 - 4. If the spatial extent of the neuron is extremely large, the synapses might not appear in the final rendering, therefore, we recommend using a value of 5 microns to make it easy to see the distribution of the synapses in the scene, and also to make it visually appealing. 
3. Users can select to visualize a random subset of all the synapses for convenience. This subset is randomly selected based on the value of the **Synapses Percentage** parameter. 
4. Users can select to display the morphology of the neuron along with the synapses or to hide it, and even select the type of arbors that can be displayed. Efferent synapses will be displayed on the axon, so the user has the freedom to visualize the dendrites as well or not. Therefore, we added the option to display the dendrites and axons of the neurons by checking or unchecking the **Dendrites** and **Axons** checkboxes.
5. The colors of the arbors can also be updated from the corresponding color fields.
6. Users can also select to display the arbors of the neuron using a unified radius or to use the actual radii from the loaded morphology by checking the **Unify Branches Radii** option. The unified value can be set by the **Neuron Radius** parameter.
7. The user can then select the most convenient shader that would fit the requested rendering type. We recommend using the **Flat** shader, particularly if the arbors are displayed using their actual radii. 
8. After adjusting all the parameters, the scene is reconstructed by clikcing on the **Reconstruct Synaptics** button.   
9. After the reconstruction, the synapse count (number of efferent synapses) will be displayed next to the color field. 

> Note: The default color of the excitatory synapses is **red**.

## Visualizing Inhibitory Synapses 

This use case allows the user to visualize the distribution of the excitatory synapses on the loaded neuron as follows:  

1. Set the **Use Case** option to **Inhibitory Synapses**. 
2. Set the radius of the synapse in the **Synapse Radius** parameter. A convenient value can be between 1.5 - 4. If the spatial extent of the neuron is extremely large, the synapses might not appear in the final rendering, therefore, we recommend using a value of 5 microns to make it easy to see the distribution of the synapses in the scene, and also to make it visually appealing. 
3. Users can select to visualize a random subset of all the synapses for convenience. This subset is randomly selected based on the value of the **Synapses Percentage** parameter. 
4. Users can select to display the morphology of the neuron along with the synapses or to hide it, and even select the type of arbors that can be displayed. Efferent synapses will be displayed on the axon, so the user has the freedom to visualize the dendrites as well or not. Therefore, we added the option to display the dendrites and axons of the neurons by checking or unchecking the **Dendrites** and **Axons** checkboxes.
5. The colors of the arbors can also be updated from the corresponding color fields.
6. Users can also select to display the arbors of the neuron using a unified radius or to use the actual radii from the loaded morphology by checking the **Unify Branches Radii** option. The unified value can be set by the **Neuron Radius** parameter.
7. The user can then select the most convenient shader that would fit the requested rendering type. We recommend using the **Flat** shader, particularly if the arbors are displayed using their actual radii. 
8. After adjusting all the parameters, the scene is reconstructed by clikcing on the **Reconstruct Synaptics** button.   
9. After the reconstruction, the synapse count (number of efferent synapses) will be displayed next to the color field. 

> Note: The default color of the excitatory synapses is **blue**.

## Visualizing Excitatory and Inhibitory Synapses 

This use case (**Excitatory and Inhibitory Synapses**) combines the two previous ones. It allows the user to visualize the two sets of synapses _excitatory_ and _inhibitory_ in the same rendering and setting a specific color to every set.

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

