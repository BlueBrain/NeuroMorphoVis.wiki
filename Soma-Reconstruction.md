# Soma Reconstruction Toolbox 

## Why this Toolbox?
Due to the fuzzy definition of the soma, the relevant information contained in generic morphology skeletons that describe the soma is usually insufficient to reconstruct a realistic representation of it. In those morphologies, the soma is merely represented by a centroid, a radius that approximates the average distance between this centroid and the initial segments of each neurite, and a projective profile that is traced along a two-dimensional plane. In certain studies, the soma is not modeled based on the reported data in the morphological skeleton, but rather represented by an implicit surface for convenience. Therefore, the reconstruction of even an approximation of the soma contour is quite challenging. Recent methods have been presented to provide a univocal definition of the somata, allowing automated characterization of neurons and accurate segmentation of three-dimensional somata profiles measured at multiple depths of fields during the tracing procedure.

The __Soma Reconstruction Toolbox__ is added to allow the generation of more accurate somata profiles relying on their two-dimensional contours and the starting locations of their neurites. We use two methods to build a three-dimensional profile of the soma. The first approach uses what is called __MetaBalls__ to build a simplified approximation of the actual profile. The other build a physically-plausible soma using __Soft Body objects__. The process simulates the progressive reconstruction of the soma using _Hooke’s law_ and _mass spring models_. The idea has been adapted from a recent study ([Brito et al., 2013](https://www.frontiersin.org/articles/10.3389/fnana.2013.00015/full)) and implemented in Blender using its physics engine ([Abdellah et al., 2017b](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-017-1788-4)). 

We extended the Blender-based implementation and integrated this module into _NeuroMorphoVis_ to provide a convenient tool to validate and compare the somata obtained by segmenting a microscopic stack with the ones extracted from three-dimensional contours.


## User Interface 
<p align="center">
  <img src="images/modules/panels/soma-panel.png" width=800>
</p>

<p align="center">
  <img src="images/modules/panels/soma-panel-open.png" width=400>
</p>

# Soma Reconstruction Methods
This module provides two methods for reconstruction somata profiles: __MetaBalls__ and __SoftBody__. 
 
## MetaBalls 
The _MetaBalls_ method is used to reconstruct a rough estimate of the soma shape in real-time.
This approach is extremely fast compared to the _SoftBody_ method and can be extremely useful for creating large scale circuits with thousands of neurons.

<p align="center">
	<img src="images/modules/soma/soma-meta-balls.png" width=400>
</p>

### MetaBalls Resolution 
<p align="center">
<img src="images/modules/soma/soma-meta-balls-0.125.png" width=200>
<img src="images/modules/soma/soma-meta-balls-0.25.png" width=200>
<img src="images/modules/soma/soma-meta-balls-0.5.png" width=200>
<img src="images/modules/soma/soma-meta-balls-0.75.png" width=200>
<img src="images/modules/soma/soma-meta-balls-1.0.png" width=200>
</p>

## SoftBody 
The _SoftBody_ method uses a physically-based approach to reconstruct an accurate shape of the soma using the 
physics engine in Blender. This method takes few seconds to build the soma, but it is much more accurate than that created using the _MetaBalls_ method. Note that this method does not preserve the final volume of the reconstructed soma shape. It only creates a highly realistic shape of the soma mainly for machine learning purposes.

<p align="center">
	<img src="images/modules/soma/soma-soft-body.png" width=400>
</p>

The _SoftBody_ reconstruction method can build somata meshes based on (i) the three-dimensional points of the starting samples of the arbors connected to it, (ii) the two-dimensional profile points reported in the soma file or (iii) a mixture of all the points. Moreover the simulation has four principal parameters including the soft body Stiffness, the number of steps used to perform the simulation, the subdivisions of the initial sphere and a user-defined scale factor to adjust the initial radius of the ico-sphere used to reconstruct the soma shape. These parameters are shown below.  

<p align="center">
	<img src="images/modules/soma/soma-soft-body-simulation-parameters.png" width=400>
</p>

# Configuration File 


```python
# Reconstruct soma mesh only, 'yes/no'
RECONSTRUCT_SOMA_MESH=no

# Soma stiffness, range (0.01 - 0.99), default 0.25.
SOMA_STIFFNESS=0.05

# Soma subdivision level, convenient range (3-7), default 4.
SOMA_SUBDIVISION_LEVEL=5

# The steps used for the soft body simulation, range (50-200), default 100.
SOMA_SIMULATION_STEPS

# Export soma .PLY mesh, 'yes/no'
EXPORT_SOMA_MESH_PLY=no

# Save soma .OBJ mesh, 'yes/no'
EXPORT_SOMA_MESH_OBJ=no

# Save soma .STL mesh, 'yes/no'
EXPORT_SOMA_MESH_STL=no

# Save soma .BLEND mesh, 'yes/no'
EXPORT_SOMA_MESH_BLEND=no

# Soma RGB color in the form of 'R_G_B'
SOMA_COLOR=0.0_0.0_0.0

# Shader, refer to the documentation to see all the shading modes and some examples 
SHADER=flat

# Render a static frame of the final reconstructed soma mesh only, 'yes/no'
RENDER_SOMA_MESH=no

# Render a sequence of frames reflecting the progressive reconstruction of the soma mesh, 'yes/no' 
RENDER_SOMA_MESH_PROGRESSIVE=no

# Render a 360 sequence of the final reconstructed soma mesh, 'yes/no'
RENDER_SOMA_MESH_360=no

# Frame resolution, only used if RENDER_TO_SCALE is set to no 
FULL_VIEW_FRAME_RESOLUTION=4000

# Close up view dimensions (in microns)
CLOSE_UP_VIEW_DIMENSIONS=15

# Camera view
# Use ['front'] for the front view
# Use ['side'] for the side view
# Use ['top'] for the top view
# Use ['all]' for rendering all the views.
CAMERA_VIEW=front
```

# Rendering Soma

Rendering the soma mesh requires some work to setup the lighting and camera and locate them properly in the scene. _NeuroMorphoVis_ automates the process with a single click.

Users can set the following option in the configuration file to render a still image of the reconstructed soma
```python
# Render a static frame of the final reconstructed soma mesh only.
# Use ['yes' or 'no'], by default 'no'.
RENDER_SOMA_MESH=yes
```

## Rendering Options

### Frame Resolution 

This parameter defines the resolution of the rendered image of the soma mesh. This image have the same resolution in width and height and that's why the __Frame Resolution__ slider has only a single value.  

This option can be set in the configuration file as follows:
```python
# The resolution of close up images or somata images.
CLOSE_UP_FRAME_RESOLUTION=1024
```

### View Dimensions 

Normally, the extent of the reconstructed soma mesh cannot exceed 20-30 microns. However, users can control the dimensions of the view in case a close up on a given part of the soma mesh is wanted. 

 This option can be set in the configuration file as follows:
```python
# Close up view dimensions (in microns)
# 	Acceptable range [20 - 100] microns
CLOSE_UP_VIEW_DIMENSIONS=25
```

## Rendering Still Image

After setting all the rendering parameters, users can render a still image of the reconstructed soma using any of the following buttons:

+ __Front__
This button renders the front view of the soma.

+ __Side__
This button render the side view of the soma.

+ __Top__ 
This button renders the top view of the soma.

This option can be set in the configuration file as follows:
```python
## Camera view
# Use [front] to render the front view (default).
# Use [side] to render the side view.
# Use [top] to render the top view. 
# Use [all] to render all the views. 
CAMERA_VIEW=front
```

## Rendering Animations 

Users can also render animated sequences of the reconstructed soma mesh and analyze it from all the views. _NeuroMorphoVis_ supports two types of animations: __360__ and __progressive__ sequences. 

### 360 Sequences

The users can render a __360__ sequence of the reconstructed soma mesh to verify its structure from all the views. This animation is created by clicking on the __360__ button shown above. The sequence (a set of frames ordered from 00000.png to 00360.png) will be generated in a directory with the same name of the morphology in the __sequences__ folder under the __Output Directory__ that must be set in the __Input / Output__ panel. For example, if the morphology file name is ```C031097B-I4.CNG.swc``` or ```C031097B-I4.CNG.h5```, then the output directory will be named ```C031097B-I4.CNG_soma_mesh_360```. After compositing the frames, this 360 movie is created. 

This option can be set in the configuration file as follows:
```python
# Render a 360 sequence of the reconstructed soma mesh, by default 'no'. 
RENDER_SOMA_MESH_360=yes
```


### Progressive Reconstruction Sequences

If the __Soft Body__ technique is used to build the soma, users can render the progressive reconstruction of the soma mesh to analyze the deformation and extrusion processes that occur to an initial ico sphere to yield the reconstructed soma mesh. This animation is created by clicking on the __Progressive__ button shown above. The sequence (a set of frames ordered from 00000.png to 00100.png) will be generated in a directory with the same name of the morphology in the __sequences__ folder under the __Output Directory__ that must be set in the __Input / Output__ panel. For example, if the morphology file name is ```C031097B-I4.CNG.swc``` or ```C031097B-I4.CNG.h5```, then the output directory will be named ```C031097B-I4.CNG_soma_mesh_progressive```. After compositing the frames, this progressive reconstruction movie is created.

This option can be set in the configuration file as follows:
```python
# Render a sequence showing progressive soma reconstruction, by default 'no'.
RENDER_SOMA_MESH_PROGRESSIVE=no
```

> __Note__ This option is only valid if the ```SOMA_RECONSTRUCTION_METHOD = soft-body```, otherwise it will be ignored.   

# Exporting a Soma Mesh

Finally, the users can export the reconstructed surface mesh of the soma. The users can exploit the native support of Blender to export meshes into different file formats. But since we assumed that end users might not have any Blender experience, we have addedd four buttons to export the reconstructed soma meshes into the following common file formats:

+ __Wavefront (.obj)__ 
The OBJ file format is a simple data-format that represents 3D geometry alone — namely, the position of each vertex, the UV position of each texture coordinate vertex, vertex normals, and the faces that make each polygon defined as a list of vertices, and texture vertices. Further details about this file format can be found [here](https://en.wikipedia.org/wiki/PLY_(file_format)).

+ __Stanford (.ply)__ 
PLY is a file format known as the Polygon File Format or the Stanford Triangle Format. It was principally designed to store three-dimensional data from 3D scanners. The data storage format supports a relatively simple description of a single object as a list of nominally flat polygons. A variety of properties can be stored, including: color and transparency, surface normals, texture coordinates and data confidence values. The format permits one to have different properties for the front and back of a polygon.
Further details about this file format can be found [here](https://en.wikipedia.org/wiki/STL_(file_format)). 

+ __Stereolithography CAD (.stl)__ 
The STL file describes a raw, unstructured triangulated surface by the unit normal and vertices (ordered by the right-hand rule) of the triangles using a three-dimensional Cartesian coordinate system. Further details about this file format can be found [here](https://en.wikipedia.org/wiki/STL_(file_format)). 

+ __Blender Format (.blend)__ 
The exported file can be opened _only_ in Blender and can be used for rendereing purposes. 

### Notes

+ If the __Output Directory__ is not set, the user will get the following error: __Output Directory is not set, update it in the Input / Output Data panel__.

+ If the __Output Directory__ is not valid (wrong directory), the user will get the following error: __Output Directory is not valid, update it in the Input / Output Data panel__. 


## References 

1. __Abdellah, Marwan, et al.__ "NeuroMorphoVis: a collaborative framework for analysis and visualization of neuronal morphology skeletons reconstructed from microscopy stacks." Bioinformatics 34.13 (2018): i574-i582.

2. __Abdellah, Marwan, et al.__ "Reconstruction and visualization of large-scale volumetric models of neocortical circuits for physically-plausible in silico optical studies." BMC bioinformatics 18.10 (2017): 402.

3. __Brito, Juan, et al.__ "Neuronize: a tool for building realistic neuronal cell morphologies." Frontiers in neuroanatomy 7 (2013): 15.

4. __Lasserre, Sebastien, et al.__ "A neuron membrane mesh representation for visualization of electrophysiological simulations." IEEE Transactions on Visualization and Computer Graphics 18.2 (2012): 214-227.