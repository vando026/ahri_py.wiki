# Setting the data 

There is one class for setting arguments and and several functions for subsetting the data. 
## The SetArgs class

The  `SetArgs` class is used to set and pass parameters to `ahri` functions. 

Class
<pre>
SetArgs(paths = SetFiles(), years = np.arange(2005, 2020), age = {"Fem": [15, 49], "Mal": [15, 54]}, 
 agecat = None, ageby = 5, nsim = 1, impute_method = None, mcores = mp.cpu_count()) 
</pre>
        
<br />
Parameters:<br />
<pre>
paths : obj  : an instance from the SetFiles() class. 
years : list : keep only observations from the specified years. 
age   : dict : set the age ranges for males ("Mal") and females ("Fem").
agecat: list : a list of age intervals to great age groups.
ageby : int  : if agecat is None, then age categories are created using the min and max of age and the
               value for ageby.
nsim  : int  : number of imputations for the HIV seroconversion dates.
impute_method: str : type of imputation: random or mid.
mcores : int : number of cores to use for incidence rate estimation, uses the multiprocessing library to 
               select cores. 
</pre> 

Example

 `SetArgs` is most useful when trying to set the data, for example, by year, sex, and age.
 We just set the arguments once, and use them for the relevant functions. Let's say we
 only want to work with observations from years 2010 to 2018 and for men and women aged 15
 to 49 years. We pass these conditions to the `years` and `age` arguments:


```python
from ahri.args import SetArgs, SetFiles
path2020 = SetFiles('~/Seafile/AHRI_Data/2020')
args = SetArgs(
    paths = path2020,
    years = [y for y in range(2010, 2019)], 
    age = {"Fem": [15, 49], "Mal": [15, 49]})
```

## The set_data function

The `set_data` function sets the year, age, and sex of the an input dataset according to the arguments. 

Function
<pre>
set_data(dat, args)
</pre>
Parameters
<pre>
dat  : pd.dataframe : a dataset from the 1get_hiv1 function.
args : obj          : the argument attributes from the SetArgs instance.
</pre>

Example


```python
from ahri.utils import get_hiv, set_data
fem_16_25 = SetArgs(paths = path2020, age = {"Fem": [16, 25]})
hdat = get_hiv(fem_16_25.paths.hiv_pkl)
hdat_fem = set_data(hdat, fem_16_25)
hdat_fem.Age.value_counts()
```




    16    4508
    17    4425
    18    4140
    19    3622
    20    3375
    21    2915
    22    2642
    23    2463
    24    2275
    25    2188
    Name: Age, dtype: int64



Function

> set_hiv(args, dat = None)

Parameters
>    args : obj       : object from SetArgs. <br>
>    dat  : dataframe : pandas dataframe fro get_hiv function. 

