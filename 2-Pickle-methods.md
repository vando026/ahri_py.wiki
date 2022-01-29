# The Pickle class: read and write methods

Here I describe the class and methods for reading in the .dta datasets and saving them to a Python pickle (.pkl) file. As described in Part 1, start by creating an instance from the
`SetFiles` class, which sets the path to the .dta datasets. On my system:


```python
from ahri.args import SetFiles
path2020 = SetFiles(root = '/home/alain/Seafile/AHRI_Data/2020')
```

    Loading AHRI module


The `Pickle` class provides methods to read in the Stata .dta files. The class also
does some basic data processing and harmonizes variable names for future merging. After reading the data, the `hiv_dta` method will also write a .pkl file to a subfolder called `python` on your `root` path. *You need to create this subfolder yourself.* If you dont, you will get an error message prompting you to do so. For example, on my system it is: '/home/alain/Seafile/AHRI_Data/2020/python'.  



Create an instance from the `Pickle` class as follows:


```python
from ahri.read import Pickle
data2020 = Pickle(paths = path2020)
```

## The Pickle.hiv_dta method
The `hiv_dta` method reads in the `RD05-99 ACDIS HIV All.dta` dataset. It also writes it to a .pkl file, and prints this path when done.


```python
hdat = data2020.hiv_dta(drop15less = True, drop_tasp = True)
```

    File saved to /home/alain/Seafile/AHRI_Data/2020/python/ACDIS_HIV_All.pkl
    


The method takes two arguments: `drop_tasp` and `drop15less`. `drop15less` drops
all HIV tests from participants less than 15 years of age, which is the default. The
`drop_tasp` argument keeps or drops observations from the Treatment-as-Prevention
(TasP) trial areas. In 2017, TasP areas to the North of the PIP surveillance area
were added to the datasets. I think it is safe to drop TasP observations if your
analysis includes data prior to 2017. No-one has systematically studied the demographic and health differences between the TasP and PIP surveillance areas. The .pkl file can be accessed with:




```python
path2020.hiv_pkl
```




    '/home/alain/Seafile/AHRI_Data/2020/python/ACDIS_HIV_All.pkl'



Note, that your decision to drop TasP areas will persist until you change it with another `hiv_dta` statement.

## The Pickle.epi_dta method
The `epi_dta` reads the large `SurveillanceEpisodes.dta` dataset. This dataset is large, approx. ~6 million rows. On my system it takes around 34 seconds to read the Surveillance .dta dataset. 


```python
edat = data2020.epi_dta(drop_tasp = True, addvars = None)
```

    Reading data, this may take time...
    File saved to /home/alain/Seafile/AHRI_Data/2020/python/SurveillanceEpisodes.pkl
    


The `epi_dta` method has a `drop_tasp` argument, which defaults to `True`. The
`SurveillanceEpisodes.dta` dataset is a bit overwhelming, so by default the `epi_dta`
keeps only variables related to migration (and one or two others), for which this
dataset is best suited. You can however include addtional variables using the
`addvars` argument, which must take a list. For example, you are interested
in adding the employment variables, then do:


```python
# code not run
# data2020.epi_dta(addvars=["CurrentEmployment", "EmploymentType"])
```

The `epi_dta` method writes a .pkl dataset to the following path:


```python
path2020.epi_pkl
```




    '/home/alain/Seafile/AHRI_Data/2020/python/SurveillanceEpisodes.pkl'



## The Pickle.pip_dta method
We can read and load the `RD01-03 ACDIS BoundedStructures.dta` dataset using the `pip_dta` method. 


```python
pdat = data2020.pip_dta()
```

    File saved to /home/alain/Seafile/AHRI_Data/2020/python/ACDIS_PIP.pkl
    


The primary use of this method is to identify which Bounded Structures (BSIntID) are in the
TasP areas so they can be dropped from the HIV and Surveillance datasets. 
