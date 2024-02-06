## Table of Contents 

- [Mesh Reconstruction Panel](#mesh-reconstruction-panel)
  * [Panel Description](#panel-description)
  * [User Interface](#user-interface)
- [Reconstruction Methods](#reconstruction-methods)
  * [Piecewise Watertight Meshing](#piecewise-watertight-meshing)
  * [Skinning-based Meshing](#skinning-based-meshing)
  * [Union Operator-based Meshing](#union-operator-based-meshing)
    + [Note](#note)
  * [MetaBalls Meshing](#metaballs-meshing)
  * [Voxelization-based Remeshing](#voxelization-based-remeshing)
- [Colors and Materials Options](#colors-and-materials-options)
- [Meshing Options](#meshing-options)
  * [Soma Reconstruction Method](#soma-reconstruction-method)
    + [MetaBalls](#metaballs)
    + [SoftBody](#softbody)
  * [Edges](#edges)
    + [Sharp](#sharp)
    + [Curvy](#curvy)
  * [Surface Roughness](#surface-roughness)
    + [Smooth](#smooth)
    + [Rough](#rough)
  * [Soma Connectivity to Arbors](#soma-connectivity-to-arbors)
    + [Connected](#connected)
    + [Disconnected](#disconnected)
  * [Skeleton Objectes Connectivity](#skeleton-objectes-connectivity)
    + [Connected](#connected-1)
    + [Disconnected](#disconnected-1)
  * [Tessellation](#tessellation)
- [Spines Options](#spines-options)
  * [Source](#source)
    + [Ignore](#ignore)
    + [Random](#random)
    + [Circuit](#circuit)
  * [Spines Quality](#spines-quality)
    + [High](#high)
    + [Low](#low)
- [Rendering Options](#rendering-options)
  * [Rendering View](#rendering-view)
    + [Wide Shot](#wide-shot)
    + [Mid Shot](#mid-shot)
    + [Close Up](#close-up)
  * [Rendering Resolution](#rendering-resolution)
    + [Fixed](#fixed)
    + [To Scale](#to-scale)
  * [Camera View](#camera-view)
  * [Rendering Animation](#rendering-animation)
  * [Mesh Export Options](#mesh-export-options)
  * [References](#references)
- [Navigation](#navigation)

# Mesh Reconstruction Panel
This panel gives access to the parameters of the __Meshing__ toolbox. This toolbox is used to reconstruct [polygonal mesh models](https://en.wikipedia.org/wiki/Polygon_mesh) - a collection of vertices, edges and faces that represent the shape of a polyhedral object in the three-dimensional space - that reflect the membrane surface of the neurons from their morphological skeletons.

## Panel Description 
When all the meshing parameters are set, a neuronal mesh can be reconstructed by clicking on the button __Reconstruct Mesh__. Once the mesh is reconstructed, it will appear in the principal three-dimensional view port of Blender. The mesh can be then rendered to image by clicking on the different views buttons: __Front__, __Side__, or __Top__. We can also render a 360 movie of the reconstructed mesh by clicking on the __360__ button. Finally, the mesh can be exported to different file formats such as __.obj__, __.ply__, __.stl__ and __.blend__ meshes. 


## User Interface 
<p align="center">
  <img src="images/modules/panels/mesh-panel.png" width=800>
</p>

<p align="center">
  <img src="images/modules/panels/mesh-panel-open.png" width=400>
</p>

# Reconstruction Methods
The current version of _NeuroMorphoVis_ implements four different meshing algorithms: 
1. Piecewise Watertight Meshing
2. Skinning-based Meshing 
3. Union-operator-based Meshing 
4. MetaBalls Meshing   
5. Voxelization-based Remeshing 

<p align="center">
  <img src="images/modules/meshes/meshing_comparison.jpeg" width=800><br \>
  <figcaption><center> A side-by-side comparison between the meshing techniques implemented in NeuroMorphoVis. From left to right: piecewise watertight meshing, skinning-based meshing, union-operator-based meshing and meta-balls meshing. Notice the differences at the branching points and along the soma connection with the branches.  
  </figcaption>
</p>

## Piecewise Watertight Meshing
The piecewise wateright meshing is proposed by [Abdellah et al, 2017](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-017-1788-4). This method reconstructs a single mesh object that is composed of a set of watertight meshes, each corresponding to an individual component in the original morphology skeleton. For example, breadth-first traversal is used to connect and construct primary sections along each arbor in the form of tubes. These tubes are converted into watertight meshes that by definition have non-manifold edges or vertices. The grouping of the reconstructed meshes results in the final mesh object that is not watertight per se, but rather piecewise-watertight.  
Further details about this meshing technique is available in this [page](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Piecewise-Watertight-Meshing).

<p align="center">
  <img src="images/modules/meshes/mesh_piecewise.jpeg" width=600>
</p>

<p align="center">
  <img src="images/modules/meshes/piecewise.jpeg" width=600>
</p>

<p align="center">
  <img src="images/modules/meshes/piecewise_closeups.jpeg" width=800>
</p> 

This technique can be set in the configuration file as follows:
```python
# Meshing technique
MESHING_TECHNIQUE=piecewise-watertight
```

## Skinning-based Meshing
This method generates high fidelity surface meshes of neurons from their morphological skeletons using the [Skin Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/skin.html) in
Blender. The Skin modifier uses vertices and edges to create a skinned surface, using a per-vertex radius to better define the shape. The output is mostly quads, although some triangles will appear around intersections. It is a quick way to generate base meshes for sculpting and/or smooth organic shapes with arbitrary topology. For further details on the approach and the implementation, please refer to the full publication by [Abdellah et al., 2019](https://diglib.eg.org/xmlui/handle/10.2312/cgvc20191257). 

<p align="center">
  <img src="images/modules/meshes/mesh_skinning.jpeg" width=600><br \>
  <figcaption><center>A pyramidal neuron mesh created with the skinning-based meshing algorithm.</figcaption>
</p>

<p align="center">
  <img src="images/modules/meshes/skinning.jpeg" width=700>
  <br \>
  <figcaption><center>An interneuron mesh created with the skinning-based meshing algorithm.</figcaption>
</p>

<p align="center">
  <img src="images/modules/meshes/skinning_closeup.jpeg" width=800><br \>
  <figcaption><center>The skinning-based meshing is capable of generating a high fidelity neuronal mesh with high quality branching.</figcaption>
</p>


This technique can be set in the configuration file as follows:
```python
# Meshing technique
MESHING_TECHNIQUE=skinning
```

## Union Operator-based Meshing

The union-operaator-based meshing is similar to the piecewise watertight meshing technique. This approach uses union operators to merge the different meshes into a single object without being intersecting.  

The following rendering shows a comparison between two meshes reconstructed with the piecewise-watertight and union-operator techniques. Notice how the overlapping between the different sections in the first technique is resolved by the applying the union operators to each two connected components in the mesh produced by the piecewise watertight meshing.  

<p align="center">
  <img src="images/modules/meshes/mesh_union.jpeg" width=600>
</p>

<p align="center">
  <img src="images/modules/meshes/union.jpeg" width=600>
</p>

<p align="center">
  <img src="images/modules/meshes/union_comparison_with_pw.jpeg" width=800>
</p> 

This technique can be set in the configuration file as follows:
```python
# Meshing technique
MESHING_TECHNIQUE=union
```

### Note

<p align="center">
  <img src="images/modules/meshes/union_vs_piecewise_global.jpeg" width=800>
</p> 

## MetaBalls Meshing 
In general, __Meta objects__ are implicit surfaces, meaning that they are not explicitly defined by vertices (as meshes are) or control points (as surfaces are): they exist procedurally. 
The fundamental feature that makes meta objects significant is their ability to blend, i.e. when two independent meta objects are getting closer to each other, they start to interact and blend together into a single object. 
This algorithm is capable of handling highly complex branching scenarios avoiding to create intersecting geometry that is common in other meshing algorithms, for example skinning with skin modifiers. In this algorithm, we build a meta object of the neuron morphology using meta balls and convert it to a mesh in the final stage. The resulting mesh is guaranteed to be two-manifold, but it might contain self intersections based on the meta resolution used to convert the meta object into a mesh.

<p align="center">
  <img src="images/modules/meshes/mesh_meta.jpeg" width=600>
  <br \>
  <figcaption><center>A pyramidal neuron mesh created with the metaballs-based meshing algorithm.</figcaption>
</p>

<p align="center">
  <img src="images/modules/meshes/mesh_meta_balls.jpeg" width=700>
  <figcaption><center>An interneuron mesh created with the metaballs-based meshing algorithm.</figcaption>
</p>

Further details about this meshing technique is available in this [page](https://github.com/BlueBrain/NeuroMorphoVis/wiki/MetaBalls-Meshing).

This technique can be set in the configuration file as follows:
```python
# Meshing technique
MESHING_TECHNIQUE=meta-balls
```

Normally, meshes created with the __MetaBalls__ algorithm have high polygon counts and bumpy effects. Therefore, it is advisable to use the tessellation option to reduce the number of polygons in the final mesh and remove these bumps. This is shown in the following comparison.

<p align="center">
  <img src="images/modules/meshes/meta_original.jpeg" width=700>
  <img src="images/modules/meshes/meta_simplified.jpeg" width=700><br />
  <figcaption><center>A mesh reconstructed with the MetaBalls algorithm (top) is decimated with a tessellation factor of 0.1 to reduce the number of polygons in the mesh and remove the bumpy artifacts (bottom).
  </figcaption>
</p>

## Voxelization-based Remeshing

In the recent versions of Blender (3.0 and above), voxelization-based remeshing modifiers were integrated. We therefore built upon this integration and implemented a voxelization-based remeshing modifier that can create watertight meshes of any input morphologies irrespective their geometric complexity. The implementation uses either the piecewise-watertight meshing or the articulated sections morphology builder to reconstruct proxy geometries that can be used with the remeshing modifier to create the final watertight mesh. Note that the surface of the resulting mesh will have a single color.   


<p align="center">
  <img src="images/modules/meshes/voxelization_remeshing.jpeg" width=800><br \>
  <figcaption><center> A comparison between a mesh reconstructed using the Voxelization-based remeshing and all the other techniques implemented in NeuroMorphoVis. From top to bottom: piecewise watertight meshing, skinning-based meshing, union-operator-based meshing and meta-balls meshing. Notice the differences at the branching points and along the soma connection with the branches.  
  </figcaption>
</p>


This technique can be set in the configuration file as follows:
```python
# Meshing technique
MESHING_TECHNIQUE=voxelization
```

### Mesh Optimization
Resulting meshes can be optimized based on the OMesh library. Further instructions on this library can be found in this [page](https://github.com/BlueBrain/NeuroMorphoVis/wiki/OMesh).   

# Colors and Materials Options 
Users can assign multipl shaders or materials to the different compartments of the mesh. This includes:

+ __Soma Color__
+ __Axon Color__
+ __Basal Dendrites Color__
+ __Apical Dendrite Color__
+ __Spines Color__ (optional if the spines are generated)

All available shaders in _NeuroMorphoVis_ are demonstrated in this [page](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Colors-&-Shading).

<p align="center">
  <img src="images/modules/meshes/mesh_rendering.jpeg" width=800>
</p>


Depending on the meshing technique, users can either assign different colors to the different components (soma, axon, apical dendrite, basal dendrites and spines) of the mesh or use a homogeneous color to be applied to the entire mesh.

<p align="center">
  <img src="images/modules/meshes/colors.png" width=400>
</p>

This color options can be set in the configuration file as follows:
```python 
# Soma RGB color in the form of normalized 'R_G_B' tuple
SOMA_COLOR='1.0_1.0_0.0'

# Axon RGB color in the form of normalized 'R_G_B' tuple
AXON_COLOR='0.0_0.0_1.0'

# Basal dendrites RGB color in the form of normalized 'R_G_B' tuple
BASAL_DENDRITES_COLOR='1.0_0.0_0.0'

# Apical dendrite RGB color in the form of normalized 'R_G_B' tuple
APICAL_DENDRITE_COLOR='0.0_1.0_0.0'

# Spines RGB color in the form of normalized 'R_G_B' tuple
SPINES_COLOR='1.0_1.0_0.5'
```

If the __Union__, __MetaBalls__ and __Voxelization__ techniques are selected, users can only assign a single color to the entire mesh from the __Membrane Color__ field.

In this case, this unique color can be set in the configuration file from the ```SOMA_COLOR``` as follows:
```python 
# Soma RGB color in the form of normalized 'R_G_B' tuple
SOMA_COLOR='1.0_1.0_0.0'
```


# Meshing Options 

## Soma Reconstruction Method

+ __MetaBalls__
+ __SoftBody__ 

### MetaBalls
The soma surface is generated with the MetaBalls algorithm. This approach is almost instantaneous.

<p align="center">
  <img src="images/modules/meshes/soma_meta.jpeg" width=400>
</p>

This option can be set in the configuration file as follows:
```python 
# Soma method
SOMA_METHOD=meta-balls
```

### SoftBody
The soma surface is generated with the SoftBody simulation. This approach is a little bit time consuming. It might take few seconds to reconstruct the soma depending on the complexity of the arborization. 

<p align="center">
  <img src="images/modules/meshes/soma_softbody.jpeg" width=400>
</p>

This option can be set in the configuration file as follows:
```python 
# Soma method
SOMA_METHOD=soft-body
```

## Edges 

+ __Sharp__ 
+ __Curvy__

### Sharp
The edges between the segments are sharp like a piece-wise linear function.

<p align="center">
  <img src="images/modules/meshes/mesh_sharp.jpeg" width=400>
</p>

This option can be set in the configuration file as follows:
```python 
# Edges
EDGES=hard
```

### Curvy
The edges along each branch are smoothed to look curvy. 

<p align="center">
  <img src="images/modules/meshes/mesh_curvy.jpeg" width=400>
</p>

This option can be set in the configuration file as follows:
```python 
# Edges
EDGES=smooth
```

## Surface Roughness 

+ __Smooth__
+ __Rough__

### Smooth
The surface of the mesh is clean.

<p align="center">
  <img src="images/modules/meshes/mesh_curvy.jpeg" width=400>
</p>

This option can be set in the configuration file as follows:
```python 
# Surface
SURFACE=smooth
```

### Rough
The surface of the mesh has perturbations to reflect neurons reconstructed from electron microscopy (EM) stacks. This option is only valid when the __Curvy__ edges option is selected. 

<p align="center">
  <img src="images/modules/meshes/mesh_rough.jpeg" width=400>
</p>

This option can be set in the configuration file as follows:
```python 
# Surface
SURFACE=rough
```

## Soma Connectivity to Arbors

+ __Connected__
+ __Disconnected__

### Connected
The soma mesh is connected to arbors to in a continuous form. With this approach, there are no artifacts along the connections between the soma and the arbors. 

<p align="center">
  <img src="images/modules/meshes/mesh_connected_soma.jpeg" width=400>
</p>

### Disconnected
The soma mesh is actually disconnected from the arbors, but logically added at the center. Users might notice some minor artifacts between the soma and the arbors. Notice the connection between the apical dendrite in green and the soma in yellow in the following image. Compare this to the previous one. 

<p align="center">
  <img src="images/modules/meshes/mesh_disconnected_soma.jpeg" width=400>
</p>

## Skeleton Objectes Connectivity

+ __Connected__
+ __Disconnected__

### Connected
All the different mesh objects are connected or joint together with a joint operation. 

<p align="center">
  <img src="images/modules/meshes/objects_connected.jpeg" width=400>
</p>

### Disconnected
Every mesh object is independent and can be exported as an individual mesh. This option is used to tag the different compartments of the neuron in other applications.

<p align="center">
  <img src="images/modules/meshes/disconnected_objects.jpeg" width=400>
</p>

## Tessellation 
We added an option to allow controlling the tessellation level of the mesh in case the mesh has too many polygons. If checked, this option will apply a tessellation modifier on the mesh to reduce the number of polygons in the mesh. To contro the tessellation, you can select the tessellation factor from the __Factor__ slider. The acceptable range of this parameter is 0.99 and 0.1. 

<p align="center">
  <img src="images/modules/meshes/decimation_comparison.jpeg" width=600>
</p>


# Spines Options
Users can integrate spines along the mesh surface. 

## Source 

### Ignore
Ignore adding spines.

### Random
Add random spines if the neuron is not loaded from a circuit to be able to detect the pre-post synaptic connectivity with other cells. Users can control the quantity of the spines from the __Percentage__ slider. 

<p align="center">
  <img src="images/modules/meshes/mesh_spines.jpeg" width=400>
</p>

### Circuit
If a neuron is loaded from a BBP circuit, then users can get the locations of the actual spines that are reported in the circuit. This option will not appear in the GUI if the neuron is not loaded with a specific GID from a specific circuit. 

## Spines Quality 

### High
Use high quality spines. This option is only recommended for high quality media generation of close up views becuase it will take time to load the spines in the scene. 

### Low
Use low quality spines. This option is recommended for overall views of the neuron from a far away distance. 

# Rendering Options 

## Rendering View

Similar to rendering morphologies, users can render the following shots of the mesh:
+ __Wide Shot__
+ __Mid Shot__
+ __Close Up__

To understand the difference between the different shots in general, you can refer to this [artlcie](https://www.bhphotovideo.com/explora/video/tips-and-solutions/filmmaking-101-camera-shot-types). 

### Wide Shot

The spatial extent of a wide shot image spans that of the entire morphology, even if we limit the branching order to certain level. To render a wide shot view of the mesh, the option _Wide Shot_ must be selected before clicking on any rendering button.

<p align="center">
  <img src="images/modules/rendering/wide_shot_all.jpeg" width=800><br />
  <figcaption><center>
  Rendering of a reconstructed mesh from a morphology   
  </figcaption>
</p>

<p align="center">
  <img src="images/modules/rendering/wide_shots.jpeg" width=800>
  <br />
  <figcaption><center>
  The maximum branching order of the axon is set to two and the basal dendrites is varied: two, three and four. Note that the light blue background represents the extent of the image.    
  </figcaption>
</p>

This option can be set in the configuration file as follows:
```python 
# Rendering view 
RENDERING_VIEW=wide-shot
```

### Mid Shot

The spatial extent of a mid shot image is limited to the bounding box of _only_ the arbors reconstructed at a specific branching order. To render a mid shot view of the mesh, the option _Mid Shot_ must be selected before clicking on any rendering button. 

<p align="center">
  <img src="images/modules/rendering/wide_mid_views.jpeg" width=800><br />
  <figcaption><center>
  </figcaption>
</p>

<p align="center">
  <img src="images/modules/rendering/mid_shots.jpeg" width=800><br>
  <figcaption><center>
  Three Mid Shot renderings of a reconstructed mesh from the soma morphology at different maximum branching orders. From left to right, the maximum branching order of the basal dendrites is set to two, three and four. All the images have the same base resolution of 2048. 
  </figcaption>
</p>

<p align="center">
  <img src="images/modules/rendering/wide_mid_shots.jpeg" width=800><br>
  <figcaption><center>
  The image on the left is created with the Mid Shot option and that on the right is created with the Wide Shot option. The two images are exactly the same becuase the neuron mesh is generated for a morphology at the maximum branching orders of all the branches.      
  </figcaption>
</p>


This option can be set in the configuration file as follows:
```python 
# Rendering view 
RENDERING_VIEW=mid-shot
```

### Close Up
If you select to render a closeup view of the mesh (around the soma) by clicking on the _Close Up_ button, then you can set the size of the closeup shot in the _Close Up Size_ field.

<p align="center">
  <img src="images/modules/rendering/closeups.jpeg" width=600><br />
  <figcaption><center>Rendering three close-ups around the soma with Close Up Size of 10, 30 and 50 microns from top to bottom respectively. 
  </figcaption>
</p>

This option can be set in the configuration file as follows:
```python 
# Rendering view 
RENDERING_VIEW=close-up

# Close up view dimensions (in microns)
CLOSE_UP_VIEW_DIMENSIONS=20
```

## Rendering Resolution
_NeuroMorphoVis_ has support to set the resolution of the rendered images either to a _fixed_ resolution or based on the _dimensions of the morphology skeleton_. The later option is mandatory for images required for scientific articles. It allows users to render images _to scale_ and overlay a scale bar on the top of the image. 

### Fixed
The resolution of the image is defined by two parameters (width and height) in pixels, however, _NeuroMorphoVis_ forces the users to define the resolution of the image using a single parameter to avoid rendering an image with distrorted aspect ratio.  
 

This option can be set in the configuration file as follows:
```python 
# Renders a frame to scale 
RENDER_TO_SCALE=no


# Frame resolution, only used if RENDER_TO_SCALE is set to no 
FULL_VIEW_FRAME_RESOLUTION=4000
```

### To Scale 
Before rendering the reconstructed mesh into an image, the three-dimensional bounding box (width, height and depth) of the mesh is automatically computed and the resolution of the image is defined based on _1) the bounding box of the mesh_ and _2) the rendering view_. For example if the bounding box of the mesh is 100 x 200 x 300 and a front view is rendered, then the resolution of the image will be set automatically set to 100 x 200. If the side view of the mesh is rendered, then the resolution of the image will be set to 200 x 300 and finally if the top view is rendered, then the resolution of the image will be set to 300 x 100. If the user wants to render an image to scale, then option __To Scale__ must be selected. In this case, each pixel will correspond in the image to 1 micron, and the resolution of the image is limited to the dimensions of the morphology. To render higher resolution images, however to scale, we have addedd support to scale the resolution of the image using a scale factor that is defined by the user. When the user select the __To Scale__ option, the __Scale Factor__ slider appears below to give the user the control to select the most approriate scale factor that fits the objective ultimate objectives of the image. By default, the scale factor is set to 1. Note that increasing the scale factor will make the rendering process taking longer _O(NXM)_. A convenient range for the scale factor is 3-5.

<p align="center">
  <img src="images/modules/rendering/scale_factors.jpeg" width=800><br />
  <figcaption><center>Rendering the same mesh __to scale__ with multiple scale factors. From left to right: 1.0, 2.0, 4.0 and 8.0. Users can easily overlay a correct scale bar on top of the image. 
  </figcaption>
</p>

This option can be set in the configuration file as follows:
```python 
# Renders a frame to scale 
RENDER_TO_SCALE=yes

# Frame scale factor (only in case of RENDER_TO_SCALE is set to yes), default 1.0
FULL_VIEW_SCALE_FACTOR=10.0
```

## Camera View 
Users can render the following camera views of the morphology:

+ Front 
+ Side 
+ Top 

<p align="center">
  <img src="images/modules/morphology/views.jpeg" width=600>
</p>

This option can be set in the configuration file as follows:
```python
# Camera view
CAMERA_VIEW=front
```


## Rendering Animation 

_NeuroMorphoVis_ can render __360__ sequences for the reconstructed meshes. 

<p align="center">
  <img src="images/modules/meshes/360.gif" width=400><br />
  <figcaption><center>
  A 360 sequence of a pyramidal neuron mesh.
  </figcaption>
</p>

This option can be set in the configuration file as follows:
```python
# Render a 360 sequence of the mesh, default 'no'.
# Use ['yes' or 'no']
RENDER_NEURON_MORPHOLOGY_360=yes
```

## Mesh Export Options 
Users can exploit the native support of Blender to export meshes into different file formats. But since we assumed that end users might not have any Blender experience, we have added explicit support to allow them exporitng the reconstructed meshes into the following common file formats:

+ __Wavefront (.obj)__ 
The OBJ file format is a simple data-format that represents 3D geometry alone — namely, the position of each vertex, the UV position of each texture coordinate vertex, vertex normals, and the faces that make each polygon defined as a list of vertices, and texture vertices. Further details about this file format can be found [here](https://en.wikipedia.org/wiki/PLY_(file_format)).

+ __Stanford (.ply)__ 
PLY is a file format known as the Polygon File Format or the Stanford Triangle Format. It was principally designed to store three-dimensional data from 3D scanners. The data storage format supports a relatively simple description of a single object as a list of nominally flat polygons. A variety of properties can be stored, including: color and transparency, surface normals, texture coordinates and data confidence values. The format permits one to have different properties for the front and back of a polygon.
Further details about this file format can be found [here](https://en.wikipedia.org/wiki/STL_(file_format)). 

+ __Stereolithography CAD (.stl)__ 
The STL file describes a raw, unstructured triangulated surface by the unit normal and vertices (ordered by the right-hand rule) of the triangles using a three-dimensional Cartesian coordinate system. Further details about this file format can be found [here](https://en.wikipedia.org/wiki/STL_(file_format)). 

+ __Blender Format (.blend)__ 
The exported file can be opened _only_ in Blender and can be used for rendereing purposes. 
 
The exported meshes will be generated in the _meshes_ directory underneath the output directory that is set by the user in the Input / Output panel. 

> __Note__ If this path is not set, the user will get this error message __Output directory is not set, update it in the Input / Output Data panel__. In this case, the user must toggle the Input / Ouput panel and update the _Output Directory_ by replacing _Select Directory_ in the output options by an existing path on the file system. 

These options can be set in the configuration file as follows:
```python
# Export .PLY meshes
# Use ['yes' or 'no']
EXPORT_NEURON_MESH_PLY=no

# Save .OBJ meshes
# Use ['yes' or 'no']
EXPORT_NEURON_MESH_OBJ=no

# Save .STL meshes
# Use ['yes' or 'no']
EXPORT_NEURON_MESH_STL=no

# Export the mesh in a .BLEND file
# Use ['yes' or 'no']
EXPORT_NEURON_MESH_BLEND=no

# Export each part (or component) of the mesh as a separate file for tagging
# Use ['yes' or 'no']
EXPORT_INDIVIDUALS=no
```

## References 

1. __Abdellah et al__. "Generating high fidelity surface meshes of neocortical neurons using skin modifiers." EGUK Computer Graphics and Visual Computing Proceedings (2019).

2. __Abdellah et al.__ "NeuroMorphoVis: a collaborative framework for analysis and visualization of neuronal morphology skeletons reconstructed from microscopy stacks." Bioinformatics 34.13 (2018): i574-i582.

3. __Abdellah et al.__ "Reconstruction and visualization of large-scale volumetric models of neocortical circuits for physically-plausible in silico optical studies." BMC bioinformatics 18.10 (2017): 402.

4. __Lasserre et al.__ "A neuron membrane mesh representation for visualization of electrophysiological simulations." IEEE Transactions on Visualization and Computer Graphics 18.2 (2012): 214-227.

4. __Blender__ documentation, [MetaBalls](https://docs.blender.org/manual/en/latest/modeling/metas/introduction.html#visualization).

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

