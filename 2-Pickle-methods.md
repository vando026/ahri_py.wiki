# The Pickle class: read and write methods

The `Pickle` class provides methods to read in the Stata .dta files. The class also
does some basic data processing and harmonizes variable names for future merging. After reading the data, a method will write a .pkl file to a subfolder called `python` on your `root` path. *You need to create this subfolder yourself.* If you dont, you will get an error message prompting you to do so. For example, on my system it is: '/home/alain/Seafile/AHRI_Data/2020/python'. 




Class
<pre>
Pickle(paths = SetFiles())
</pre>

Parameter
<pre>
paths : str : the paths to the folder that contains the .dta datasets. Should be an instance of SetFiles().
</pre>

Methods

<pre>
hiv_dta(drop15less = True, drop_tasp = True)

<pre>
Parameters:
drop15less : boolean : drops all HIV tests from participants less than 15 years of age.
drop_tasp: boolean : drops all PIP areas.
</pre>
epi_dta(drop_tasp = True, addvars = None)
<pre>
Parameters:
drop_tasp: boolean : drops all PIP areas. 
addvars: list : add variables to the subset of variables selected from the .dta dataset.
</pre>
pip_dta()
<pre>
Parameters:
None
</pre>
</pre>
Example:


```python
from ahri.args import SetFiles
from ahri.read import Pickle
path2020 = SetFiles(root = '/home/alain/Seafile/AHRI_Data/2020')
data2020 = Pickle(paths = path2020)
```

    Loading AHRI module


## The Pickle.hiv_dta method
The `hiv_dta` method reads in the `RD05-99 ACDIS HIV All.dta` dataset. It also writes it to a .pkl file, and prints this path when done. In 2017, TasP areas to the North of the PIP surveillance area were added to the datasets. I think it is safe to drop TasP observations if your analysis includes data prior to 2017. No-one has systematically studied the demographic and health differences between the TasP and PIP surveillance areas. Note, that your decision to drop TasP observations will persist until you change it with another `hiv_dta` statement.


```python
hdat = data2020.hiv_dta(drop15less = True, drop_tasp = True)
```

    File saved to /home/alain/Seafile/AHRI_Data/2020/python/ACDIS_HIV_All.pkl
    


## The Pickle.epi_dta method
The `epi_dta` reads the large `SurveillanceEpisodes.dta` dataset. This dataset is large, approx. ~6 million rows. On my system it takes around 34 seconds to read the Surveillance .dta dataset. 


```python
edat = data2020.epi_dta(drop_tasp = True, addvars = None)
```

    Reading data, this may take time...
    File saved to /home/alain/Seafile/AHRI_Data/2020/python/SurveillanceEpisodes.pkl
    


The `SurveillanceEpisodes.dta` dataset is a bit overwhelming, so by default the `epi_dta`
keeps only variables related to migration (and one or two others), for which this
dataset is best suited. You can however include addtional variables using the
`addvars` argument, which must take a list. For example, you are interested
in adding the employment variables, then do:


```python
# code not run
# data2020.epi_dta(addvars=["CurrentEmployment", "EmploymentType"])
```

## The Pickle.pip_dta method
We can read and load the `RD01-03 ACDIS BoundedStructures.dta` dataset using the `pip_dta` method.  The primary use of this method is to identify which Bounded Structures (BSIntID) are in the
TasP areas so they can be dropped from the HIV and Surveillance datasets. 


```python
pdat = data2020.pip_dta()
```

    File saved to /home/alain/Seafile/AHRI_Data/2020/python/ACDIS_PIP.pkl
    


#  Loading the pickle files

If they exist, the .pkl files can be quickly loaded into memory using the `get_hiv` and `get_epi` functions. 

Function
<pre>
get_hiv(path = SetFiles().hiv_pkl)
</pre>

Parameter

<pre>
path : str : the file path to the .pkl file. This should be an attribute from the SetFiles.hiv_pkl class. 
</pre>

Function
<pre>
get_epi(path = SetFiles().epi_pkl)
</pre>

Parameter

<pre>
path : str : the file path to the .pkl file. This should be an attribute from the SetFiles.epi_pkl class. 
</pre>

Example



```python
from ahri.utils import get_hiv, get_epi

hiv_dat = get_hiv(path = path2020.hiv_pkl)
epi_dat = get_epi(path = path2020.epi_pkl)
```
