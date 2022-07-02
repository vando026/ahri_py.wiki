## The SetArgs class

The `SetArgs` class is at the heart of the `ahri` library. This is where you set the path to your datasets, as well as supply parameters that will standardize your data transformations and tailor the specific HIV incidence rates that you need.


```python
# Create an instance to read the demo files
from tabulate import tabulate
from ahri.args import SetArgs
from ahri.dataproc import DataProc, SetData
root2020 = "/home/alain/Seafile/AHRI_Data/2020/"
```

    Loading AHRI module


Let's say that we are interested in observations from 2008 to 2018 for men aged 15 to 54 years and women aged 15  to 49 years who live in the Southern areas. (In 2017, areas to the North of the surveillance area were added to the standard release datasets.) You supply these parameters to the `SetArgs` class like so:




```python
demo_args = SetArgs(root2020, 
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

    |    |   IIntID |   BSIntID | VisitDate           | HIVResult   |   Female |   Age | HIVNegative   | HIVPositive         |   Year |   BirthYear |
    |----|----------|-----------|---------------------|-------------|----------|-------|---------------|---------------------|--------|-------------|
    |  0 |       23 |       nan | 2010-08-12 00:00:00 | Positive    |        0 |    38 | NaT           | 2010-08-12 00:00:00 |   2010 |        1972 |
    |  1 |       25 |      2830 | 2010-05-17 00:00:00 | Positive    |        0 |    30 | NaT           | 2010-05-17 00:00:00 |   2010 |        1980 |
    |  2 |       25 |      2830 | 2013-02-19 00:00:00 | Positive    |        0 |    33 | NaT           | 2013-02-19 00:00:00 |   2013 |        1980 |
    |  3 |       25 |      2830 | 2014-02-20 00:00:00 | Positive    |        0 |    34 | NaT           | 2014-02-20 00:00:00 |   2014 |        1980 |
    |  4 |       25 |      2830 | 2015-02-17 00:00:00 | Positive    |        0 |    35 | NaT           | 2015-02-17 00:00:00 |   2015 |        1980 |


The `repeat_testers_data` is derived from the  `hiv_data` attribute, so the age, sex, and area settings are inherited.


```python
print(tabulate(dat.repeat_tester_data.head(), headers = 'keys', tablefmt = 'github'))
```

    |    |   IIntID |   Female | obs_start           | late_neg            | early_pos   |   sero_event |   BirthYear |   Age |
    |----|----------|----------|---------------------|---------------------|-------------|--------------|-------------|-------|
    |  0 |       29 |        0 | 2011-06-02 00:00:00 | 2013-03-22 00:00:00 | NaT         |            0 |        1993 |    20 |
    |  1 |       30 |        0 | 2010-05-17 00:00:00 | 2011-05-21 00:00:00 | NaT         |            0 |        1985 |    26 |
    |  2 |       34 |        1 | 2011-07-28 00:00:00 | 2016-08-04 00:00:00 | NaT         |            0 |        1976 |    40 |
    |  3 |       36 |        0 | 2011-05-21 00:00:00 | 2013-03-23 00:00:00 | NaT         |            0 |        1993 |    20 |
    |  4 |       45 |        0 | 2010-09-11 00:00:00 | 2011-09-06 00:00:00 | NaT         |            0 |        1978 |    33 |


`epi_data` gives the instance attribute of the Surveillance data subset by the age, sex, and area arguments. 


```python
print(tabulate(dat.epi_data.head(), headers = 'keys', tablefmt = 'github'))
```

    |    |   IIntID |   BSIntID |   Female | ObservationStart    | ObservationEnd      |   Year |   Age | DoB                 |   BirthYear |
    |----|----------|-----------|----------|---------------------|---------------------|--------|-------|---------------------|-------------|
    |  0 |       15 |      8507 |        0 | 2012-06-30 00:00:00 | 2012-08-04 00:00:00 |   2012 |    34 | 1977-08-05 00:00:00 |        1977 |
    |  1 |       15 |      8507 |        0 | 2012-08-05 00:00:00 | 2012-12-31 00:00:00 |   2012 |    35 | 1977-08-05 00:00:00 |        1977 |
    |  2 |       15 |      8507 |        0 | 2013-01-01 00:00:00 | 2013-02-28 00:00:00 |   2013 |    35 | 1977-08-05 00:00:00 |        1977 |
    |  3 |       15 |      8507 |        0 | 2013-03-01 00:00:00 | 2013-08-04 00:00:00 |   2013 |    35 | 1977-08-05 00:00:00 |        1977 |
    |  4 |       15 |      8507 |        0 | 2013-08-05 00:00:00 | 2013-12-31 00:00:00 |   2013 |    36 | 1977-08-05 00:00:00 |        1977 |


## DataMethods class

The `SetData` class inherits from the `DataMethods` class, which makes several methods available for data transformations. For example, the  `get_repeat_testers` method which transforms the HIV dataset into the repeat-testers dataset.


```python
rt_data = dat.get_repeat_testers(dat.hiv_data)
print(tabulate(rt_data.head(), headers = 'keys', tablefmt = 'github'))
```

    |    |   IIntID |   Female | obs_start           | late_neg            | early_pos   |   sero_event |
    |----|----------|----------|---------------------|---------------------|-------------|--------------|
    |  4 |       29 |        0 | 2011-06-02 00:00:00 | 2013-03-22 00:00:00 | NaT         |            0 |
    |  5 |       30 |        0 | 2010-05-17 00:00:00 | 2011-05-21 00:00:00 | NaT         |            0 |
    |  7 |       34 |        1 | 2011-07-28 00:00:00 | 2016-08-04 00:00:00 | NaT         |            0 |
    |  8 |       36 |        0 | 2011-05-21 00:00:00 | 2013-03-23 00:00:00 | NaT         |            0 |
    | 11 |       45 |        0 | 2010-09-11 00:00:00 | 2011-09-06 00:00:00 | NaT         |            0 |


Another method is `get_pop_n` which gets the number of individuals by age and sex in the  total population. This method is used to calculate the age adjusted HIV incidence rates. 


```python
popn = dat.get_pop_n()
print(tabulate(popn.head(), headers = 'keys', tablefmt = 'github'))
```

    |    |   Year | AgeCat   |     N |
    |----|--------|----------|-------|
    |  0 |   2010 | [15, 25) | 26055 |
    |  1 |   2010 | [25, 35) | 16438 |
    |  2 |   2010 | [35, 45) |  7277 |
    |  3 |   2011 | [15, 25) | 25734 |
    |  4 |   2011 | [25, 35) | 16946 |



```python
import pkg_resources
vs = pkg_resources.get_distribution("ahri").version

f"This vignette was compiled with ahri version {vs}"
```




    'This vignette was compiled with ahri version 0.1.0'


