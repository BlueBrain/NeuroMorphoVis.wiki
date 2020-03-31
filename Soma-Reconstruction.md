# Introduction 



## User Interface 
<p align="center">
  <img src="images/modules/panels/soma-panel.png" width=800>
</p>

<p align="center">
  <img src="images/modules/panels/soma-panel-open.png" width=400>
</p>


## Soma Reconstruction Methods
This module provides two methods for reconstruction somata profiles: __MetaBalls__ and __SoftBody__. 
 
### MetaBalls 
The _MetaBalls_ method is used to reconstruct a rough estimate of the soma shape in real-time.
This approach is extremely fast compared to the _SoftBody_ method and can be extremely useful for creating large scale circuits with thousands of neurons.

<p align="center">
	<img src="images/modules/soma/soma-meta-balls.png" width=400>
</p>

#### MetaBalls Resolution 
<p align="center">
<img src="images/modules/soma/soma-meta-balls-0.125.png" width=200>
<img src="images/modules/soma/soma-meta-balls-0.25.png" width=200>
<img src="images/modules/soma/soma-meta-balls-0.5.png" width=200>
<img src="images/modules/soma/soma-meta-balls-0.75.png" width=200>
<img src="images/modules/soma/soma-meta-balls-1.0.png" width=200>
</p>

### SoftBody 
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
