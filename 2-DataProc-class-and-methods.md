## The SetArgs and DataProc class

The `DataProc` class works with the `SetArgs` class to read in the standard AHRI .dta datasets and write them to the corresponding .pkl files. 


### Demo datasets
The `SetArgs` class has been designed to simplify reading in the standard AHRI datasets. However, if you don't yet have the standard datasets, there are demo datasets that ship with the `ahri` module. The demo datasets are a good use case to show some of the `SetArgs` functionality. After installing the `ahri` module, you can find this path and the names of the demo datasets like so:


```python
import pkg_resources
demo_root = pkg_resources.resource_filename('ahri', 'data/')
print(demo_root)
```

    /home/alain/miniconda3/envs/ahri_dev/lib/python3.8/site-packages/ahri/data/


Now we have to tell `SetArgs` where the demo datasets are. We do this by creating a new instance using the root argument. 


```python
from ahri.args import SetArgs
demo_args = SetArgs(demo_root, verbose = False) 
```

The `SetArgs` class also provides the `update_*_dta` methods to update the dataset names. This update has to be done because the demo datasets names are different than the standard AHRI dataset names. I use the `show_dta_paths` to print out the root path and file names (useful for debugging). 


```python
demo_args.path_hiv_dta("RD05-99_ACDIS_HIV_Sample.dta")
demo_args.path_bst_dta("RD01-03_ACDIS_BS_Sample.dta")
demo_args.path_epi_dta("SurveillanceEpisodes_Sample.dta")

# Inspect paths
demo_args.show_dta_paths()
```

    /home/alain/miniconda3/envs/ahri_dev/lib/python3.8/site-packages/ahri/data/RD05-99_ACDIS_HIV_Sample.dta
    /home/alain/miniconda3/envs/ahri_dev/lib/python3.8/site-packages/ahri/data/SurveillanceEpisodes_Sample.dta
    /home/alain/miniconda3/envs/ahri_dev/lib/python3.8/site-packages/ahri/data/RD01-03_ACDIS_BS_Sample.dta
    /home/alain/miniconda3/envs/ahri_dev/lib/python3.8/site-packages/ahri/data/RD04-99 ACDIS MGH ALL.dta
    /home/alain/miniconda3/envs/ahri_dev/lib/python3.8/site-packages/ahri/data/RD03-99 ACDIS WGH ALL.dta


We are now ready to read the .dta files and write them to .pkl format. First, we pass the `SetArgs` instance as an argument to the `DataProc` class. We then create a `DataProc` instance and use the `proc_*` methods to read the .dta files and write the .pkl files. 


```python
from ahri.dataproc import DataProc
demo = DataProc(demo_args)
demo.proc_hiv_dta()
demo.proc_epi_dta()
demo.proc_bst_dta()
print("")
```

    


## The proc_*_dta methods

The `proc_*_dta` methods need  only to be run once for conversion to .pkl files. Below is quick summary of their features. 


###  The DataProc.proc_hiv_dta method
The `proc_hiv_dta` method reads in the `RD05-99 ACDIS HIV All.dta` dataset, writes it to a .pkl file, and prints this path when done if `SetArgs.verbose` is True. If you don't want to write the .pkl file and want to just load it to memory instead, you can do:


```python
hdat = demo.proc_hiv_dta(write_pkl = False)
from tabulate import tabulate
print(tabulate(hdat.head(), headers = 'keys', tablefmt = 'github'))
```

    |    |   IIntID |   BSIntID | VisitDate           | HIVResult   |   Female |   Age | HIVNegative         | HIVPositive         |   Year |
    |----|----------|-----------|---------------------|-------------|----------|-------|---------------------|---------------------|--------|
    |  0 |      740 |      9305 | 2007-05-20 00:00:00 | Negative    |        1 |    72 | 2007-05-20 00:00:00 | NaT                 |   2007 |
    |  4 |      740 |      9305 | 2017-10-01 00:00:00 | Negative    |        1 |    82 | 2017-10-01 00:00:00 | NaT                 |   2017 |
    | 21 |      795 |       616 | 2003-12-04 00:00:00 | Negative    |        1 |    19 | 2003-12-04 00:00:00 | NaT                 |   2003 |
    |  8 |      795 |       616 | 2006-08-17 00:00:00 | Negative    |        1 |    22 | 2006-08-17 00:00:00 | NaT                 |   2006 |
    | 13 |      795 |       616 | 2011-08-20 00:00:00 | Positive    |        1 |    27 | NaT                 | 2011-08-20 00:00:00 |   2011 |


### The DataProc.proc_epi_dta method
The `proc_epi_dta` reads the large `SurveillanceEpisodes.dta` dataset. This dataset is large, approx. ~6 million rows and takes around 34 seconds to read on my system.  


```python
epi_data = demo.proc_epi_dta(addvars = None)
```

The `SurveillanceEpisodes.dta` dataset is a bit overwhelming, so by default the `epi_dta`
keeps only variables related to demographics (age, sex, date of birth, bounded structure residence, etc). You can however include addtional variables using the
`addvars` argument, which must take a list. For example, you are interested
in adding the employment variables, then do:


```python
epi_data = demo.proc_epi_dta(addvars=["CurrentEmployment", "EmploymentType"], write_pkl = False)
print(tabulate(epi_data.head(), headers = 'keys', tablefmt = 'github'))
```

    |    |   IIntID |   BSIntID |   Female | ObservationStart    | ObservationEnd      |   Year |   Age | DoB                 |   CurrentEmployment | EmploymentType   |
    |----|----------|-----------|----------|---------------------|---------------------|--------|-------|---------------------|---------------------|------------------|
    |  0 |      740 |      9305 |        1 | 2000-01-01 00:00:00 | 2000-02-01 00:00:00 |   2000 |    64 | 1935-02-02 00:00:00 |                 nan | nan              |
    |  1 |      740 |      9305 |        1 | 2000-02-02 00:00:00 | 2000-02-20 00:00:00 |   2000 |    65 | 1935-02-02 00:00:00 |                 nan | nan              |
    |  2 |      740 |      9305 |        1 | 2000-02-21 00:00:00 | 2000-12-31 00:00:00 |   2000 |    65 | 1935-02-02 00:00:00 |                   3 | Employed         |
    |  3 |      740 |      9305 |        1 | 2001-01-01 00:00:00 | 2001-02-01 00:00:00 |   2001 |    65 | 1935-02-02 00:00:00 |                   3 | Employed         |
    |  4 |      740 |      9305 |        1 | 2001-02-02 00:00:00 | 2001-12-31 00:00:00 |   2001 |    66 | 1935-02-02 00:00:00 |                   3 | Employed         |


### The DataProc.bst_dta method
We can read and load the `RD01-03 ACDIS BoundedStructures.dta` dataset using the `proc_bst_dta` method.  The method returns a dataframe of the Bounded Structure ID (BSIntID) and area of the BSIntID. 


```python
bst_dat = demo.proc_bst_dta()
print(tabulate(bst_dat.head(), headers = 'keys', tablefmt = 'github'))
```

    |    |   BSIntID | PIPSA          | IsUrbanOrRural   |
    |----|-----------|----------------|------------------|
    |  0 |       616 | Northern PIPSA | Rural            |
    |  1 |      3455 | Southern PIPSA | Peri-Urban       |
    |  2 |      6496 | Southern PIPSA | Rural            |
    |  3 |      9305 | Southern PIPSA | Peri-Urban       |
    |  4 |     15588 | Southern PIPSA | Peri-Urban       |



```python
import pkg_resources
vs = pkg_resources.get_distribution("ahri").version

f"This vignette was compiled with ahri version {vs}"
```




    'This vignette was compiled with ahri version 0.1.0'


