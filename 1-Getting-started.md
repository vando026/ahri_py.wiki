## Install the library

The `ahri` library is in development, and can be installed as follows:

1) Clone the github repo and cd into the repo directory:

<pre>
git clone git@github.com:vando026/ahri_py.git
cd ahri_py
</pre>

2) Create a python virtual environment in the ahri_py directory (see [here](https://python.land/virtual-environments/virtualenv) for details):

<pre>
python3 -m venv ahri_env
source ahri_env/bin/activate
</pre>

3) The last step is to build the library on your system and then install it. In the ahri_py directory:

<pre>
python3 -m pip install --upgrade build
python3 -m build
pip install . 
</pre>

Why not just pip install from PyPi? Because compiling the wheel (.whl) files for different os platforms is complicated and tedious (especially since there are cython.pyx files). Installation has only been tested on Linux Debian. 

## Request the AHRI standard production datasets

For the `ahri` library to work, you will need to request five standard production datasets from the [AHRI Data Centre]( https://www.ahri.org/research/#research-department ). For the 2020 release cycle, these standard production datasets are called: 

- RD05-99 ACDIS HIV All.dta

- SurveillanceEpisodes.dta

- RD03-99 ACDIS WGH ALL.dta

- RD04-99 ACDIS MGH ALL.dta

- RD01-03 ACDIS BoundedStructures.dta


## Folder structure


AHRI releases updates of the standard production .dta datasets annually, so it is important to agree
on a common folder structure.  A suggested folder structure is to create a root folder
with subfolders for the release year.  For example, the path to my root folder is
`/home/alain/Seafile/AHRI_Data`, and the folder structure looks like:


```
AHRI_Data
|
|--- 2018
|     RD05-99 ACDIS HIV All.dta
|     SurveillanceEpisodesExtended.dta
|     RD03-99 ACDIS WGH ALL.dta
|     RD04-99 ACDIS MGH ALL.dta
|     RD01-03 ACDIS BoundedStructures.dta
|---2019
|     RD05-99 ACDIS HIV All.dta
|     SurveillanceEpisodesExtended.dta
|     RD03-99 ACDIS WGH ALL.dta
|     RD04-99 ACDIS MGH ALL.dta
|     RD01-03 ACDIS BoundedStructures.dta
|---2020
|     RD05-99 ACDIS HIV All.dta
|     SurveillanceEpisodes.dta
|     RD03-99 ACDIS WGH ALL.dta
|     RD04-99 ACDIS MGH ALL.dta
|     RD01-03 ACDIS BoundedStructures.dta
```

So folder 2020 holds the datasets from the 2020 release year. Please make sure you are
putting the datasets in the proper release year folder. (Note that the dataset names
can change from year to year.)

## The SetArgs class

Once you have the standard AHRI datasets, the first thing to do is set the root path to these datasets using the `SetArgs` class, which is required. To get started, we create an instance of the `SetArgs` class with a root argument. In the example, below I set the root to the 2020 release datasets. The `SetArgs` automatically creates the relevant file paths to the .dta datasets, provided that your root argument is correct. 


```python
from ahri.args import SetArgs
data2020 = SetArgs(root = '/home/alain/Seafile/AHRI_Data/2020')
```

    Loading AHRI module


We can inspect the file paths to the .dta datasets using the `show_dta` method. You can inspect your own output to make sure the paths are correct. 


```python
data2020.show_dta()
```

    /home/alain/Seafile/AHRI_Data/2020/RD05-99 ACDIS HIV All.dta
    /home/alain/Seafile/AHRI_Data/2020/SurveillanceEpisodes.dta
    /home/alain/Seafile/AHRI_Data/2020/RD01-03 ACDIS BoundedStructures.dta
    /home/alain/Seafile/AHRI_Data/2020/RD04-99 ACDIS MGH ALL.dta
    /home/alain/Seafile/AHRI_Data/2020/RD03-99 ACDIS WGH ALL.dta


## Demo datasets 

The `ahri_py` library includes demo datasets that you can use in this quick start guide (and if you don't yet have access to the standard AHRI datasets). The demo datasets are in the `data` folder of the installed package. You can find this path and the names like so: 


```python
import os
import pkg_resources
import ahri
demo_path = pkg_resources.get_distribution("ahri").module_path
print(demo_path)
os.listdir(os.path.join(demo_path, "ahri/data"))
```

    /home/alain/Seafile/Programs/Python/library/ahri_dev/src





    ['RD05-99_ACDIS_HIV_Sample.dta',
     'ACDIS_BoundedStructures.pkl',
     'RD03-99_ACDIS_WGH_Sample.dta',
     'rtdat.pkl',
     'SurveillanceEpisodes_Sample.dta',
     'SurveillanceEpisodes.pkl',
     'ACDIS_HIV_All.pkl',
     'RD04-99_ACDIS_MGH_Sample.dta',
     'RD01-03_ACDIS_BS_Sample.dta']



Since the root path is different from the 2020 datasets, I create a new instance from the `SetArgs` class and set the root to the sample datasets than the default names. So we have to update the names as well. I do this using the `path_*` methods:



```python
import ahri
from ahri.args import SetFiles
demo_path = pkg_resources.get_distribution("ahri").module_path
demo_path = os.path.join(demo_path, "ahri/data")
demo = SetArgs(demo_path) 
demo.path_hiv_dta("RD05-99_ACDIS_HIV_Sample.dta")
demo.path_bst_dta("RD01-03_ACDIS_BS_Sample.dta")
demo.path_epi_dta("SurveillanceEpisodes_Sample.dta")
demo.path_wgh_dta("RD03-99_ACDIS_WGH_Sample.dta")
demo.path_mgh_dta("RD04-99_ACDIS_MGH_Sample.dta")

# Inspect paths
demo.show_dta()
```

    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD05-99_ACDIS_HIV_Sample.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/SurveillanceEpisodes_Sample.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD01-03_ACDIS_BS_Sample.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD04-99_ACDIS_MGH_Sample.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD03-99_ACDIS_WGH_Sample.dta


If you want to set the paths to the 2019 datasets (for example), you should instantiate a new instance using the same approach.


```python
data2019 = SetFiles(root = '/home/alain/Seafile/AHRI_Data/2019')
data2019.show_dta()
```

    /home/alain/Seafile/AHRI_Data/2019/RD05-99 ACDIS HIV All.dta
    /home/alain/Seafile/AHRI_Data/2019/SurveillanceEpisodes.dta
    /home/alain/Seafile/AHRI_Data/2019/RD01-03 ACDIS BoundedStructures.dta
    /home/alain/Seafile/AHRI_Data/2019/RD04-99 ACDIS MGH ALL.dta
    /home/alain/Seafile/AHRI_Data/2019/RD03-99 ACDIS WGH ALL.dta


The next vignettes show how to write the .dta datasets to python format (.pkl) and how to use the `SetArgs` arguments and the `DataProc` class to simplify and standardize the data transformations/analyses. 


```python
f"This vignette was compiled with ahri version {pkg_resources.get_distribution('ahri').version}"
```




    'This vignette was compiled with ahri version 0.0.3'


