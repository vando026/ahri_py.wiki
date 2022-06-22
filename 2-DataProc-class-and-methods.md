# The DataProc class

The `DataProc` class provides various methods for reading, writing, and transforming the AHRI datasets. In this vignette, I will use the demo datasets that ship with this package, which makes it easier to follow if you do not yet have access to the AHRI datasets. (Note that if you have the standard AHRI datasets, you do not need to use the `path_*` update methods. The `ahri` library takes care of that for you.)

The `DataProc` class provides several methods for subsetting the AHRI datasets according to the year, age, and sex arguments passed to `SetArgs`. This is used to standardize the subsetting of datsets across the instance methods. The subsetting is done using the `set_data` method. 

In the example below, for the demo data, we select observations from 2010 to 2015, and for men and women aged 15  to 24 years. In addition, observations from the TasP areas are dropped using the `drop_tasp` argument, which is the default.  In 2017, TasP areas to the North of the PIP surveillance area were added to the standard release datasets. No-one has systematically studied the demographic and health differences between the Southern (ACDIS) and Northern (TasP) surveillance areas. I therefore think it is safe to drop these Northern areas if your analysis includes data prior to 2017. 



```python
# Create an instance to read the demo files
import os
import pkg_resources
from ahri.args import SetArgs
from ahri.dataproc import DataProc
demo_path = pkg_resources.get_distribution("ahri").module_path
demo_path = os.path.join(demo_path, "ahri/data")
demo = SetArgs(demo_path, 
    years = [y for y in range(2010, 2016)], 
    age = {"Fem": [15, 24], "Mal": [15, 24]},
    drop_tasp = True)
demo.path_hiv_dta("RD05-99_ACDIS_HIV_Sample.dta")
demo.path_bst_dta("RD01-03_ACDIS_BS_Sample.dta")
demo.path_epi_dta("SurveillanceEpisodes_Sample.dta")
demo.path_wgh_dta("RD03-99_ACDIS_WGH_Sample.dta")
demo.path_mgh_dta("RD04-99_ACDIS_MGH_Sample.dta")
demo.show_dta()
```

    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD05-99_ACDIS_HIV_Sample.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/SurveillanceEpisodes_Sample.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD01-03_ACDIS_BS_Sample.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD04-99_ACDIS_MGH_Sample.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD03-99_ACDIS_WGH_Sample.dta


Once you have set the paths and arguments, you can create an instance using the `DataProc` class.


```python
data = DataProc(demo)
```

## Read and write methods

You can use the `*_dta` methods to read in the standard AHRI .dta files (these are Stata files). It takes a single argument, which is an instance from the `SetArgs` class. You have to read the .dta datasets and write them to .pkl files only once. The .pkl file paths can be shown with the `show_pkl` method. 


```python
demo.show_pkl()
```

    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/ACDIS_HIV_All.pkl
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/SurveillanceEpisodes.pkl
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/ACDIS_BoundedStructures.pkl
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/ACDIS_MGH_ALL.pkl
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/ACDIS_WGH_ALL.pkl


###  The DataProc.hiv_dta method
The `hiv_dta` method reads in the `RD05-99 ACDIS HIV All.dta` dataset, writes it to a .pkl file, and prints this path when done. 


```python
hdat = data.hiv_dta()
```

    File saved to /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/ACDIS_HIV_All.pkl
    


### The DataProc.epi_dta method
The `epi_dta` reads the large `SurveillanceEpisodes.dta` dataset. This dataset is large, approx. ~6 million rows and takes around 34 seconds to read on my system.  


```python
edat = data.epi_dta(addvars = None)
```

    Reading data, this may take time...
    File saved to /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/SurveillanceEpisodes.pkl
    


The `SurveillanceEpisodes.dta` dataset is a bit overwhelming, so by default the `epi_dta`
keeps only variables related to demographics (age, sex, date of birth, bounded structure residence, etc). You can however include addtional variables using the
`addvars` argument, which must take a list. For example, you are interested
in adding the employment variables, then do:


```python
edat = data.epi_dta(addvars=["CurrentEmployment", "EmploymentType"])
```

    Reading data, this may take time...
    File saved to /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/SurveillanceEpisodes.pkl
    


### The DataProc.bst_dta method
We can read and load the `RD01-03 ACDIS BoundedStructures.dta` dataset using the `bst_dta` method.  The method returns a dataframe of the Bounded Structure ID (BSIntID) and area of the BSIntID. 


```python
pdat = data.bst_dta()
```

    File saved to /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/ACDIS_BoundedStructures.pkl
    


The `*_dta` methods need only to be run once for conversion to .pkl files. Thereafter, you can use the get methods to repeatedly load the .pkl files into memory, as described below. 

##  Loading the pickle files

If they exist, the .pkl files can be quickly loaded into memory using the `get_hiv` and `get_epi` functions. The `epi_dat` method takes less than a second to load the large `SurveillanceEpisodes.pkl` dataset. 


```python
hdat = data.get_hiv()
edat = data.get_epi()
```

## Set data methods


### The DataProc.set_hiv method

The `set_hiv` method is used to subset the HIV data according to the attributes of the `SetArgs` instance. Using the `dat_young` instance from above:


```python
hdat = data.get_hiv()
sdat = data.set_hiv()
# Shows data for all HIV testers
print(hdat.shape)
# Shows data only for men and women aged 15-24 years
print(sdat.shape)
```

    (14, 9)
    (1, 9)


## The DataProc.set_epi method

The `set_epi` method is used to subset the Surveillance data according to the attributes of the `SetArgs` instance. Using the `dat_young` instance from above:


```python
edat = data.get_epi()
esdat = data.set_epi()
# Shows data for all HIV testers
print(edat.shape)
# Shows data only for men and women aged 15-24 years
print(esdat.shape)
```

    (313, 10)
    (21, 10)


## The DataProc.get_repeat_testers method
This method creates a datasets of HIV repeat testers, who have a first HIV negative test date followed by one or more valid HIV test dates.


```python
rtdat = data.get_repeat_testers(sdat)
print(rtdat.shape)
```

    (0, 6)



```python
import pkg_resources
vs = pkg_resources.get_distribution("ahri").version

f"This vignette was compiled with ahri version {vs}"
```




    'This vignette was compiled with ahri version 0.0.3'


