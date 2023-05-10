## Table of Contents 

- [Prerequisites](#prerequisites)
- [Installation Procedure](#installation-procedure)
- [Sample Morphologies](#sample-morphologies)
- [Navigation](#navigation)

# Prerequisites

To run the installation script, the following tools must be installed on your system: 

+ [Git](https://git-scm.com/) 
+ [Python 3](https://www.python.org/download/releases/3.0/)

# Installation Procedure 

_NeuroMorphoVis_ can be installed on __Linux__ and __macOSX__ as follows:

1. Download the [setup.py](https://raw.githubusercontent.com/BlueBrain/NeuroMorphoVis/master/setup.py) script. 

> From the __browser__, this script can be downloaded by clicking on the link and then __Save link as...__  

<p align="center">
	<img src="images/installation/script/save-as.png" width=400>
</p>

> On __Linux__, this script can be downloaded from the terminal as follows 
>```bash
> wget https://raw.githubusercontent.com/BlueBrain/NeuroMorphoVis/master/setup.py
>```

> On __macOSX__, this script can be downloaded from the terminal as follows
>```bash
> curl https://raw.githubusercontent.com/BlueBrain/NeuroMorphoVis/master/setup.py >setup.py .
>```

2. Change access permissions of the ```setup.py``` script to be able to execute it as follows 

```bash
chmod +x setup.py 
```

3. Run the ```setup.py``` script and provide a valid or existing directory where the artifacts will be downloaded and installed. 
```bash
./setup.py --prefix=VALID_DIRECTORY  --verbose
```

Users can select the version of Blender using the ```--blender-version``` option. 

```sh
--blender-version BLENDER_VERSION
                    Blender version. 2.79, 2.80, 3.0 or 3.5. By default it is 3.5.
```

4. Once done, change directory to this ```VALID_DIRECTORY``` as follows 
```bash
cd VALID_DIRECTORY/blender-neuromorphovis 
```

5. Run Blender from the terminal 
```bash
./blender
``` 

6. From the __Edit__ panel, open __Preferences__.
<p align="center">
	<img src="images/installation/script/preferences.png" width=600>
</p>

7. Go to the __Add-ons__ panel and load _NeuroMorphoVis_ from the list by checking the box: __3D View: NeuroMorphoVis__.
<p align="center">
	<img src="images/installation/script/add-ons.png" width=600>
</p>

8. Once loaded without errors, close the __Blender Pereferences__ window. 

9. If you click __N__, _NeuroMorphoVis_ panel will appear on the right side of Blender (in Blender 2.8). In Blender 2.79 or earlier, this panel will appear on the left side of Blender. 
<p align="center">
	<img src="images/installation/script/loading.png" width=350>
</p>


# Sample Morphologies 

To test the package, a set of sample morphology files (in SWC and H5 formats) are available to download from this [link](https://github.com/BlueBrain/NeuroMorphoVis/wiki/data/morphologies.zip). Other SWC morphologies are available from [NeuroMorpho.org](http://neuromorpho.org/).

> __Note__ NeuroMorphoVis is mainly used to visuailze __neuronal morphologies__. Although it can be used to visualize astrocytes, the results might be incomplete.  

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

