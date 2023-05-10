## Table of Contents 

- [Morphology Skeleton & Terminology](#morphology-skeleton---terminology)
  * [Sample](#sample)
  * [Segment](#segment)
  * [Section](#section)
  * [Arbor](#arbor)
- [Soma Kernels](#soma-kernels)
  * [Soma Centroid](#soma-centroid)
  * [Soma Radius (Reported)](#soma-radius--reported-)
  * [Soma Minimum Radius](#soma-minimum-radius)
  * [Soma Maximum Radius](#soma-maximum-radius)
  * [Soma Average Radius](#soma-average-radius)
  * [Soma Surface Area (Reported)](#soma-surface-area--reported-)
  * [Soma Volume](#soma-volume)
  * [Number of Profile Points](#number-of-profile-points)
- [Branches Kernels](#branches-kernels)
  * [Morphology Bounding Box](#morphology-bounding-box)
  * [General Kernels](#general-kernels)
    + [Number of Samples](#number-of-samples)
    + [Number of Segments](#number-of-segments)
    + [Number of Sections](#number-of-sections)
    + [Number of Bifurcations](#number-of-bifurcations)
    + [Number of Trifurcations](#number-of-trifurcations)
    + [Apical Dendrites](#apical-dendrites)
    + [Basal Dendrites](#basal-dendrites)
    + [Axons](#axons)
    + [Number of Neurites (Arbors)](#number-of-neurites--arbors-)
    + [Number of Stems](#number-of-stems)
    + [Number of Tips (Terminal Tips)](#number-of-tips--terminal-tips-)
    + [Maximum Branching Order](#maximum-branching-order)
    + [Maximum Path Distance](#maximum-path-distance)
  * [Samples Kernels](#samples-kernels)
    + [Minimum Number of Samples per Section](#minimum-number-of-samples-per-section)
    + [Maximum Number of Samples per Section](#maximum-number-of-samples-per-section)
    + [Average Number of Samples per Section](#average-number-of-samples-per-section)
    + [Minimum Sample Radius](#minimum-sample-radius)
    + [Maximum Sample Radius](#maximum-sample-radius)
    + [Average Sample Radius](#average-sample-radius)
    + [Number of Zero-radius Samples](#number-of-zero-radius-samples)
  * [Angles Kernels](#angles-kernels)
    + [Local Bifurcation Angles](#local-bifurcation-angles)
    + [Global Bifurcation Angles](#global-bifurcation-angles)
  * [Length Kernels](#length-kernels)
    + [Length](#length)
    + [Minimum Section Length](#minimum-section-length)
    + [Maximum Section Length](#maximum-section-length)
    + [Average Section Lenght](#average-section-lenght)
    + [Number of Short Sections](#number-of-short-sections)
    + [Minimum Segment Length](#minimum-segment-length)
    + [Maximum Segment Length](#maximum-segment-length)
    + [Average Segment Lenght](#average-segment-lenght)
    + [Number of Zero-length Segments](#number-of-zero-length-segments)
  * [Surface Area Kernels](#surface-area-kernels)
    + [Total Morphology Surface Area](#total-morphology-surface-area)
    + [Minimum Section Surface Area](#minimum-section-surface-area)
    + [Maximum Section Surface Area](#maximum-section-surface-area)
    + [Average Section Surface Area](#average-section-surface-area)
    + [Minimum Segment Surface Area](#minimum-segment-surface-area)
    + [Maximum Segment Surface Area](#maximum-segment-surface-area)
    + [Average Segment Surface Area](#average-segment-surface-area)
  * [Volume Kernels](#volume-kernels)
    + [Total Morphology Volume](#total-morphology-volume)
    + [Minimum Section Volume](#minimum-section-volume)
    + [Maximum Section Volume](#maximum-section-volume)
    + [Average Section Volume](#average-section-volume)
    + [Minimum Segment Volume](#minimum-segment-volume)
    + [Maximum Segment Volume](#maximum-segment-volume)
    + [Average Segment Volume](#average-segment-volume)

# Morphology Skeleton & Terminology 

A neuronal morphology has two distinct structures: a cell body (or soma) and arbors (or neurites, trees). Traditionally, the soma is simply represented by a centroid, average radius and two-dimensional projective profile.
The arbors emanate from a cell body (soma), where each arbor is composed of a set of raw samples. Two connected sampled define a segment, and a set of segments between two branching points defines a section. Multiple connected sections define an arbor.

<p align="center">
  <img src="images/modules/analysis/morphology-structure.jpeg" width=600><br \>
  <figcaption><center>A schematic view of a neuronal morphology skeleton.
  </figcaption>
</p>

## Sample 
A morphological sample is a point in the three-dimensional space that is digitally reconstructed by an operator from an optical micorscopy stack. 

> __Note__ In similar contexts, the sample can be referred to as __point__.

## Segment 
A morphological segment is a connection between two samples only. 

> __Note__ In similar contexts, the segment can be referred to as __strand__.

## Section 
A morphological section is a list of connected segments between two branching points. 

> __Note__ In similar contexts, the section can be referred to as __branch__.

## Arbor 
A morphological arbor is a list of connected branches starting from the soma and terminating at one or multiple leaf sections. It has a similar structure to acyclic graphs or trees.
Arbors are classified into __apical dendrites__ (in green), __basal dendrites__ (in red) and __axons__ (in blue).

<p align="center">
  <img src="images/modules/analysis_kernels/arbors.png" width=700>
</p>

> __Note__ In similar contexts, the arbor can be referred to as __neurite__ or __tree__.

# Soma Kernels 

## Soma Centroid 
The Cartesian center of the soma. This point is by default located at the origin, unless otherwise specified. 

> __Note__ To avoid any mesh reconstruction artifacts, _NeuroMorphoVis_ by default shifts any morphologies that are not centered at the origin back to the origin.  

## Soma Radius (Reported) 
The radius of the soma as reported in the morphology file in μm.

## Soma Minimum Radius 
The minimum radius of the soma as based on the reported profile points and the root samples of all the connected arbors (or stems).

## Soma Maximum Radius 
The maximum radius of the soma as based on the reported profile points and the root samples of all the connected arbors (or stems).

## Soma Average Radius 
The average radius of the soma as based on the reported profile points and the root samples of all the connected arbors (or stems).

## Soma Surface Area (Reported)
The approximate surface area of the soma based on the reported radius in the morphology file in μm².

## Soma Volume (Reported)
The approximate volume of the soma based on the reported radius in the morphology file in in μm³.

## Number of Soma Profile Points 
Number of profile points of the soma as reported in the morphology file.

# Branches Kernels

THe branching kernels are applied __recursively__ on the entire morphology skeleton, but some of thre results are reported for the __morphology__ and __per arbor__.

## Morphology Bounding Box
We summarize the morphology bounding box by 
+ __BBox PMin__: The pMin of the bounding box.
+ __BBox PMin__:The pMax of the bounding box.
+ __BBox Center__:The center of the bounding box.
+ __BBox Bounds__:The dimensions of the bounding box.

Note that the width, height, depth of the morphology bounds are computed along the X, Y and Z axes respectively.  

### Front View
This plot shows an orthographic projection of the front view (XY) of the neuron. 

<p align="center">
<img src="images/modules/analysis/front.png" width=550>
</p>

### Side View 

This plot shows an orthographic projection of the side view (ZY) of the neuron. 

<p align="center">
<img src="images/modules/analysis/side.png" width=550>
</p>


### Top View 

This plot shows an orthographic projection of the top view (XZ) of the neuron. 

<p align="center">
<img src="images/modules/analysis/top.png" width=550>
</p>


### Dendrogram 

This plot shows the dendrogram of the neuron. The color codes reflect each arbor in the neuron as shown in the projections.

<p align="center">
<img src="images/modules/analysis/dendrogram.png" width=550>
</p>

## General Kernels 

### Number of Samples 
The total number of samples (or digitized points) in the morphology or per arbor. 

<p align="center">
  <img src="images/modules/analysis_kernels/samples_per_arbor.jpeg" width=800>
</p>

### Number of Segments 
The total number of segments (or strands) in the morphology or per arbor. The number of segment is simply less than the number of samples by one. 

<p align="center">
  <img src="images/modules/analysis/segments.jpeg" width=600>
</p>

### Number of Sections 
The total number of sections (or branches) in the morphology or per arbor. The following neuron has seven sections. 

<p align="center">
  <img src="images/modules/analysis_kernels/sections_per_arbor.jpeg" width=800>
</p>

### Apical Dendrites 
The total number of apical dendrites in the morphology. Normally, an excitatory neuronal morphology has a single apical dendrite, but we explicitly added this parameter in case the morphology has more than one. The following neuron has an apical dendrite colored in green. The other arbors are faded. 

<p align="center">
  <img src="images/modules/analysis_kernels/apical.png" width=200>
</p>

### Basal Dendrites 
The total number of basal dendrites in the morphology. The following neuron has six basal dendrites colored in red. The other arbors are faded. 

<p align="center">
  <img src="images/modules/analysis_kernels/basals.png" width=200>
</p>

### Axons
The total number of axons in the morphology. Normally, a neuronal morphology has a single axon, but we explicitly added this parameter in case the morphology has more than one or has no axon reconstructed. The following neuron has an axon colored in blue. The other arbors are faded. 

<p align="center">
  <img src="images/modules/analysis_kernels/axon.png" width=200>
</p>

### Number of Neurites (Arbors)
The total number of the arbors (independent trees) in the morphology whether connected to the soma or not. This is the sum of the apical dendrites, basal dendrites and axons in the morphology. The following neuron has eight arbors. 

<p align="center">
  <img src="images/modules/analysis/stems.jpeg" width=600>
</p>

### Number of Stems 
The number of arbors (branches) that emanate directly from the soma. Each stem is basically an independent subtree of branches. For example, the morphology shown in the following image has __seven__ stems.

<p align="center">
  <img src="images/modules/analysis/stems.jpeg" width=600>
</p>

### Number of Tips (Terminal Tips)
The total number number of terminal tips (samples terminating leaf nodes in the graph) in the morphology or per arbor. The following neuron has 13 terminal tips.

<p align="center">
  <img src="images/modules/analysis_kernels/terminal_tips.jpeg" width=800>
</p>


### Number of Bifurcations 
The total number of bifurcations (or sections with two children) in the morphology or per arbor. The following neuron has only two bifurcations.

<p align="center">
  <img src="images/modules/analysis_kernels/bifurcations_per_arbor.jpeg" width=800>
</p>

### Number of Trifurcations 
The total number of trifurcations (or sections with three children) in the morphology or per arbor. Trifurcations are not common, but they exist in some morphologies.  

### Maximum Branching Order 
The maximum branching order of all the arbors in the morphology or per arbor. 

<p align="center">
  <img src="images/modules/analysis_kernels/branching_order_per_arbor.jpeg" width=800>
</p>

### Contraction 

<p align="center">
  <img src="images/modules/analysis_kernels/contraction.jpeg" width=800>
</p>

### Maximum Path Distance 
The maximum distance along an arbor from its root sample to its most far leaf in the morphology. 

## Samples Kernels 

### Minimum Number of Samples per Section
The lowest number of samples a section has in the morphology or per arbor.

### Maximum Number of Samples per Section
The largest number of samples a section has in the morphology or per arbor.

### Average Number of Samples per Section
The average number of samples a section has in the morphology or per arbor.

### Minimum Sample Radius 
The radius of the smallest sample in the morphology or per arbor.

### Maximum Sample Radius 
The radius of the largest sample in the morphology or per arbor.

### Average Sample Radius 
The avaerage radius of all the samples sample in the morphology or per arbor.

### Burke Taper
The Burke taper range per arbor.

<p align="center">
  <img src="images/modules/analysis_kernels/burke_taper.jpeg" width=800>
</p>

### Daughter Ratio 

<p align="center">
  <img src="images/modules/analysis_kernels/daughter_ratio.jpeg" width=800>
</p>

### Parent Daughter Ratio 

<p align="center">
  <img src="images/modules/analysis_kernels/parent_daughter_ratio.jpeg" width=800>
</p>



## Angles Kernels 

### Local Bifurcation Angles 
The local bifurcation angle is computed from the first two samples along the section. We compute the minimum, maximum and average local bifurcation angles in the morphology or per arbor.

<p align="center">
  <img src="images/modules/analysis_kernels/local_bifurcation_angle.jpeg" width=800>
</p>

### Global Bifurcation Angles
The global bifurcation angle is computed from the first and last samples of the section. We compute the minimum, maximum and average global bifurcation angles in the morphology or per arbor.

<p align="center">
  <img src="images/modules/analysis_kernels/global_bifurcation_angle.jpeg" width=800>
</p>


## Length Kernels 

<p align="center">
  <img src="images/modules/analysis_kernels/analysis_length.jpeg" width=800>
</p>

### Length 
The aggregate length of all the sections in the morphology or per arbor in μm.

### Minimum Section Length 
The length of the shortest section in the morphology or per arbor in μm.

### Maximum Section Length 
The length of the longest section in the morphology or per arbor in μm.

### Average Section Lenght 
The average section length in the morphology or per arbor in μm.

### Minimum Segment Length 
The length of the shortest segment in the morphology or per arbor in μm.

### Maximum Segment Length 
The length of the longest segment in the morphology or per arbor in μm.

### Average Segment Lenght
The average segment length in the morphology or per arbor in μm.



## Surface Area Kernels

<p align="center">
  <img src="images/modules/analysis_kernels/analysis_area.jpeg" width=800>
</p>

### Total Morphology Surface Area 
The total surface area of the morphology or per arbor in μm².

### Minimum Section Surface Area  
The surface area of the smallest section in the morphology or per arbor in μm².

### Maximum Section Surface Area 
The surface area of the largest section in the morphology or per arbor in μm².

### Average Section Surface Area  
The average section surface area in the morphology or per arbor in μm².

### Minimum Segment Surface Area  
The surface area of the smallest segment in the morphology or per arbor in μm².

### Maximum Segment Surface Area 
The surface area of the largest segment in the morphology or per arbor in μm².

### Average Segment Surface Area  
The average segment surface area in the morphology or per arbor in μm².

## Volume Kernels 

<p align="center">
  <img src="images/modules/analysis_kernels/analysis_volume.jpeg" width=800>
</p>

### Total Morphology Volume 
The total volume of the morphology or per arbor in μm³.

### Minimum Section Volume  
The volume of the smallest section in the morphology or per arbor in μm³.

### Maximum Section Volume 
The volume of the largest section in the morphology or per arbor in μm³.

### Average Section Volume  
The average section volume in the morphology or per arbor in μm³.

### Minimum Segment Volume
The volume of the smallest segment in the morphology or per arbor in μm³.

### Maximum Segment Volume  
The volume of the largest segment in the morphology or per arbor in μm³.

### Average Segment Volume 
The average segment volume in the morphology or per arbor in μm³.

### Artifacts 

### Number of Zero-radius Samples 
The total number of zero-radii samples (epsilon value 1e-3 or 1 nm) in the morphology or per arbor.

### Number of Zero-length Segments 
The total number of zero-length segments (or duplicate samples) or per arbor.

### Number of Short Sections 
The total number of short sections (length is smaller than the sum of the radii of the terminal samples). These short sections are causing artifacts in the mesh reconstruction process, so it is better to handle them before creating any meshes. 

> __Note__ We are adding new analysis functions to provide further analysis results on a continuous basis. If you have any questions, please contact us. 

> __Note__ <small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>The table of contents was generated automatically with markdown-toc.</a></i></small>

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


