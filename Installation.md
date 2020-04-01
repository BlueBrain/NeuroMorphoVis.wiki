# Installation

_NeuroMorphoVis_ can be installed on __Linux__ and __macOSX__ as follows:

1. Download the [setup.py](https://raw.githubusercontent.com/BlueBrain/NeuroMorphoVis/master/setup.py) script. 

2. This script can be downloaded from the browser by clicking on the link and then __Save link as...__  

<p align="center">
	<img src="images/installation/script/save-as.png" width=400>
</p>

> On __Linux__, this script can be downloaded from the terminal as follows 
>```bash
> wget https://raw.githubusercontent.com/BlueBrain/NeuroMorphoVis/master/setup.py
>```

> On __macOSX__, this script can be downloaded from the terminal as follows
>```bash
> curl https://raw.githubusercontent.com/BlueBrain/NeuroMorphoVis/master/setup.py
>```

3. Change access permissions of the setup.py script as follows 

```bash
chmod +x setup.py 
```

4. Run the setup.py script and provide a valida or existing directory where the artifacts will be downloaded and installed. 
```bash
./setup.py --prefix=VALID_DIRECTORY --verbose 
```

5. Once done, change directory to this ```VALID_DIRECTORY``` as follows 
```bash
cd VALID_DIRECTORY/blender-neuromorphovis 
```

6. Run Blender from the terminal 
```bash
./blender
``` 

## Sample Morphologies 

To test the software, a set of sample morphology files (in SWC and H5 formats) are available to download from this [link](https://github.com/BlueBrain/NeuroMorphoVis/releases/download/v1.0.0/sample-morphologies.zip). Other SWC morphologies are available from [NeuroMorpho.org](http://neuromorpho.org/).

> __Note__ NeuroMorphoVis is mainly used to visuailze __neuronal morphologies__. Although it can be used to visualize astrocytes, the results might be incomplete.  