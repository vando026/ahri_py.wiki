## AHRI standard production datasets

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
|     --- python
|---2019
|     RD05-99 ACDIS HIV All.dta
|     SurveillanceEpisodesExtended.dta
|     RD03-99 ACDIS WGH ALL.dta
|     RD04-99 ACDIS MGH ALL.dta
|     RD01-03 ACDIS BoundedStructures.dta
|     --- python
|---2020
|     RD05-99 ACDIS HIV All.dta
|     SurveillanceEpisodes.dta
|     RD03-99 ACDIS WGH ALL.dta
|     RD04-99 ACDIS MGH ALL.dta
|     RD01-03 ACDIS BoundedStructures.dta
|     --- python
```

So folder 2020 holds the datasets from the 2020 release year. Please make sure you are
putting the datasets in the proper release year folder. (Note that the dataset names
can change from year to year.) **Please create a subfolder called python in each release year folder.** This where your Python pickle (.pkl) files will be saved. 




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

## Setting the file paths

The first thing to do is set the file paths to the AHRI datasets using the `SetArgs` class, which is required. To get started, we create an instance of the `SetArgs` class with a root argument. The root is the path to the release year of the AHRI datasets. 









```python
from ahri.args import SetArgs
args2020 = SetArgs(root = '/home/alain/Seafile/AHRI_Data/2020')
```

    Loading AHRI module


Behind the scenes, the file paths are set using the `SetFiles` class:

<pre>
Class

    SetFiles(root = "")

Parameter
    root : str : Root path to the folder of .dta datasets. 

Methods
    show_read : Shows the read paths to the .dta datasets. 
    show_pkl  : Shows the write paths to the .pkl files.
</pre>

You can inspect the paths that read the `stata.dta` files by printing out the
instance attribute. A warning will be issued if the python subfolder is not found. 


```python
print(args2020.hivfile)
print(args2020.epifile)
print(args2020.bsifile)
```

    /home/alain/Seafile/AHRI_Data/2020/RD05-99 ACDIS HIV All.dta
    /home/alain/Seafile/AHRI_Data/2020/SurveillanceEpisodes.dta
    /home/alain/Seafile/AHRI_Data/2020/RD01-03 ACDIS BoundedStructures.dta


The `SetArgs` class inherits the methods of the `SetFiles` class. Therefore, you can use the `show_read` and `show_pkl` methods to see the read and write file paths. 


```python
args2020.show_read()
```

    /home/alain/Seafile/AHRI_Data/2020/RD05-99 ACDIS HIV All.dta
    /home/alain/Seafile/AHRI_Data/2020/SurveillanceEpisodes.dta
    /home/alain/Seafile/AHRI_Data/2020/RD01-03 ACDIS BoundedStructures.dta



```python
args2020.show_pkl()
```

    /home/alain/Seafile/AHRI_Data/2020/python/ACDIS_HIV_All.pkl
    /home/alain/Seafile/AHRI_Data/2020/python/SurveillanceEpisodes.pkl
    /home/alain/Seafile/AHRI_Data/2020/python/ACDIS_PIP.pkl


## Changing to different release versions

If you want to read from the 2019 datasets (by example), you should instantiate a new instance of the `SetArgs` class. In the below case, I did not yet create the required python subfolder on my system (naughty), so a warning is raised. 


```python
args2019 = SetArgs(root = '~/Seafile/AHRI_Data/2019')
args2019.show_read()
```

    ahri: Warning! check if directory ~/Seafile/AHRI_Data/2019/python exists
    ~/Seafile/AHRI_Data/2019/RD05-99 ACDIS HIV All.dta
    ~/Seafile/AHRI_Data/2019/SurveillanceEpisodes.dta
    ~/Seafile/AHRI_Data/2019/RD01-03 ACDIS BoundedStructures.dta


## The SetArgs class
The SetArgs class is used to set and pass parameters to ahri functions.

Class
<pre>
SetArgs(root, years = np.arange(2005, 2020), age = {"Fem": [15, 49], "Mal": [15, 54]}, 
 agecat = None, ageby = 5, nsim = 1, impute_method = None, mcores = mp.cpu_count()) 
</pre>

Parameters:<br />
<pre>
root  : str  : the path to the release year folder with the AHRI datasets. 
years : list : keep only observations from the specified years. 
age   : dict : set the age ranges for males ("Mal") and females ("Fem").
agecat: list : a list of age intervals to great age groups.
ageby : int  : if agecat is None, then age categories are created using the min and max of age and the
               value for ageby.
nsim  : int  : number of imputations for the HIV seroconversion dates.
drop_tasp : bool : Drop observations from the Northern (TasP) areas.   
impute_method: str : type of imputation: random or mid.
mcores : int : number of cores to use for incidence rate estimation, uses the multiprocessing library to 
               select cores. 
verbose : bool : Show the progress bar. 
</pre> 

We have described the root argument. In the next vignettes, I describe usage of `SetArgs` in greater detail. 


```python
import pkg_resources
vs = pkg_resources.get_distribution("ahri").version

f"This vignette was compiled with ahri version {vs}"
```




    'This vignette was compiled with ahri version 0.0.3'




```python

```
