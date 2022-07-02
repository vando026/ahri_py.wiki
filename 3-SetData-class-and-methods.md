## The SetArgs class

The `SetArgs` class is at the heart of the `ahri` library. This is where you set the path to your datasets, as well as supply parameters that will standardize your data transformations and tailor the specific HIV incidence rates that you need.

For this vignette we will load the demo datasets that ship with this library. In the previous vignette, we saw how to use the `root` argument and then the `path_*` methods to set the paths to these datasets. I repeat this code for completeness. 



```python
# Create an instance to read the demo files
import os
import pkg_resources
from tabulate import tabulate
from ahri.args import SetArgs
from ahri.dataproc import DataProc, SetData
demo_path = pkg_resources.get_distribution("ahri").module_path
demo_path = os.path.join(demo_path, "ahri/data")
demo = SetArgs(demo_path)
demo.path_hiv_dta("RD05-99_ACDIS_HIV_Sample.dta")
demo.path_bst_dta("RD01-03_ACDIS_BS_Sample.dta")
demo.path_epi_dta("SurveillanceEpisodes_Sample.dta")
print("")
```

    Loading AHRI module
    


Let's say that we are interested in observations from 2008 to 2018 for men aged 15 to 54 years and women aged 15  to 49 years who live in the Southern areas. (In 2017, areas to the North of the surveillance area were added to the standard release datasets.) You supply these parameters to the `SetArgs` class like so:




```python
demo_args = SetArgs(demo_path, 
    years = [y for y in range(2008, 2019)], 
    age = {"Fem": [15, 49], "Mal": [15, 54]},
    drop_tasp = True)
```

You can access the attributes of the instance by doing so:


```python
demo_args.age
```




    {'Fem': [15, 49], 'Mal': [15, 54]}




```python
demo_args.years
```




    [2008, 2009, 2010, 2011, 2012, 2013, 2014, 2015, 2016, 2017, 2018]



The `SetArgs` will also create an age category which is a list of values. The defult is to take age categories of length 5 years from the min to max range of age.  


```python
demo_args.agecat
```




    array([15, 20, 25, 30, 35, 40, 45, 50, 55])



You can also update some the instance attributes by using the corresponding `update_*` methods. For example:


```python
demo_args.update_age({'Fem':[15, 40], 'Mal':[15, 45]})
```




    {'Fem': [15, 40], 'Mal': [15, 45]}




```python
demo_args.update_years([y for y in range(2010, 2017)])
```




    [2010, 2011, 2012, 2013, 2014, 2015, 2016]



If you update the length of the age categories (`ageby`), the `SetArgs` class will automatically update the instance attribute `age_cat` to reflect this change. 


```python
demo_args.update_ageby(10)
demo_args.agecat
```




    array([15, 25, 35, 45])



## SetData class

The `SetData` class handles the subsetting of the HIV and Surviellance datasets and also creates a repeat-testers dataset, which is used to estimate the HIV incidence rates. Repeat-testers are participants that have a first HIV-negative test result followed by a second valid HIV test result. You can instantiate the class by passing it a `SetArgs` instance.



```python
dat = SetData(demo_args)
```

We can access the `hiv_data` instance attribute of the HIV data which is subset by age, sex, and area.  


```python
print(tabulate(dat.hiv_data.head(), headers = 'keys', tablefmt = 'github'))
```

    |    |   IIntID |   BSIntID | VisitDate           | HIVResult   |   Female |   Age | HIVNegative         | HIVPositive         |   Year |   BirthYear |
    |----|----------|-----------|---------------------|-------------|----------|-------|---------------------|---------------------|--------|-------------|
    |  1 |      795 |     17843 | 2015-11-16 00:00:00 | Positive    |        1 |    31 | NaT                 | 2015-11-16 00:00:00 |   2015 |        1984 |
    |  2 |      800 |     17843 | 2016-11-16 00:00:00 | Negative    |        1 |    23 | 2016-11-16 00:00:00 | NaT                 |   2016 |        1993 |
    |  3 |     1356 |       nan | 2011-05-04 00:00:00 | Positive    |        0 |    27 | NaT                 | 2011-05-04 00:00:00 |   2011 |        1984 |
    |  4 |     1436 |     15588 | 2013-06-01 00:00:00 | Negative    |        0 |    15 | 2013-06-01 00:00:00 | NaT                 |   2013 |        1998 |
    |  5 |     1436 |     15588 | 2016-06-22 00:00:00 | Negative    |        0 |    18 | 2016-06-22 00:00:00 | NaT                 |   2016 |        1998 |


The `repeat_testers_data` is derived from the  `hiv_data` attribute, so the age, sex, and area settings are inherited.


```python
print(tabulate(dat.repeat_tester_data.head(), headers = 'keys', tablefmt = 'github'))
```

    |    |   IIntID |   Female | obs_start           | late_neg            | early_pos   |   sero_event |   BirthYear |   Age |
    |----|----------|----------|---------------------|---------------------|-------------|--------------|-------------|-------|
    |  0 |     1436 |        0 | 2013-06-01 00:00:00 | 2016-06-22 00:00:00 | NaT         |            0 |        1997 |    19 |


`epi_data` gives the instance attribute of the Surveillance data subset by the age, sex, and area arguments. 


```python
print(tabulate(dat.epi_data.head(), headers = 'keys', tablefmt = 'github'))
```

    |    |   IIntID |   BSIntID |   Female | ObservationStart    | ObservationEnd      |   Year |   Age | DoB                 |   BirthYear |
    |----|----------|-----------|----------|---------------------|---------------------|--------|-------|---------------------|-------------|
    | 18 |      795 |     17843 |        1 | 2014-04-12 00:00:00 | 2014-05-24 00:00:00 |   2014 |    29 | 1984-05-25 00:00:00 |        1984 |
    | 19 |      795 |     17843 |        1 | 2014-05-25 00:00:00 | 2014-10-07 00:00:00 |   2014 |    30 | 1984-05-25 00:00:00 |        1984 |
    | 20 |      795 |     17843 |        1 | 2014-10-08 00:00:00 | 2014-12-31 00:00:00 |   2014 |    30 | 1984-05-25 00:00:00 |        1984 |
    | 21 |      795 |     17843 |        1 | 2015-01-01 00:00:00 | 2015-05-24 00:00:00 |   2015 |    30 | 1984-05-25 00:00:00 |        1984 |
    | 22 |      795 |     17843 |        1 | 2015-05-25 00:00:00 | 2015-08-04 00:00:00 |   2015 |    31 | 1984-05-25 00:00:00 |        1984 |



```python
import pkg_resources
vs = pkg_resources.get_distribution("ahri").version

f"This vignette was compiled with ahri version {vs}"
```




    'This vignette was compiled with ahri version 0.0.3'


