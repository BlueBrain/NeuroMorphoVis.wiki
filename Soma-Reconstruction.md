## Table of Contents 

- [Soma Reconstruction Toolbox](#soma-reconstruction-toolbox)
  * [Why this Toolbox?](#why-this-toolbox-)
  * [User Interface](#user-interface)
  * [Opening the Soma Toolbox](#opening-the-soma-toolbox)
- [Soma Reconstruction Methods](#soma-reconstruction-methods)
  * [MetaBalls](#metaballs)
    + [MetaBalls Resolution](#metaballs-resolution)
  * [SoftBody](#softbody)
  * [Profile](#profile)
  * [Soft Body Parameters](#soft-body-parameters)
    + [Simulation Steps](#simulation-steps)
    + [Stiffness](#stiffness)
      - [Other Notes](#other-notes)
    + [Radius Scale Factor](#radius-scale-factor)
    + [Subdivisions](#subdivisions)
    + [Irregular Subdivision](#irregular-subdivision)
  * [Let's Reconstruct a Soma Mesh](#let-s-reconstruct-a-soma-mesh)
- [Rendering Soma](#rendering-soma)
  * [Rendering Options](#rendering-options)
    + [Frame Resolution](#frame-resolution)
    + [View Dimensions](#view-dimensions)
  * [Rendering Still Image](#rendering-still-image)
  * [Rendering Animations](#rendering-animations)
    + [360 Sequences](#360-sequences)
    + [Progressive Reconstruction Sequences](#progressive-reconstruction-sequences)
- [Exporting a Soma Mesh](#exporting-a-soma-mesh)
- [References](#references)


# Soma Reconstruction Toolbox 

## Why this Toolbox?
Due to the fuzzy definition of the soma, the relevant information contained in generic morphology skeletons that describe the soma is usually insufficient to reconstruct a realistic representation of it ([Luengo-Sanchez et al., 2015](https://www.frontiersin.org/articles/10.3389/fnana.2015.00137/full)). 
The soma is merely represented by a centroid, a radius (that approximates the average distance between this centroid and the initial segments of each neurite) and a projective profile that is traced on a two-dimensional plane. 
In certain studies, the soma is not modeled based on the reported data in the morphological skeleton, but rather represented by an implicit surface for convenience. Therefore, the reconstruction of even an approximation of the soma contour is quite challenging. Recent methods have been presented to provide a univocal definition of the somata, allowing automated characterization of neurons and accurate segmentation of three-dimensional somata profiles measured at multiple depths of fields during the tracing procedure.

The __Soma Reconstruction Toolbox__ is added to allow the generation of more accurate somata profiles relying on their two-dimensional contours and the starting locations of their neurites. We use two methods to build three-dimensional profiles of the soma. The first approach uses what is called __MetaBalls__ to build a rough approximation of the actual profile. The other method builds a more plausible soma profile using __Soft Body objects__. The process simulates the progressive reconstruction of the soma using _Hooke’s law_ and _mass spring models_. The idea has been adapted from a recent study ([Brito et al., 2013](https://www.frontiersin.org/articles/10.3389/fnana.2013.00015/full)) and implemented in Blender using its physics engine ([Abdellah et al., 2017b](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-017-1788-4)). 

We therefore integrated this module into _NeuroMorphoVis_ to provide a convenient tool to validate and compare the somata obtained by segmenting a microscopic stack with the ones extracted from three-dimensional contours.

## User Interface 
 
<p align="center">
  <img src="images/modules/panels/soma-panel.png" width=800>
</p>

## Opening the Soma Toolbox

<p align="center">
  <img src="images/modules/panels/all-tabs-closed.png" width=400>
</p>

When you toggle (or click on) the __Soma Toolbox__ tab highlighted above, the following panel, or a similar one depending on the version of _NeuroMorphoVis_, will appear.

<p align="center">
  <img src="images/modules/panels/soma-panel-open.png" width=400>
</p>

In the following sections, we describe all the different parameters of each method.

# Soma Reconstruction Methods
This toolbox provides two methods for reconstructing somata profiles: 
+ __MetaBalls__ 
+ __SoftBody__
 
## MetaBalls 
The __MetaBalls__ method is used to reconstruct a rough estimate of the soma shape in real-time. This approoximation is evidently better than a symbolic representation with a sphere.
The approach is extremely fast compared to the __SoftBody__ method and can be extremely useful for visualizing large circuits with thousands of neurons.

<p align="center">
	<img src="images/modules/soma/meta-ball-0.1.jpeg" width=300><br />
	<figcaption><center>A three-dimensional profile of a soma reconstructed with the MetaBalls method.</figcaption>
</p>

This option can be set in the configuration file as follows:
```python
## Soma reconstruction method
SOMA_RECONSTRUCTION_METHOD=meta-balls
```

### MetaBalls Resolution 

The resolution of the meta ball object defines the quality of the reconstructed soma mesh. The less this value is the better the final mesh. Acceptable range for this parameters is 0.05 - 2.0, however using lower values than 0.2 reconstructs the soma in several seconds. 

The following images show a comparison between three somata reconstructed with 0.1, 0.5 and 0.9 resolutions.

<center>

| 0.1            | 0.5     | 0.9      |
| :----: | :----: | :----: | 
| <img src="images/modules/soma/meta-ball-0.1.jpeg" width=250> |  <img src="images/modules/soma/meta-ball-0.5.jpeg" width=250> | <img src="images/modules/soma/meta-ball-0.9.jpeg" width=250> |

</center>

> __Range__: 0.05 - 2.0

> __Default Value__: 0.2

This option can be adjusted in the configuration file as follows:
```python
## MetaBall resolution 
# Acceptable range (0.05 - 2.0), by default 0.2.
SOMA_META_BALL_RESOLUTION=0.2
```

## SoftBody 
The __SoftBody__ method uses a physically-based approach to reconstruct an accurate shape of the soma using the 
physics engine in Blender. This method takes few seconds to build the soma, but it is more accurate than the __MetaBalls__ method. Note that this method does not preserve the final volume of the reconstructed soma shape. It only creates a highly realistic shape of the soma mainly for machine learning purposes.

<p align="center">
	<img src="images/modules/soma/soma-soft-body.jpeg" width=300><br />
	<figcaption><center>A three-dimensional profile of a soma reconstructed with the SoftBody method.</figcaption>
</p>

This option can be set in the configuration file as follows:
```python
## Soma reconstruction method
SOMA_RECONSTRUCTION_METHOD=soft-body
```

The __SoftBody__ reconstruction method can build somata meshes based on (i) the three-dimensional points of the starting samples of the arbors connected to it, (ii) the two-dimensional profile points reported in the soma file or (iii) a mixture of all the points. Moreover the simulation has four principal parameters including the soft body Stiffness, the number of steps used to perform the simulation, the subdivisions of the initial sphere and a user-defined scale factor to adjust the initial radius of the ico-sphere used to reconstruct the soma shape. These parameters are shown below.  

<p align="center">
	<img src="images/modules/soma/soma-soft-body-simulation-parameters.png" width=400>
</p>

## Profile
 
This version of _NeuroMorphoVis_ has implemented three different methods to reconstruct three-dimensional somata profiles:

+ __2D Profile__: This method uses only the profile points that are reported in the morphology files to reconstruct the soma from an ico-sphere, whose radius is set to the mean soma radius. 
   
<p align="center">
  <img src="images/modules/soma/profile-2d.jpeg" width=300>
</p>

+ __3D Profile__: This method uses the starting points of each root arbor to deform an ico-sphere. This is the deafult reconstruction method.
 
<p align="center">
  <img src="images/modules/soma/profile-3d.jpeg" width=300>
</p>

+ __Mixed__: This is a combined method of the two previous ones. The pulling occurs towards the profiles points and the starting points of each neurite connected to the soma.

<p align="center">
  <img src="images/modules/soma/profile-mixed.jpeg" width=300>
</p>

This option can be adjusted in the configuration file as follows:
```sh
## Softbody profile
# Use '3d', '2d' or 'mixed', by default '3d'. 
SOMA_SOFT_BODY_PROFILE=3d
```

## Soft Body Parameters 

Soft body simulation is used in general for simulating soft deformable objects. It was designed primarily for adding secondary motion to animation, like jiggle for body parts of a moving character. It also works for simulating more general soft objects that bend, deform and react to forces like gravity and wind, or collide with other objects. The simulation works by combining existing animation on the object with forces acting on it. There are exterior forces like gravity or force fields and interior forces that hold the vertices together. This way you can simulate the shapes that an object would take on in reality if it had volume, was filled with something, and was acted on by real forces.
_NeuroMorphoVis_ uses soft body simulation to deform an initial ico-sphere into an object that can reflect or approximate a three-dimensional profile of the soma. Further details about soft body simulation can be found in this [link](https://docs.blender.org/manual/ja/dev/physics/soft_body/introduction.html#typical-scenarios-for-using-soft-bodies).

### Simulation Steps 

The number of __Simulation Steps__ required to generate the final mesh. More steps are better to converge as shown in the following comparison. Acceptable range is 50 - 200 and the default value is 100 steps.

<center>

| 50            | 100     | 200      |
| :----: | :----: | :----: | 
| <img src="images/modules/soma/steps-50.jpeg" width=250> |  <img src="images/modules/soma/steps-100.jpeg" width=250> | <img src="images/modules/soma/steps-200.jpeg" width=250> |

</center>

> __Range__: 50 - 200

> __Default Value__: 100

This option can be adjusted in the configuration file as follows:
```python
## Softbody number of simulation steps
# Acceptable range 50 - 200, 100 by default. 
SOMA_SOFT_BODY_STEPS=100
```

### Stiffness 

The __Stiffness__ slider controls the spring stiffness of the soft body object. A low value creates very weak springs (more flexible "attachment" to the goal), a high value creates a strong spring (a stiffer "attachment" to the goal). The animations below demonstrate how stiffness variations impact the progressive reconstruction of the soma and its final profile.

<center>

| 0.01            | 0.10      | 0.99      |
| :----: | :----: | :----: | 
| <img src="images/modules/soma/0.01.gif" width=250> |  <img src="images/modules/soma/0.10.gif" width=250> | <img src="images/modules/soma/0.99.gif" width=250> |

</center>

> __Range__: 0.01 - 0.99

> __Default Value__: 0.1

This option can be set in the configuration file as follows:
```python
## Soma stiffness 
# Acceptable range (0.01 - 0.99), by default 0.10.
SOMA_STIFFNESS=0.10
```

#### Other Notes 
+ We have gone through many trial and error iterations to test some other parameters of the soft body object to yield a plausible shape. However, the user does not have control to any of them. These values are as follows:

	+ __Garvity__ 0.0
	+ __Goal Max__ 0.1
	+ __Goal Min__ 0.7
	+ __Goal Default__ 0.5
 
+ Soft bodies work especially well if the objects have an even vertex distribution. You need enough vertices for good collisions. You change the deformation (via the __Stiffness__ slider) if you add more vertices in a certain region.

### Radius Scale Factor 

The initial ico-sphere used to reconstruct the final soma profile can be scaled before the pulling action is applied to it during the simulation. This scaling will impact the final profile shape as shown in the following comparison where 0.25, 0.50 and 0.9 scale factors are used. The __Radius Scale Factor__ parameter is used to apply this scale from the GUI. 

<center>

| 0.25      | 0.50      | 0.90      | 
| :----: |:----: | :----: |  
| <img src="images/modules/soma/scale-0.25.gif" width=250> |  <img src="images/modules/soma/scale-0.50.gif" width=250> | <img src="images/modules/soma/scale-0.90.gif" width=250> |

</center>

> __Range__: 0.25 - 0.9

> __Default Value__: 0.25

This option can be set in the configuration file as follows:
```python
## Soma scale factor  
# Acceptable range (0.25 - 0.90), by default 0.25.
SOMA_RADIUS_SCALE_FACTOR=0.25
```

### Subdivisions 

This parameter control the number of vertices of the initial soft body object used in the simulation. It defines how many recursions are used to create the sphere. At level 1 the ico sphere is an icosahedron, a solid with 20 equilateral triangular faces. Each increase in the number of subdivisions splits each triangular face into four triangles. Further details about the ico-spheres can be found in this [link](https://docs.blender.org/manual/en/dev/modeling/meshes/primitives.html#icosphere).

<center>

| 4      | 5      | 6      | 
| :----: |:----: | :----: |  
| <img src="images/modules/soma/subdivision-4.gif" width=250> |  <img src="images/modules/soma/subdivision-5.gif" width=250> | <img src="images/modules/soma/subdivision-6.gif" width=250> |

</center>

Subdividing an icosphere raises the vertex count very quickly even with few iterations (10 times creates 5,242,880 triangles), Adding such a dense mesh is a sure way to cause the program to crash. Therefore, we have limited the range of the __Subdividions__ from 3 to 7. The following comparison shows how the number of triangles of the mesh is increasing by increasing the subdivision value from 4 to 6.

<center>

| 4      | 5      | 6      | 
| :----: |:----: | :----: |  
| <img src="images/modules/soma/subdivision-4.jpeg" width=250> |  <img src="images/modules/soma/subdivision-5.jpeg" width=250> | <img src="images/modules/soma/subdivision-6.jpeg" width=250> |

</center>

> __Range__: 3 - 7

> __Default Value__: 5

This option can be set in the configuration file as follows:
```python
## Soma subdivision level
# Acceptable range (3-7), by default 5.
SOMA_SUBDIVISION_LEVEL=5
```
 
### Irregular Subdivision 

If this parameter is set (or checked), the extrusions of the soft body object towards the neurites will be more smooth. It is recommended to use the irregular subdivisions when the number of subdivisions defined previously is less than 5, otherwise the reconstruction time of the soma mesh might not be convenient.   
 
This option can be set in the configuration file as follows:
```python
## Soma subdivision level
# Acceptable range (3-7), by default 4.
SOMA_SUBDIVISION_LEVEL=5
```

> __Note__ This option is not available from version 1.4.

## Let's Reconstruct a Soma Mesh
Once the soma parameters are set as shown previously, users can reconstruct the soma mesh from the GUI by clicking on the __Reconstruct Soma__ button shown below. If the __SoftBody__ method is selected, the progress of the reconstruction will appear in the __Physics Simulation Progress__ bar.

<p align="center">
  <img src="images/modules/soma/reconstruct.png" width=400>
</p>

Note that if any of these parameters are changed later, the user must re-click on this button to apply the changes. 

# Rendering Soma

Rendering the soma mesh requires some work to setup the lighting and camera and locate them properly in the scene. _NeuroMorphoVis_ automates the process with a single click in the GUI.

Users must set the following option in the configuration file to render a still image of the reconstructed soma:
```python
## Render a static frame of the final reconstructed soma mesh only.
# Use ['yes' or 'no'], by default 'no'.
RENDER_SOMA_MESH=yes
```

## Rendering Options

### Frame Resolution 

This parameter defines the resolution of the rendered image of the soma mesh. This image have the same resolution in width and height and that's why the __Frame Resolution__ slider has only a single value.  

> __Range__: 512 - 10240

> __Default Value__: 1024

This option can be set in the configuration file as follows:
```python
# The resolution of close up images or somata images.
CLOSE_UP_FRAME_RESOLUTION=1024
```

### View Dimensions 

Normally, the extent of the reconstructed soma mesh cannot exceed 20-30 microns. However, users can control the dimensions of the view in case a close up on a given part of the soma mesh is wanted. 

> __Range__: 20 - 100

> __Default Value__: 20

 This option can be set in the configuration file as follows:
```python
## Close up view dimensions (in microns)
# Acceptable range [20 - 100] microns
CLOSE_UP_VIEW_DIMENSIONS=25
```

## Rendering Still Image

After setting all the rendering parameters, users can render a still image of the reconstructed soma using any of the following buttons:

+ __Front__
This button renders the front view of the soma.

<p align="center">
  <img src="images/modules/soma/front.jpeg" width=300>
</p>

+ __Side__
This button render the side view of the soma.

<p align="center">
  <img src="images/modules/soma/side.jpeg" width=300>
</p>

+ __Top__ 
This button renders the top view of the soma.

<p align="center">
  <img src="images/modules/soma/top.jpeg" width=300>
</p>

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

<p align="center">
<img src="images/modules/soma/360.gif" width=300>
</p>

This option can be set in the configuration file as follows:
```python
# Render a 360 sequence of the reconstructed soma mesh, by default 'no'. 
RENDER_SOMA_MESH_360=yes
```

### Progressive Reconstruction Sequences

If the __Soft Body__ technique is used to build the soma, users can render the progressive reconstruction of the soma mesh to analyze the deformation and extrusion processes that occur to an initial ico sphere to yield the reconstructed soma mesh. This animation is created by clicking on the __Progressive__ button shown above. The sequence (a set of frames ordered from 00000.png to 00100.png) will be generated in a directory with the same name of the morphology in the __sequences__ folder under the __Output Directory__ that must be set in the __Input / Output__ panel. For example, if the morphology file name is ```C031097B-I4.CNG.swc``` or ```C031097B-I4.CNG.h5```, then the output directory will be named ```C031097B-I4.CNG_soma_mesh_progressive```. After compositing the frames, this progressive reconstruction movie is created.

<p align="center">
<img src="images/modules/soma/0.10.gif" width=300>
</p>

This option can be set in the configuration file as follows:
```python
# Render a sequence showing progressive soma reconstruction, by default 'no'.
RENDER_SOMA_MESH_PROGRESSIVE=yes
```

> __Note__ This option is only valid if the ```SOMA_RECONSTRUCTION_METHOD=soft-body```, otherwise it will be ignored.   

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

This export options can be set in the configuration file as follows:
```python
# Export soma .PLY mesh, by default 'no'.
EXPORT_SOMA_MESH_PLY=yes

# Save soma .OBJ mesh, by default 'no'.
EXPORT_SOMA_MESH_OBJ=yes

# Save soma .STL mesh, by default 'no'.
EXPORT_SOMA_MESH_STL=yes

# Save soma .BLEND mesh, by default 'no'.
EXPORT_SOMA_MESH_BLEND=yes
```

# References 

1. __Luengo-Sanchez, S., et al.__ A univocal definition of the neuronal soma morphology using Gaussian mixture models. Frontiers in neuroanatomy, 9, 137, (2015).

2. __Abdellah, Marwan, et al.__ "NeuroMorphoVis: a collaborative framework for analysis and visualization of neuronal morphology skeletons reconstructed from microscopy stacks." Bioinformatics 34.13 (2018): i574-i582.

3. __Abdellah, Marwan, et al.__ "Reconstruction and visualization of large-scale volumetric models of neocortical circuits for physically-plausible in silico optical studies." BMC bioinformatics 18.10 (2017): 402.

4. __Brito, Juan, et al.__ "Neuronize: a tool for building realistic neuronal cell morphologies." Frontiers in neuroanatomy 7 (2013): 15.

4. __Lasserre, Sebastien, et al.__ "A neuron membrane mesh representation for visualization of electrophysiological simulations." IEEE Transactions on Visualization and Computer Graphics 18.2 (2012): 214-227.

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

