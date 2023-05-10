## Table of Contents

- [Morphology Reconstruction & Visualization](#morphology-reconstruction---visualization)
  * [What is a Morphology Skeletion?](#what-is-a-morphology-skeletion-)
  * [Morphology Components](#morphology-components)
  * [Why this Toolbox?](#why-this-toolbox-)
    + [Morphology Analysis Tools](#morphology-analysis-tools)
    + [Morphology Visualization Tools](#morphology-visualization-tools)
  * [User Interface](#user-interface)
  * [Opening the Morphology Reconstruction Toolbox](#opening-the-morphology-reconstruction-toolbox)
- [Morphology Reconstruction Method](#morphology-reconstruction-method)
  * [Disconnected Sections](#disconnected-sections)
  * [Disconnected Segments](#disconnected-segments)
  * [Connected Sections](#connected-sections)
  * [Articulated Sections](#articulated-sections)
  * [Progressive](#progressive)
  * [Samples](#samples)
  * [Dendrogram](#dendrogram)
- [Morphology Reconstruction Parameters](#morphology-reconstruction-parameters)
  * [Skeleton Style](#skeleton-style)
    + [Original](#original)
    + [Tapered](#tapered)
    + [Zigzag](#zigzag)
    + [Tapered Zigzag](#tapered-zigzag)
    + [Straight](#straight)
  * [Branching Method](#branching-method)
    + [Angles](#angles)
    + [Radii](#radii)
  * [Arbors to Soma](#arbors-to-soma)
    + [Connect Connected](#connect-connected)
    + [All Connected](#all-connected)
    + [All Disconnected](#all-disconnected)
  * [Resampling](#resampling)
    + [None](#none)
    + [Adaptive Relaxed](#adaptive-relaxed)
    + [Adaptive Packed](#adaptive-packed)
    + [Fixed Step](#fixed-step)
  * [Arbor Quality](#arbor-quality)
  * [Radii](#radii-1)
    + [Original](#original-1)
    + [Unified](#unified)
    + [Type Unified](#type-unified)
    + [Scaled](#scaled)
  * [Soma](#soma)
    + [Ignore](#ignore)
    + [Sphere](#sphere)
    + [MetaBalls](#metaballs)
    + [SoftBody](#softbody)
  * [Maximum Branching Order (per type)](#maximum-branching-order--per-type-)
- [Colors and Materials Options](#colors-and-materials-options)
- [Morphology Rendering: Let's Render a Morphology](#morphology-rendering--let-s-render-a-morphology)
    + [Wide Shot](#wide-shot)
    + [Mid Shot](#mid-shot)
    + [Close Up](#close-up)
  * [Rendering Resolution](#rendering-resolution)
    + [Fixed](#fixed)
    + [To Scale](#to-scale)
  * [Camera View](#camera-view)
  * [Rendering Animation](#rendering-animation)
    + [360](#360)
    + [Progressive](#progressive-1)
  * [Morphology Export Options](#morphology-export-options)
    + [SWC](#swc)
    + [Segments](#segments)
    + [Blender](#blender)
- [Navigation](#navigation)


# Morphology Reconstruction & Visualization

This panel gives access to the parameters of the __Morphology Reconstruction Toolbox__. By reconstruction in the context, we mean drawing a three-dimensional skeleton from a morphology file that was originally reconstructed from an optical microscopy stack.

## What is a Morphology Skeletion?

Neuronal morphologies are reconstructed from imaging stacks obtained from different microscopes. These morphologies can be digitized either with semi-automated or fully automated tracing methods. The digitization data can be stored in multiple file formats such as SWC and the Neurolucida proprietary formats. For convenience, the digitized data are loaded, converted and stored as a tree data structure (a data structure representing the dendrogram). 

## Morphology Components

The skeletal tree of a neuron is defined by the following components: a cell body (or soma), sample points, segments, sections, and branches. The soma, which is the root of the tree, is usually described by a point, a radius and a two-dimensional contour of its projection onto a plane or a three-dimensional one extracted from a series of parallel cross sections. Each sample represents a point in the morphology having a certain position and the radius of the corresponding cross section at this point. Two consecutive samples define a connected segment, whereas a section is identified by a series of non-bifurcating segments and a branch is defined by a linear concatenation of sections.  

Neuronal branches are, in general, classified based on their types into 
+ __axons__, 
+ __apical dendrites__ and 
+ __basal dendrites__. 

<p align="center">
  <img src="images/modules/morphology/morphology-skeleton.jpg" width=600><br\>
  <figcaption><center>A schematic view of a neuronal morphology skeleton.</figcaption>
</p>

 
> Note that the three-dimensional profile of the soma that is reconstructed in this skeleton - if requested - is based on the parameters set in the __Soma Toolbox panel__.

## Why this Toolbox?

There are various packages that have been developed to analyze and visualize different formats of neuronal morphology skeletons. Free and open source packags are quite limited in their functionality and some of them require installing multiple software dependencies that might make them cumbersome and hard to use. Non-free or proprietary solutions might not be affordable in certain cases and they are only focused on morphology visualizatin. _NeuroMorphoVis_ close the gap and presents a free framework for advanced visualiztion of the morphologies, visual analysis, mesh generation of neuronal membranes and high quality rendering for scientific publications, all integrated in a single tool.  

For the record, we list other packages that are used to analyze and visualize morphology skeletons. 

### Morphology Analysis Tools 

+ [MATLAB-based Morphology Analyzer](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3928584/) by J. Ledderose et al, 2014.

### Morphology Visualization Tools

+ [HBP Morphology Viewer](https://neuroinformatics.nl/HBP/morphology-viewer/) by [HBP](https://www.humanbrainproject.eu/en/) - Online repository can be found [here](https://github.com/rbakker/HBP-morphology-viewer). 

+ [NeuronLand: NLMorphologyViewer](http://neuronland.org/NL.html) A simple user interface built on top of the technology developed for the NLMorphologyConverter. Provides a 3D interactive view of neuron morphology data.

+ [Web-based neuron morphology viewer](https://www.frontiersin.org/10.3389/conf.fninf.2016.20.00079/event_abstract) by R. Bakker and P. Tiesinga, 2013.

## User Interface 

<p align="center">
  <img src="images/modules/panels/morphology-panel.png" width=800>
</p>

## Opening the Morphology Reconstruction Toolbox

<p align="center">
  <img src="images/modules/panels/all-tabs-closed.png" width=400>
</p>

When you toggle (or click on) the __Morphology Toolbox__ tab highlighted above, the following panel, or a similar one depending on the version of _NeuroMorphoVis_, will appear.

<p align="center">
  <img src="images/modules/panels/morphology-panel-open.png" width=400>
</p>

# Morphology Reconstruction Method 

_NeuroMorphoVis_ has support to reconstruct (or draw) neuronal morphologies using various methods including: 

+ __Disconnected Sections__
+ __Disconnected Segments__ 
+ __Connected Sections__ 
+ __Articulated Sections__
+ __Progressive__ 
+ __Samples__ 
+ __Dendrogram__  


<p align="center">
  <img src="images/modules/morphology/reconstruction_methods.png" width=800><br \>
  <figcaption>
  We implemented in NeuroMorphoVis different algorithms for visualizing neuronal morphologies. The skeleton is visualized as a set of disconnected segments shaded in alternating colors (black and white) in (A) and using the same colors for each component in (B), where each segment is represented by a tapered cylinder along its two samples. (C) The skeleton is visualized as a set of disconnected sections, where each is drawn as a single polyline. (D) For comparative studies, we implemented a similar method to neuroConstruct where the different sections are joint using uniform spheres (in yellow) (Gleeson et al., 2007). (E) The skeleton is visualized as a set of connected sections, where all the sections that belong to the same branch are drawn as a single polyline object. (F) The skeleton is visualized as a joint object where all the neurites are connected to the soma that is represented by a uniform sphere whose radius is set to the mean of the soma. (G) The soma is reconstructed on a physically plausible basis and connected to all the arbors, and the entire morphological skeleton is integrated into a single object. In (B–G), the soma, basal dendrites and axon are colored in orange, red and light blue, respectively. 
  </figcaption>
</p>

The method can be selected in GUI from the __Method__ drop down list under the reconstruction options as shown below.

<p align="center">
  <img src="images/modules/morphology/reconstruction-drop-down.png" width=400>
</p>

The morphology reconstruction method can also be set in the configuration file as follows: 

```python
## Morphology reconstruction method   
MORPHOLOGY_RECONSTRUCTION_ALGORITHM=disconnected-sections
```

## Disconnected Sections

The morphology skeleton is drawn as a list of sections, where each section is an independent object that is disconnected from the neighboring sections. The section object is a polyline composed of a list of samples. Note how each section is assigned a different color in the following image. 

<p align="center">
  <img src="images/modules/morphology/disconnected_sections.jpeg" width=800>
</p>

This mode can be set in the configuration file as follows:
```python
# Morphology reconstruction method
MORPHOLOGY_RECONSTRUCTION_ALGORITHM=disconnected-sections
```

## Disconnected Segments 

Each segment in the morphology is drawn as an independent object that is disconnected from the neighboring segments. The segment is a simplified polyline reconstructed from connecting two samples only along the section. This drawing scheme is very useful to visualize and debug the sampling of every section. Note how the segments in the morphology are assigned alternating black and white colors in the following image.

<p align="center">
  <img src="images/modules/morphology/disconnected-segments.jpeg" width=800>
</p>

This mode can be set in the configuration file as follows:
```python
# Morphology reconstruction method
MORPHOLOGY_RECONSTRUCTION_ALGORITHM=disconnected-sections
```

## Connected Sections 

This method draws the morphology as a series of connected sections like a stream from the root section to the leaf on every arbor. 

<p align="center">
  <img src="images/modules/morphology/connected-sections.jpeg" width=800>
</p>

This mode can be set in the configuration file as follows:
```python
# Morphology reconstruction method
MORPHOLOGY_RECONSTRUCTION_ALGORITHM=connected-sections
```

## Articulated Sections

This mode is similar to the __Disconnected Sections__ method, but between every two sections a sphere is inserted as an __articulation__.

<p align="center">
  <img src="images/modules/morphology/articulated-sections.jpeg" width=800>
</p>

This mode can be set in the configuration file as follows:

```python
# Morphology reconstruction method
MORPHOLOGY_RECONSTRUCTION_ALGORITHM=articulated-sections
```

## Progressive 

This mode visualizes the progressive generation of the arbors from the soma. 

<p align="center">
  <img src="images/modules/morphology/progressive.gif" width=500>
</p>

To visualize the progressive reconstruction of the neuron, select the __Progressive__ mode from the __Methods__ menu, and then click on the Play button as shown below. 

<p align="center">
  <img src="images/modules/morphology/play_button.jpg" width=800>
</p>


This mode is only allowed from the GUI. It cannot be set in the configuration file. Nevertheless, a progressive reconstruction sequence can be generated from the configuration file by setting the following rendering parameter to yes:
```python
# Render a sequence of frames reflecting the progressive skeleton reconstruction 
RENDER_NEURON_MORPHOLOGY_PROGRESSIVE=yes
```

## Samples 

The morphology is drawn as a list of spheres, where every sphere represents a sample in the morphology. This mode is useful to visualize the distributions of the samples along the arbors, but it might take several seconds to draw all the spheres for a relatively large morphology (with more than 5000 samples). 

<p align="center">
  <img src="images/modules/morphology/samples.jpeg" width=800>
</p>

This mode can be set in the configuration file as follows:
```python
# Morphology reconstruction method
MORPHOLOGY_RECONSTRUCTION_ALGORITHM=samples
```

## Dendrogram  

This mode draw a three-dimensional dendrogram of the morphology. Note that the subtrees are color-coded by the same colors in the morphology and dendrogram plots. These colors can be selected by the user from the __Morphology Colors__ section in the panel before rendering the images. 

<p align="center">
  <img src="images/modules/morphology/neuron_dendrogram.jpeg" width=800>
</p>

```python
# Morphology reconstruction method
MORPHOLOGY_RECONSTRUCTION_ALGORITHM=dendrogram
```

# Morphology Reconstruction Parameters 

## Skeleton Style 
+ __Original__ 
+ __Tapered__ 
+ __Zigzag__ 
+ __Tapered Zigzag__
+ __Straight__ 

<p align="center">
  <img src="images/modules/morphology/skeleton_modes.jpeg" width=800><br>
  <figcaption><center>
  Left: Original. Top-left: Tapered. Top-right: Zigzag. Bottom-left: Tapered-zigzag. Bottom-right: Straight.
  </figcaption>
</p>

### Original
The morphology skeleton is drawn as loaded from the original file and no changes will be applied to it. 

<p align="center">
  <img src="images/modules/morphology/skeleton-original.jpeg" width=800>
</p>

This option can be set in the configuration file as follows:
```python
# Skeleton
SKELETON=original
```

### Tapered 
Create tapered arbors where each arbor will be starting with the largest sample and terminating with the smallest sample. This mode is merely used for artistic purposes as the drawn morphology is modified from the original one. 

<p align="center">
  <img src="images/modules/morphology/skeleton-tapered.jpeg" width=800>
</p>

This option can be set in the configuration file as follows:
```python
# Skeleton
SKELETON=tapered
```

### Zigzag 
Create a zigzagged skeleton (to simulate the way the neurons look under the microscope when the intracellular space if filled with some stain). This style is recommended to create meshes that can be used for machine learning applications.

<p align="center">
  <img src="images/modules/morphology/skeleton-zigzag.jpeg" width=800>
</p>

This option can be set in the configuration file as follows:
```python
# Skeleton
SKELETON=zigzag
```

### Tapered Zigzag
Create a skeleton with a tapered and zigzag style. Again, this option is only meant for artistic purposes as it changes the structure of the morphology. 

<p align="center">
  <img src="images/modules/morphology/skeleton-tapered-zigzag.jpeg" width=800>
</p>

This option can be set in the configuration file as follows:
```python
# Skeleton
SKELETON=tapered-zigzag
```

### Straight
Create a simplified morphology skeleton by drawing the first and last samples along each section and ignore the others.  

<p align="center">
  <img src="images/modules/morphology/skeleton-stright.jpeg" width=800>
</p>

This option can be set in the configuration file as follows:
```python
# Skeleton
SKELETON=straight
```

## Branching Method
When the __Connected Sections__ method is used to draw the skeleton, a parent section will get connected one of the child sections starting from the root section till the leaf one. The selection of this child section can be done based on the angles between the parent and the children or the their radii. 

The following branchig methods are implements:
+ Angles 
+ Radii 

<p align="center">
  <img src="images/modules/morphology/branching.jpeg" width=800><br>
  <figcaption><center>
  Left: Radius-based branching. Right: Angle-based branching. Note that this is only available for the ConnectedSections method.
  </figcaption>
</p>

### Angles 

Make the branching based on the angles at branching points. The parent is connected to the child with the largest angle to yield a smooth connection. 

<p align="center">
  <img src="images/modules/morphology/radii.jpeg" width=300>
</p>

### Radii 

Make the branching based on the radii of the children at the branching points. The parent is connected to the child whose first sample radius is comparable.

<p align="center">
  <img src="images/modules/morphology/angles.jpeg" width=300>
</p>

## Arbors to Soma
This option defines how the arbors of the morphology will be connected to the soma when drawin the morphology. 
+ Connect Connected 
+ All Connected 
+ All Disconnected 

> Note: This option is only implemented in the GUI and cannot be set in the configuration file.  

### Connect Connected 
The connected arbors will be extended to the origin of the soma. 

### All Connected 
All the arbors of morphology will be extended to the origin of the soma.

### All Disconnected 
All the arbors of the morphology will only be drawn starting from their the first sample of their initial segments. 

## Resampling 

The follwoing section resampling options are available:

+ None
+ Adaptive Relaxed 
+ Adaptive Packed 
+ Fixed Step 

<p align="center">
  <img src="images/modules/morphology/resampling.jpeg" width=800><br>
  <figcaption><center>
  Resampling options. From left to right: None, Adaptive Packed, Adaptive Relaxed and Fixed Step.
  </figcaption>
</p>

The resampling method can be set in the configuration file in the ```MORPHOLOGY/SOMA SKELETON PARAMETERS``` as follows: 

```python
# Skeleton Resampling
# Use ['none'] to ignore, this is the default option.
# Use ['adaptive-relaxed'] to apply adaptive resampling with relaxed distancing.
# Use ['adaptive-packed'] to apply adaptive resampling while packing each section in the morphology.
# Use ['fixed-step'] to resample the skeleton at a fixed sample step.    
MORPHOLOGY_SKELETON_RESAMPLING=none
```

### None 
If None is selected, the sections of the morphology will not be resampled at all and will be drawn as loaded from the morphology file.

<p align="center">
  <img src="images/modules/morphology/resampling-none.jpeg" width=800>
</p>

This option can be set in the configuration file as follows:
```python
# Skeleton resampling method 
MORPHOLOGY_SKELETON_RESAMPLING=none
``` 

### Adaptive Relaxed
Use adaptive resampling to resample each section in the morphology and remove the unwanted samples while preserving the spatial features of the section. The new samples will not be touching each other, that is why it is called _relaxed_.

<p align="center">
  <img src="images/modules/morphology/resampling-adaptive-relaxed.jpeg" width=800>
</p>

This option can be set in the configuration file as follows:
```python  
# Skeleton resampling method
MORPHOLOGY_SKELETON_RESAMPLING=none
```

### Adaptive Packed
Use adaptive resampling to resample each section in the morphology and remove the unwanted samples while preserving the spatial features of the section. The new samples will overlap as if they pack the section to fill it entirely, and that is why it is called _packed_.

<p align="center">
  <img src="images/modules/morphology/resampling-adaptive-packed.jpeg" width=800>
</p>

This option can be set in the configuration file as follows:
```python 
# Skeleton resampling method
MORPHOLOGY_SKELETON_RESAMPLING=adaptive-packed
```

### Fixed Step 
Use fixed resampling step to resample the section. With high resampling steps, some of the spatial features of the sections could be gone. If this option is selected, the user can set the step value by the __Resampling Step__ slider which will appear following to selecting the Fixed Step option in the __Resampling__ menu.  

Resampling the skeleton at a fixed step of 1.0 will result in 
<p align="center">
  <img src="images/modules/morphology/resampling-fixed-1.0.jpeg" width=800>
</p>

If we change the fixed step to 5.0, the result will be 
<p align="center">
  <img src="images/modules/morphology/resampling-fixed-5.0.jpeg" width=800>
</p>

This option can be set in the configuration file as follows:
```python
# Skeleton resampling method   
MORPHOLOGY_SKELETON_RESAMPLING=fixed-step

# Resampling step
MORPHOLOGY_RESAMPLING_SETP=1.0
```

## Arbor Quality 

This option adjusts the number of sides of the bevel object used to interpolate the polylines of the morphology. By default this option is set to 16. Acceptable range for this parameter is between four and 64. 

<p align="center">
  <img src="images/modules/morphology/arbor_quality.jpeg" width=800><br>
  <figcaption>
  <center>Arbor quality. Top-left: 4. Top-right: 8. Bottom-left: 16. Bottom-right: 32.
  </figcaption>
</p>

## Radii 

In certain cases, the radii of the morphological samples are very small or even zero. It is advisable to change the value of the actual radii to be able to visualize the morphology. The following options are available:

+ Original 
+ Unified 
+ Type Unified 
+ Scaled  

<p align="center">
  <img src="images/modules/morphology/radii_values.jpeg" width=800><br>
  <figcaption>
  <center>From left to right: original, unified, type-unified and scaled.
  </figcaption>
</p>

### Original 
The radii of samples of the drawn skeleton will be the same as those loaded from the original morphology file. 

<p align="center">
  <img src="images/modules/morphology/original_radius.jpeg" width=700>
</p>

This option can be set in the configuration file as follows:
```python
# Section radii 
SET_SECTION_RADII=default
```

### Unified
The radii of all the samples in the entire morphology are set to a unified value given by the user. If this option is selected, the slider __Fixed Radius Value__ will appear in the GUI to set the unified radius. 


<p align="center">
  <img src="images/modules/morphology/gui-unified.png" width=300>
</p>

This option is very useful to visualize broken morphologies that have samples with zero radii. For example, the radius of all the samples in the morphology is set to a unified value of one as shown in the following image.

<p align="center">
  <img src="images/modules/morphology/unified.jpeg" width=700>
</p>

This option can be set in the configuration file as follows:
```python
# Section radii 
SET_SECTION_RADII=fixed

# Section fixed radius value if the 'SET_SECTION_RADII=fixed' method is used, otherwise ignored
FIXED_SECTION_RADIUS=2.0
```

### Type Unified
The radii of all the samples in the different branches (axon, apical dendrite and basal dendrites) will be set to unified values specific to axon, apical dendrite and basal dendrites. 
If this option is selected, the following sliders __Axon Radius__, __Apical Dendrite Radius__ and __Basal Dendrites Radius__ will appear in the GUI to set the unified radii of the axon, apical dendrites and basal dendrites respectively.

<p align="center">
  <img src="images/modules/morphology/gui-type-unified.png" width=300>
</p>


In the following example, the radii of the apical dendrite, basal dendrites and axon are set to 3.0, 2.0 and 1.0 respectively. 

<p align="center">
  <img src="images/modules/morphology/type_unified.jpeg" width=700>
</p>

### Scaled
Scale the radii of all the samples in the morphology with a scale factor given by the user. If this option is selected, the slider __Radius Scale Factor__ will appear in the GUI to set the scale factor used to scale the samples.

<p align="center">
  <img src="images/modules/morphology/gui-scaled.png" width=300>
</p>

The radii of the samples in the following morphology are scaled by a 1.5 factor compared to those loaded from the original morphology file. 

<p align="center">
  <img src="images/modules/morphology/scaled.jpeg" width=700>
</p>

This option can be set in the configuration file as follows:
```python
# Section radii 
SET_SECTION_RADII=scaled

# Radii scale factor if the 'SET_SECTION_RADII=scaled' method is used, otherwise ignored
RADII_SCALE_FACTOR=1.0
```

## Soma 

Users can select to draw the soma as a seprate object in the scene using one of the following options:

+ Ignore 
+ Sphere 
+ MetaBalls 
+ SoftBody 

<p align="center">
  <img src="images/modules/morphology/soma_types.jpeg" width=800><br>
  <figcaption>
  <center> From left to right: Ignore, Sphere, MetaBalls and SoftBody.
  </figcaption>
</p>

### Ignore
Ignore the soma object and do not display it when the morphology is drawn.

<p align="center">
  <img src="images/modules/morphology/no-soma.jpeg" width=800>
</p>

### Sphere
Draw the soma as a symbolic sphere ceneterd at the origin.

<p align="center">
  <img src="images/modules/morphology/soma-sphere.jpeg" width=800>
</p>

### MetaBalls 
Use the MetaBalls algotirhm to build a three-dimensional profile that approximates the soma shape.
Note that the parameters of the soma can be adjusted from the __Soma Reconstruction__ panel and they will get automatically applied while drawing the morphology.

<p align="center">
  <img src="images/modules/morphology/soma-meta-ball.jpeg" width=800>
</p>

### SoftBody
Use the soft body physics to simulate the growth of a soma profile using the physics engine of Blender. 
Note that the parameters of the soma can be adjusted from the __Soma Reconstruction__ panel and they will get automatically applied while drawing the morphology.

<p align="center">
  <img src="images/modules/morphology/soma-soft-body.jpeg" width=800>
</p>

## Maximum Branching Order (per type)
Users can also remove (or hide) certain branches from the visualization based on their type. We added a three checkboxes to hide/view the different components of the morphology. 

+ Build Axon 
+ Build Apical Dendrite 
+ Build Basal Dendrites 

<p align="center">
  <img src="images/modules/morphology/arbors-selectivity.jpeg" width=800><br>
  <figcaption>
  <center> Arbors selectivity. From left to right: axon, apical dendrite and basal dendrites are set invisible respectively.
  </figcaption>
</p>

This options allows also the user to manually set the maximum branching order per arbor in the morphology. It is quite useful when you want to visualize the arbors till certain branching order only and ignore the rest. 

<p align="center">
  <img src="images/modules/morphology/branching-orders.jpeg" width=800><br>
  <figcaption>
  <center> Arbors maximum branching order. From left to right: maximum branching order is set to 2, 3 and 4 respectively..
  </figcaption>
</p>

# Colors and Materials Options 
Users can assign multipl shaders or materials to the different compartments of the morphologies. This includes:

+ __Soma Color__
+ __Axon Color__
+ __Basal Dendrites Color__
+ __Apical Dendrite Color__

All available shaders in _NeuroMorphoVis_ are demonstrated in this [page](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Colors-&-Shading).

<p align="center">
  <img src="images/modules/meshes/mesh_rendering.jpeg" width=800>
</p>

# Morphology Rendering: Let's Render a Morphology  
+ __Wide Shot__
+ __Mid Shot__
+ __Close Up__

To understand the difference between the different shots in general, you can refer to this [artlcie](https://www.bhphotovideo.com/explora/video/tips-and-solutions/filmmaking-101-camera-shot-types). 

### Wide Shot

The spatial extent of a wide shot image spans that of the entire morphology, even if we limit the branching order to certain level. To render a wide shot view of the mesh, the option _Wide Shot_ must be selected before clicking on any rendering button.

<p align="center">
  <img src="images/modules/rendering/wide_shot_all.jpeg" width=800><br>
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
  <img src="images/modules/rendering/wide_mid_views.jpeg" width=800><br>
  <figcaption>Left: a morphology reconstructed with all of its branches (with the largest branching order for all the arbors). The wide view is the extent of this morphology. Right: a morphology reconstructed with maximum branching order of two for the axon, but if the Wide Shot view is used to render the morphology, the extent of the image will be calculated based on the morphology reconstructed on the right. This module is helpful to make frames used for transitions. <center>
  </figcaption>
</p>

<p align="center">
  <img src="images/modules/rendering/mid_shots.jpeg" width=800><br>
  <figcaption><center>
  Three Mid Shot renderings of a reconstructed mesh from the same morphology at different maximum branching orders. From left to right, the maximum branching order of the basal dendrites is set to two, three and four. All the images have the same base resolution of 2048. 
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
After setting all the rendering parameters as shown in the previous steps, the users can render an image of the morphology using any of the following buttons:

+ __Front__
This button renders the front view of the reconstructed morphology.

+ __Side__
This button render the side view of the reconstructed morphology.

+ __Top__ 
This button renders the top view of the reconstructed morphology.

<p align="center">
  <img src="images/modules/morphology/views.jpeg" width=600>
</p>

This option can be set in the configuration file as follows:
```python
# Camera view
CAMERA_VIEW=front
```

## Rendering Animation 

_NeuroMorphoVis_ has added support to render two types of movies: 360_ and _Progressive_ sequences. 

### 360
The user can render a 360 movie to visualize the morphology from different views.

<p align="center">
  <img src="images/modules/morphology/360.gif" width=800>
</p>

```python
# Render a 360 of the morphology, default 'no'.
# Use ['yes' or 'no']
RENDER_NEURON_MORPHOLOGY_360=yes
```

### Progressive  
The user can render a progressive animation showing the progressive reconstruction (or the growth) of the morphology.

<p align="center">
  <img src="images/modules/morphology/progressive.gif" width=800>
</p>

```python
# Render the progressive reconstruction of the skeleton, default 'no'. 
# Use ['yes' or 'no']
RENDER_NEURON_MORPHOLOGY_PROGRESSIVE=yes
```

## Morphology Export Options 
Users can export the drawn morphology skeleton into multiple file formats including:

+ __SWC__ (or .swc)

+ __Segments__ (or .segments) 

+ __Blender Format__ (or .blend)

 
### SWC

This is the standard file format adopted by the neuroscience community. In this format, the skeleton is represented by a list of samples, where each sample in this list has the following structure:
+ The index of the sample or sample number
+ The type of the sample or structure identifier
+ Sample x-coordinates
+ Sample y-coordinates
+ Sample z-coordinates
+ Sample radius
+ The index of the parent sample

For further details about this format, you can refer to this [link](http://www.neuronland.org/NLMorphologyConverter/MorphologyFormats/SWC/Spec.html).

To export the morphology into a .swc file, click on the __SWC (.swc)__ button under the Save Morphology As section.
 
### Segments 

The morphology file can be exported into an ASCII text file with __.segments__ extention. This file is a list of segments. Each line in the file is a segment composed of two points between brackets. Each point has the following structure [X Y Z RADIUS]. This file is used to make it easy for other visualization application (for example to render the morphology with signed distance fields) without implementing any specific parsers. 

The structure of a .segments file with 100 segments looks like this:

```sh
[X0 Y0 Z0 R0][X1 Y1 Z1 R1]
[X1 Y1 Z1 R1][X2 Y2 Z2 R2]
[X2 Y2 Z2 R2][X3 Y3 Z3 R3]
...
...
...
[X99 Y99 Z99 R99][X100 Y100 Z100 R100]
```

An example of this file is available in this [link](data/morphologies/C050398B-I4_-_Scale_x1.000_y0.975_z1.000_-_Clone_5.segments).

To export the morphology into a .segments file, click on the __Segment (.segments)__ button under the Save Morphology As section.


### Blender 

To export the morphology into a .blend file, click on the __Blender Format (.blend)__ button under the Save Morphology As section. 

> __Note__ The saved file must be opened with the same Blender version used to export the file. If the file is saved with Blender 2.7, you can load it with Blender 2.8 but not vice verse.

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

