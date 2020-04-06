# Overview 

- [Soma Kernels](#soma-kernels)
  * [Soma Reported Radius](#soma-reported-radius)
  * [Soma Minimum Radius](#soma-minimum-radius)
  * [Soma Maximum Radius](#soma-maximum-radius)
  * [Soma Average Radius](#soma-average-radius)
  * [Soma Surface Area](#soma-surface-area)
  * [Soma Volume](#soma-volume)
  * [Number of Profile Points](#number-of-profile-points)
- [Branches Kernels](#branches-kernels)
  * [Number of Profile Points](#number-of-profile-points-1)
  * [Morphology Bounding Box](#morphology-bounding-box)
  * [Number of Stems](#number-of-stems)
  * [Number of Bifurcations](#number-of-bifurcations)
  * [Number of Trifurcations](#number-of-trifurcations)
  * [Branch Type](#branch-type)
  * [Apical Dendrites](#apical-dendrites)
  * [Basal Dendrites](#basal-dendrites)
  * [Axons](#axons)
  * [Number of Neurites (Arbors)](#number-of-neurites--arbors-)
  * [Number of Tips (Terminal Tips)](#number-of-tips--terminal-tips-)
  * [Maximum Branching Order](#maximum-branching-order)
  * [Maximum Path Distance](#maximum-path-distance)
  * [Number of Samples per Section](#number-of-samples-per-section)
  * [Minimum Sample Radius](#minimum-sample-radius)
  * [Maximum Sample Radius](#maximum-sample-radius)
  * [Average Sample Radius](#average-sample-radius)
  * [Number of Zero-radius Samples](#number-of-zero-radius-samples)
  * [Local Bifurcation Angles](#local-bifurcation-angles)
  * [Global Bifurcation Angles](#global-bifurcation-angles)
  * [Total Morphology Length](#total-morphology-length)
  * [Minimum Section Length](#minimum-section-length)
  * [Maximum Section Length](#maximum-section-length)
  * [Average Section Lenght](#average-section-lenght)
  * [Number of Short Sections](#number-of-short-sections)
  * [Minimum Segment Length](#minimum-segment-length)
  * [Maximum Segment Length](#maximum-segment-length)
  * [Average Segment Lenght](#average-segment-lenght)
  * [Number of Zero-length Segments](#number-of-zero-length-segments)
  * [Total Morphology Surface Area](#total-morphology-surface-area)
  * [Minimum Section Surface Area](#minimum-section-surface-area)
  * [Maximum Section Surface Area](#maximum-section-surface-area)
  * [Average Section Surface Area](#average-section-surface-area)
  * [Minimum Segment Surface Area](#minimum-segment-surface-area)
  * [Maximum Segment Surface Area](#maximum-segment-surface-area)
  * [Average Segment Surface Area](#average-segment-surface-area)
  * [Total Morphology Volume](#total-morphology-volume)
  * [Minimum Section Volume](#minimum-section-volume)
  * [Maximum Section Volume](#maximum-section-volume)
  * [Average Section Volume](#average-section-volume)
  * [Minimum Segment Volume](#minimum-segment-volume)
  * [Maximum Segment Volume](#maximum-segment-volume)
  * [Average Segment Volume](#average-segment-volume)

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
Arbors are classified into __apical dendrites__, __basal dendrites__ and __axons__.

> __Note__ In similar contexts, the arbor can be referred to as __neurite__ or __tree__.

# Soma Kernels 

## Soma Centroid 
The Cartesian center of the soma> This point is by default located at the origin, unless otherwise specified. 

> __Note__ To avoid any mesh reconstruction artifact, __NeuroMorphoVis__ by default shifts any morphologies that are not centered at the origin back to the origin.  

## Soma Radius (Reported) 
The radius of the soma as reported in the morphology file in μm.

## Soma Minimum Radius 
The minimum radius of the soma as based on the reported profile points and the root samples of all the connected arbors (or stems).

## Soma Maximum Radius 
The maximum radius of the soma as based on the reported profile points and the root samples of all the connected arbors (or stems).

## Soma Average Radius 
The average radius of the soma as based on the reported profile points and the root samples of all the connected arbors (or stems).

## Soma Surface Area (Reported)
The approximate surface area of the soma based on the reported radius in the morphology file in μm³.

## Soma Volume 
The approximate volume of the soma based on the reported radius in the morphology file in μm².

## Number of Profile Points 
Number of profile points of the soma as reported in the morphology file.

# Branches Kernels 

## Morphology Bounding Box
We summarize the morphology bounding box by 
+ __BBox PMin__: The pMin of the bounding box.
+ __BBox PMin__:The pMax of the bounding box.
+ __BBox Center__:The center of the bounding box.
+ __BBox Bounds__:The dimensions of the bounding box.

Note that the width, height, depth of the morphology bounds are computed along the X, Y and Z axes respectively.  

## Number of Stems 
The number of arbors that emanate directly from the soma. Each stem is basically an independent subtree of branches. 

## Number of Sections 
The total number of sections (or branches) in the morphology. 

## Number of Bifurcations 
The total number of bifurcations in the morphology.

## Number of Trifurcations 
The total number of trifurcations (or sections with three children) in the morphology. 

## Branch Type 

## Apical Dendrites 
The total number of apical dendrites in the morphology. Normally, an excitatory neuronal morphology has a single apical dendrite, but we explicitly added this parameter in case the morphology has more than one. 

## Basal Dendrites 
The total number of basal dendrites in the morphology.

## Axons
The total number of axons in the morphology. Normally, a neuronal morphology has a single axon, but we explicitly added this parameter in case the morphology has more than one or has no axons reconstructed. 

## Number of Neurites (Arbors)
The total number of the arbors (independent trees) in the morphology whether connected to the soma or not'

## Number of Tips (Terminal Tips)
The total number number of terminal tips in the morphology. 

## Maximum Branching Order 
The maximum branching order of all the arbors in the morphology. 

## Maximum Path Distance 
The maximum distance along an arbor from its root sample to its most far leaf in the morphology. 

## Number of Samples 
The total number of samples (or digitized points) in the morphology.

## Minimum Number of Samples per Section
The lowest number of samples a section has.

## Maximum Number of Samples per Section
The largest number of samples a section has.

## Average Number of Samples per Section
The average number of samples a section has.

## Minimum Sample Radius 
The radius of the smallest sample in the morphology.

## Maximum Sample Radius 
The radius of the largest sample in the morphology.

## Average Sample Radius 
The avaerage radius of all the samples sample in the morphology.

## Number of Zero-radius Samples 
The total number of zero-radii samples (epsilon value 1e-3 or 1 nm) in the morphology.

## Local Bifurcation Angles 
The local bifurcation angle is computed from the first two samples along the section. 

## Global Bifurcation Angles
The global bifurcation angle is computed from the first and last samples of the section.

## Total Morphology Length 
The total length of the morophology branches.

## Minimum Section Length 
The length of the shortest section in the morphology.

## Maximum Section Length 
The length of the longest section in the morphology.

## Average Section Lenght 
The average section length in the morphology.

## Number of Short Sections 
The total number of short sections (length is smaller than the sum of the radii of the terminal samples).

## Minimum Segment Length 
The length of the shortest segment in the morphology.

## Maximum Segment Length 
The length of the longest segment in the morphology.

## Average Segment Lenght
The average segment length in the morphology.

## Number of Zero-length Segments 
The total number of zero-length segments (or duplicate samples).

## Total Morphology Surface Area 
The surface area of the morphology.

## Minimum Section Surface Area  
The surface area of the smallest section in the morphology.

## Maximum Section Surface Area 
The surface area of the largest section in the morphology.

## Average Section Surface Area  
The average section surface area in the morphology.

## Minimum Segment Surface Area  
The surface area of the smallest segment in the morphology.

## Maximum Segment Surface Area 
The surface area of the largest segment in the morphology.

## Average Segment Surface Area  
The average segment surface area in the morphology.

## Total Morphology Volume 
The volume of the morphology.

## Minimum Section Volume  
The volume of the smallest section in the morphology.

## Maximum Section Volume 
The volume of the largest section in the morphology.

## Average Section Volume  
The average section volume in the morphology.

## Minimum Segment Volume
The volume of the smallest segment in the morphology.

## Maximum Segment Volume  
The volume of the largest segment in the morphology.

## Average Segment Volume 
The average segment volume in the morphology.

> __Note__ We are adding new analysis functions to provide further analysis results on a continuous basis. If you have any questions, please contact us. 

> __Note__ <small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>The table of contents was generated automatically with markdown-toc.</a></i></small>
