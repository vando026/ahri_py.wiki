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

## Set the file paths

Once you have dowloaded the standard datasets, you need to declare a path to the datasets. You will use the `SetArgs` class to do this, which is described in greater detail throughout the vignettes.  The `verbose` argument tells `python` not to print out messages etc. 


```python
from ahri.args import SetArgs
# set the path to the 2020 AHRI datasets
args2020 = SetArgs(root = '/home/alain/Seafile/AHRI_Data/2020', 
    verbose = False)

```

Since the datasets are in a Stata (.dta) format, you also need to convert them into a python format (.pkl). You will use the `DataProc` class to do this, which takes the `SetArgs` instance (`args2020`) as an argument. The `proc_*` methods are used to read the HIV, Surveillance Episodes, and Bounded Structures .dta datasets to their corresponding .pkl files in the root folder. **You only need to do this step once.** 


```python
from ahri.dataproc import DataProc
# create an instance for the 2020 data
data2020 = DataProc(args2020)
# write the .dta files to .pkl format
hiv_data = data2020.proc_hiv_dta()
epi_data = data2020.proc_epi_dta()
bst_data = data2020.proc_bst_dta()
```

### Changing to a different release year
If you want to set the paths to the 2019 datasets (for example), you should make a new instance using the same approach.


```python
args2019 = SetArgs(root = '/home/alain/Seafile/AHRI_Data/2019')
data2019 = DataProc(args2019)
```

## Quick start HIV incidence calculations

If you have downloaded the AHRI .dta datasets to a folder as described above, you can use the code below to calculate the HIV incidence rate for women aged 15--49 years using single random-point imputation. The classes and methods used to produce the results are discussed in greater detail in the subsequent wiki pages.  


```python
from ahri.args import SetArgs
from ahri.dataproc import DataProc
from ahri.calc import CalcInc
from tabulate import tabulate

root2020 = "/home/alain/Seafile/AHRI_Data/2020/"
dfem = SetArgs(root = root2020,
    years = [y for y in range(2005, 2020)],
    age = {"Fem": [15, 49]},
    nsim = 3)
inc = CalcInc(dfem)
rand_inc = inc.inc_randpoint()
print(tabulate(rand_inc, headers = 'keys', tablefmt = 'github'))
```

    |    |   Year |      Rate |         SE |        LCI |       UCI |
    |----|--------|-----------|------------|------------|-----------|
    |  0 |   2005 | 0.0644827 | 0.0107037  | 0.0413769  | 0.0875884 |
    |  1 |   2006 | 0.0758617 | 0.0128487  | 0.0409288  | 0.110795  |
    |  2 |   2007 | 0.0781014 | 0.00840049 | 0.0611712  | 0.0950317 |
    |  3 |   2008 | 0.0880125 | 0.0114257  | 0.0625907  | 0.113434  |
    |  4 |   2009 | 0.0918898 | 0.0143211  | 0.0569709  | 0.126809  |
    |  5 |   2010 | 0.0945668 | 0.0127962  | 0.0661148  | 0.123019  |
    |  6 |   2011 | 0.089018  | 0.0103424  | 0.0678395  | 0.110197  |
    |  7 |   2012 | 0.102278  | 0.0173293  | 0.0593944  | 0.145162  |
    |  8 |   2013 | 0.0787087 | 0.00984835 | 0.0575049  | 0.0999126 |
    |  9 |   2014 | 0.0805475 | 0.00744    | 0.0659654  | 0.0951296 |
    | 10 |   2015 | 0.0589399 | 0.00872814 | 0.036335   | 0.0815447 |
    | 11 |   2016 | 0.046805  | 0.00461943 | 0.0374839  | 0.0561262 |
    | 12 |   2017 | 0.0428071 | 0.00589205 | 0.0292615  | 0.0563526 |
    | 13 |   2018 | 0.0373925 | 0.00526193 | 0.0267764  | 0.0480086 |
    | 14 |   2019 | 0.0315751 | 0.012149   | 0.00495132 | 0.0581989 |


## Demo datasets 

The `ahri_py` library includes demo datasets that you can use (or if you don't yet have access to the standard AHRI datasets). Please see the second vignette of the wiki pages for more details.


```python
import pkg_resources
f"This vignette was compiled with ahri version {pkg_resources.get_distribution('ahri').version}"
```




    'This vignette was compiled with ahri version 0.1.0'


