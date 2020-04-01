# Installation

_NeuroMorphoVis_ is mainly based on [Blender](https://www.blender.org/). Blender is a free software and can be downloaded from this [page](http://download.blender.org/release/). Blender is released under the GNU General Public License ([GPL](https://www.blender.org/about/license/), or “free software”).
The current version of _NeuroMorphoVis_ is compatible with the following Blender versions:

+ [Blender 2.79](http://download.blender.org/release/Blender2.79/)
+ [Blender 2.80](http://download.blender.org/release/Blender2.80/)
+ [Blender 2.81](http://download.blender.org/release/Blender2.81/)

_NeuroMorphoVis_ can be downloaded as a **binary archive** bundled within Blender that can be easily extracted and used without installing any further dependencies. The optional dependencies are already shipped within this archive using [pip](https://pypi.org/project/pip/) on each respective operating system.   

# Supported Platforms 
The current version of _NeuroMorphoVis_ (1.4) is supported for Blender 2.78, 2.79, 2.80 and 2.81, but we recommend using __at least__ Blender 2.80. The add-on has been tested on the following platforms:

* Ubuntu
* Red Hat
* macOSX 
* Windows 10



1. Download the [setup.py](https://raw.githubusercontent.com/BlueBrain/NeuroMorphoVis/master/setup.py) script. 

2. This script can be downloaded from the browser by clicking on the link and then __Save link as...__  


2. Change access permissions of the setup.py script as follows 

```bash
chmod +x setup.py 
```
3. Run the setup.py script and provide a valida directory where the artifacts will be installed. 
```bash
./setup.py --prefix=VALID_DIRECTORY --verbose 
```
Once done, change directory to this ```VALID_DIRECTORY``` as follows 
```bash
cd SOME_DIRECTORY/blender-neuromorphovis 
```

4. Run Blender from the terminal 
```bash
./blender
``` 

## Sample Morphologies 

To test the software, a set of sample morphology files (in SWC and H5 formats) are available to download from this [link](https://github.com/BlueBrain/NeuroMorphoVis/releases/download/v1.0.0/sample-morphologies.zip). Other SWC morphologies are available from [NeuroMorpho.org](http://neuromorpho.org/).

> __Note__ NeuroMorphoVis is mainly used to visuailze __neuronal morphologies__. Although it can be used to visualize astrocytes, the results might be incomplete.  