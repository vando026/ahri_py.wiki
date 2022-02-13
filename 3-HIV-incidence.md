The`CalcInc` class computes the annual HIV incidence rates in the AHRI surviellance area. Because of interval censoring, a seroconversion event has to be imputed between the latest HIV-negative and earliest HIV-positive test dates. The class provides two methods for this: mid-point imputation or single random-point imputation. The former method is not recommended. For the latter method, the seroconversion date is drawn from a uniform distribution bounded by the censoring interval. Further details can be found [here](https://academic.oup.com/ije/article/47/1/236/4079903}). 

Since the single random-point method is a probabilistic imputation strategy, a dataset has to be created, a date imputed for each censored interval, the data right-censored at the imputed date or latest HIV-negative date, and the person-time incidence rate calculated. To get the uncertainty of the estimates, this procedure should be repeated many times. This procedure is computationally expensive, and the goal of this library is to speed it up.  

The crude and age adjusted calculations are based on the approach described in the [R package epitools](http://127.0.0.1:16661/library/epitools/html/ageadjust.direct.html).


Class
<pre>
CalcInc(args = SetArgs())

    Parameter
        args : obj : An object from SetArgs().
</pre>

Methods


    inc_midpoint(age_adjust = True)

        Parameters: 
           age_adjust : bool : Adjust the incidence rates by age. 

    inc_randpoint(age_adjust = True)
    
        Parameters:
           age_adjust : bool : Adjust the incidence rates by age. 


Example

In the example below, I estimate the age adjusted incidence rate for females aged 16 to 49 using both imputation methods. To parallelize the calculations, I set the cores to 8 (this value is automatically calculated for you if you don't set it). For the single random-point method, the incidence rate is computed from 10 imputed datasets. Only one dataset is used for the midpoint method (since this imputation strategy is  deterministic.) If the `verbose` argument is set to True, a progress bar is shown. An `inc_fem_16_49` instance is created, from which the two imputation methods are called.


```python
from ahri.args import SetFiles, SetArgs
from ahri.calc import CalcInc
import numpy as np

args_fem = SetArgs(
    root = '/home/alain/Seafile/AHRI_Data/2020',
    years = np.arange(2010, 2020),
    age = {"Fem": [16, 49]},
    mcores = 8,
    nsim = 10, 
    verbose = False
)

# create instance
inc_fem_16_49 = CalcInc(args_fem)
# run midpoint imputation once
mid_inc = inc_fem_16_49.inc_midpoint()
# run random point imputation
rand_inc = inc_fem_16_49.inc_randpoint()
```

The `nsim`, `verbose` and `mcores` instance attributes can be reset for subsequent runs.  Below, I do the incidence calculations using 20 instead of 10 imputed datasets. You don't need to recreate the instance.


```python
inc_fem_16_49.nsim = 20
rand_inc2 = inc_fem_16_49.inc_randpoint()
```

## Age adjustment

The age adjustment is done according to the `agecat` instance attribute. By default, the bins are 5 years. 


```python
inc_fem_16_49.args.agecat
```




    array([16, 21, 26, 31, 36, 41, 46, 51])



The default age bins can be reset with user provided bins. You have to create a new instance from `SetArgs` since the population weights have to be recalculated from the data using the new bins. 


```python
args_fem.agecat = [16, 25, 35]
inc_fem_16_49_2 = CalcInc(args_fem)
inc_fem_16_49_2.args.agecat
```




    [16, 25, 35]



## Attributes

The class makes a number of attributes available. These can be seen with


```python
dir(inc_fem_16_49)[27:]
```




    ['args',
     'bdat',
     'do_rand_imp',
     'edat',
     'epi_dta',
     'get_epi',
     'get_hiv',
     'get_pip',
     'get_repeat_testers',
     'hdat',
     'hiv_dta',
     'idat',
     'inc_midpoint',
     'inc_randpoint',
     'pip_dta',
     'pop_n',
     'rtdat',
     'set_data',
     'set_epi',
     'set_hiv',
     'setpath',
     'show_pkl',
     'show_read']



`hdat` is the HIV test data; `edat` is the episodes dataset; `rtdat` is the repeat testers dataset; and `pop_n` are the weights used for adjusting the HIV incidence by age. 

## Profiling

The time profiles are on my Dell laptop with 12 cores for ~11,300 female repeat-testers (aged 15--49 years) between 2005 and 2019. Using the `getIncidence` function from the [ahri R library](https://github.com/vando026/ahri/wiki/5B-HIV-functions#putting-it-all-together), the time taken for 300 imputed datasets is ~4.5 minutes. Using the `inc_randpoint` method, the time taken is 9 seconds. 


```python
args_fem2 = SetArgs(
    root = '/home/alain/Seafile/AHRI_Data/2020',
    years = np.arange(2005, 2020),
    age = {"Fem": [16, 49]},
    mcores = 12,
    nsim = 300, 
    verbose = False
)

# create the instance
inc_fem2 = CalcInc(args_fem2)

# show # of repeat testers
inc_fem2.rtdat.shape[0]

```




    11315




```python
%timeit -n 1 -r 3 -o inc_fem2.inc_randpoint()
```

    8.66 s ± 610 ms per loop (mean ± std. dev. of 3 runs, 1 loop each)





    <TimeitResult : 8.66 s ± 610 ms per loop (mean ± std. dev. of 3 runs, 1 loop each)>




```python
import pkg_resources
vs = pkg_resources.get_distribution("ahri").version

f"This vignette was compiled with ahri version {vs}"
```




    'This vignette was compiled with ahri version 0.0.3'


