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

## Soma Reconstruction Method
 
This version of _NeuroMorphoVis_ has implemented three different methods to reconstruct three-dimensional somata profiles:

+ __Profile__: This method uses only the profile points that are reported in the morphology files to reconstruct the soma from an ico-sphere, whose radius is set to the mean soma radius. 
   
<p align="center">
  <img src="images/soma-complex.png" width=200>
</p>

+ __Arbors__: This method uses the starting points of each root arbor to deform an ico-sphere. This is the deafult reconstruction method.
 
<p align="center">
  <img src="images/soma-arbors.png" width=200>
</p>

+ __Complex__: This is a combined method of the two previous ones. The pulling occurs towards the profiles points and the starting points of each neurite connected to the soma.

<p align="center">
  <img src="images/soma-profile.png" width=200>
</p>

## Soft Body Parameters 

Soft body simulation is used in general for simulating soft deformable objects. It was designed primarily for adding secondary motion to animation, like jiggle for body parts of a moving character. It also works for simulating more general soft objects that bend, deform and react to forces like gravity and wind, or collide with other objects. The simulation works by combining existing animation on the object with forces acting on it. There are exterior forces like gravity or force fields and interior forces that hold the vertices together. This way you can simulate the shapes that an object would take on in reality if it had volume, was filled with something, and was acted on by real forces.
_NeuroMorphoVis_ uses soft body simulation to deform an initial ico-sphere into an object that can reflect or approximate a three-dimensional profile of the soma. Further details about soft body simulation can be found in this [link](https://docs.blender.org/manual/ja/dev/physics/soft_body/introduction.html#typical-scenarios-for-using-soft-bodies).

### Simulation Steps 

### Stiffness 

The __Stiffness__ slider controls the spring stiffness of the soft body object. A low value creates very weak springs (more flexible "attachment" to the goal), a high value creates a strong spring (a stiffer "attachment" to the goal). The animations below demonstrate how stiffness variations impact the progressive reconstruction of the soma and its final profile.

<center>

| 0.01            | 0.10      | 0.99      |
| :----: | :----: | :----: | 
| <img src="images/modules/soma/0.01.gif" width=200> |  <img src="images/modules/soma/0.10.gif" width=200> | <img src="images/modules/soma/0.99.gif" width=200> |

</center>


> __Note__ Acceptable range of stiffness is [__0.01__ and __0.99__].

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

<center>

| 0.25      | 0.50      | 0.90      | 
| :----: |:----: | :----: |  
| <img src="images/modules/soma/scale-0.25.gif" width=200> |  <img src="images/modules/soma/scale-0.50.gif" width=200> | <img src="images/modules/soma/scale-0.90.gif" width=200> |

</center>

This option can be set in the configuration file as follows:
```python
## Soma scale factor  
# Acceptable range (0.25 - 0.90), by default 0.25.
SOMA_RADIUS_SCALE_FACTOR=0.25
```

### Subdivisions 

This parameter control the number of vertices of the initial soft body object used in the simulation. It defines how many recursions are used to create the sphere. At level 1 the ico sphere is an icosahedron, a solid with 20 equilateral triangular faces. Each increase in the number of subdivisions splits each triangular face into four triangles. Further details about the ico-spheres can be found in this [link]
(https://docs.blender.org/manual/en/dev/modeling/meshes/primitives.html#icosphere).

<p align="center">
  <img src="images/soma-soft-body-subdivisions.png" width=300>
</p>


<center>

| 4      | 5      | 6      | 
| :----: |:----: | :----: |  
| <img src="images/modules/soma/subdivision-4.gif" width=200> |  <img src="images/modules/soma/subdivision-5.gif" width=200> | <img src="images/modules/soma/subdivision-6.gif" width=200> |

</center>

<center>

| 4      | 5      | 6      | 
| :----: |:----: | :----: |  
| <img src="images/modules/soma/subdivision-4.jpeg" width=200> |  <img src="images/modules/soma/subdivision-5.jpeg" width=200> | <img src="images/modules/soma/subdivision-6.jpeg" width=200> |

</center>

This option can be set in the configuration file as follows:
```python
## Soma scale factor  
# Acceptable range (0.25 - 0.90), by default 0.25.
SOMA_RADIUS_SCALE_FACTOR=0.25
```

<center>
    <style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;border-color:black;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;border-color:black;}
.tg .tg-fpkb{border-color:#fe996b;text-align:left;vertical-align:top}
</style>
<table class="tg">
        <tr>
            <td><center>4</td> 
			<td><center>5</td>
			<td><center>6</td>
        </tr>
		<tr>
            <td><center><img src="images/modules/soma/subdivision-4.gif" width=200></td>
			<td><center><img src="images/modules/soma/subdivision-5.gif" width=200></td>
			<td><center><img src="images/modules/soma/subdivision-6.gif" width=200></td>
        </tr>
		<tr>
            <td><center><img src="images/modules/soma/subdivision-4.jpeg" width=200></td>
			<td><center><img src="images/modules/soma/subdivision-5.jpeg" width=200></td>
			<td><center><img src="images/modules/soma/subdivision-6.jpeg" width=200></td>
        </tr>
    </table>
</center>

#### Notes 

+ Subdividing an icosphere raises the vertex count very quickly even with few iterations (10 times creates 5,242,880 triangles), Adding such a dense mesh is a sure way to cause the program to crash. Therefore, we have limited the range of the __Subdividions__ from 3 to 7. 

### Irregular Subdivision 

If this parameter is set (or checked), the extrusions of the soft body object towards the neurites will be more smooth. It is recommended to use the irregular subdivisions when the number of subdivisions defined previously is less than 5, otherwise the reconstruction time of the soma mesh might not be convenient.   
 
<p align="center">
  <img src="images/soma-irregular-subdivisions.png" width=300>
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
## Close up view dimensions (in microns)
# Acceptable range [20 - 100] microns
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

## References 

1. __Abdellah, Marwan, et al.__ "NeuroMorphoVis: a collaborative framework for analysis and visualization of neuronal morphology skeletons reconstructed from microscopy stacks." Bioinformatics 34.13 (2018): i574-i582.

2. __Abdellah, Marwan, et al.__ "Reconstruction and visualization of large-scale volumetric models of neocortical circuits for physically-plausible in silico optical studies." BMC bioinformatics 18.10 (2017): 402.

3. __Brito, Juan, et al.__ "Neuronize: a tool for building realistic neuronal cell morphologies." Frontiers in neuroanatomy 7 (2013): 15.

4. __Lasserre, Sebastien, et al.__ "A neuron membrane mesh representation for visualization of electrophysiological simulations." IEEE Transactions on Visualization and Computer Graphics 18.2 (2012): 214-227.