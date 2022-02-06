# The DataProc class: read and write methods

The `DataProc` class provides methods to read in the Stata .dta files. It takes a single argument, which is an instance from the `SetArgs` class.  *You need to create this subfolder yourself.* If you dont, you will get an warning message prompting you to do so. On my system, the subfolder is: '/home/alain/Seafile/AHRI_Data/2020/python'. 

Class
<pre>
DataProc(args = SetArgs())
</pre>

Parameter
<pre>
args : obj : A SetArgs instance.
</pre>


Methods

<pre>
hiv_dta()

   Parameters: None

epi_dta(addvars = None)

   Parameters:
        addvars: list : Add variables to the subset of variables selected from the .dta dataset.

pip_dta()

    Parameters: None

get_hiv()
    Parameters: None
    
get_epi()
    Parameters: None
    
get_pip()
    Parameters: None
    
set_hiv(dat = None)

    Parameters:
        dat  : df : pandas dataframe. If None, get_hiv() is called. 
  
set_epi(dat = None)

    Parameters:
        dat  : df : pandas dataframe. If None, get_epi() is called.   

set_data(dat)

    Parameters:
        dat  : df : a pandas dataframe.

get_repeat_testers(dat = None)

    Parameters:
        dat  : df : pandas dataframe from either get_hiv or set_hiv.
 
</pre>
Example


```python
from ahri.args import SetArgs
from ahri.dataproc import DataProc
args2020 = SetArgs(root = '/home/alain/Seafile/AHRI_Data/2020')
data2020 = DataProc(args2020)
```

    Loading AHRI module


## The DataProc.hiv_dta method
The `hiv_dta` method reads in the `RD05-99 ACDIS HIV All.dta` dataset, writes it to a .pkl file, and prints this path when done. 


```python
hdat = data2020.hiv_dta()
```

    File saved to /home/alain/Seafile/AHRI_Data/2020/python/ACDIS_HIV_All.pkl
    


## The DataProc.epi_dta method
The `epi_dta` reads the large `SurveillanceEpisodes.dta` dataset. This dataset is large, approx. ~6 million rows and takes around 34 seconds to read on my system.  


```python
edat = data2020.epi_dta(addvars = None)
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

## The DataProc.pip_dta method
We can read and load the `RD01-03 ACDIS BoundedStructures.dta` dataset using the `pip_dta` method.  The primary function of this method is to identify which Bounded Structures (BSIntID) are in the
TasP areas. In 2017, TasP areas to the North of the PIP surveillance area were added to the datasets. I think it is safe to drop these Northern areas if your analysis includes data prior to 2017. No-one has systematically studied the demographic and health differences between the Southern (ACDIS) and Northern (TasP) surveillance areas. My preference is to drop the TasP observations. 


```python
pdat = data2020.pip_dta()
```

    File saved to /home/alain/Seafile/AHRI_Data/2020/python/ACDIS_PIP.pkl
    


##  Loading the pickle files

If they exist, the .pkl files can be quickly loaded into memory using the `get_hiv` and `get_epi` functions. The `epi_dat` method takes less than a second to load the large `SurveillanceEpisodes.pkl` datasets. 


```python
hdat = data2020.get_hiv()
edat = data2020.get_epi()
```

## Set data methods
The `DataProc` class provides several methods for subsetting the AHRI datasets, for example by year, sex, and age. The `SetArgs` class is useful for ensuring that the year, age, and sex criteria (and other values) are standard across the instance methods. For the 2020 release data, let's say that we only want to work with observations from years 2010 to 2015, and for young men and women aged 15  to 24 years. We pass these values to the `years` and `age` arguments:


```python
from ahri.args import SetArgs
from ahri.dataproc import DataProc
args_young = SetArgs(
    root = '/home/alain/Seafile/AHRI_Data/2020',
    years = [y for y in range(2010, 2016)], 
    age = {"Fem": [15, 24], "Mal": [15, 24]})
dat_young = DataProc(args_young)
```

## The DataProc.set_hiv method

The `set_hiv` method is used to subset the HIV data according to the attributes of the `SetArgs` instance. Using the `dat_young` instance from above:


```python
hdat = dat_young.get_hiv()
sdat = dat_young.set_hiv()
# Shows data for all HIV testers
print(hdat.shape)
# Shows data only for men and women aged 15-24 years
print(sdat.shape)
```

    (185243, 9)
    (21953, 9)


## The DataProc.set_epi method

The `set_epi` method is used to subset the Surveillance data according to the attributes of the `SetArgs` instance. Using the `dat_young` instance from above:


```python
edat = dat_young.get_epi()
esdat = dat_young.set_epi()
# Shows data for all HIV testers
print(edat.shape)
# Shows data only for men and women aged 15-24 years
print(esdat.shape)
```

    (6399800, 16)
    (492192, 16)


## The DataProc.get_repeat_testers method
This method creates a datasets of HIV repeat testers, who have a fist HIV negative test date followed by one or more valid HIV test dates.


```python
rtdat_young = dat_young.get_repeat_testers(sdat)
print(rtdat_young.shape)
```

    (5084, 6)

