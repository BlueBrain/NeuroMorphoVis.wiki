# Introduction 



# GUI 
<p align="center">
	<img src="images/modules/soma/soma-1.png" width=400>
</p>

<p align="center">
	<img src="images/modules/soma/soma-2.png" width=400>
</p>

## Soma Reconstruction Methods
This module provides two methods for reconstruction somata profiles: __MetaBalls__ and __SoftBody__. 
 
### MetaBalls 
The _MetaBalls_ method is used to reconstruct a rough estimate of the soma shape in real-time.
This approach is extremely fast compared to the _SoftBody_ method and can be extremely useful for creating large scale circuits with thousands of neurons.

<p align="center">
	<img src="images/modules/soma/soma-meta-balls.png" width=400>
</p>

### SoftBody 
The _SoftBody_ method uses a physically-based approach to reconstruct an accurate shape of the soma using the 
physics engine in Blender. This method takes few seconds to build the soma, but it is much more accurate than that created using the _MetaBalls_ method. Note that this method does not preserve the final volume of the reconstructed soma shape. It only creates a highly realistic shape of the soma mainly for machine learning purposes.

<p align="center">
	<img src="images/modules/soma/soma-soft-body.png" width=400>
</p>

# Configuration File 