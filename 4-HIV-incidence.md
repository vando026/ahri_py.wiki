## CalcInc class

The`CalcInc` class computes the annual HIV incidence rates in the AHRI surviellance area. Because of interval censoring, a seroconversion event has to be imputed between the latest HIV-negative and earliest HIV-positive test dates. The class provides two methods to do this: mid-point imputation or single random-point imputation. The former method is not recommended. For the latter method, the seroconversion date is drawn from a uniform distribution bounded by the censoring interval. Further details can be found [here](https://academic.oup.com/ije/article/47/1/236/4079903}). 

Since the single random-point method is a probabilistic imputation strategy, a dataset has to be created, a date imputed for each censored interval, the data right-censored at the imputed date or latest HIV-negative date, and the person-time incidence rate calculated. To get the uncertainty of the estimates, this procedure should be repeated many times. This procedure is computationally expensive, and the goal of this library is to speed it up.  

The crude and age adjusted calculations are based on the approach described in the [R package epitools](http://127.0.0.1:16661/library/epitools/html/ageadjust.direct.html).

In the example below, I estimate the age adjusted incidence rate for females aged 16 to 49 using both imputation methods. To parallelize the calculations, I set the cores to 8 (this value is automatically calculated for you if you don't set it). For the single random-point method, the incidence rate is computed from 10 imputed datasets. Only one dataset is used for the midpoint method (since this imputation strategy is  deterministic.) If the `verbose` argument is set to True, a progress bar is shown. An `inc_fem_16_49` instance is created, from which the two imputation methods are called.



```python
from ahri.args import SetFiles, SetArgs
from ahri.calc import CalcInc
from tabulate import tabulate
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

    Loading AHRI module



```python
print(tabulate(mid_inc, headers = 'keys', tablefmt = 'github'))
```

    |    |   Year |      Rate |         SE |          LCI |       UCI |
    |----|--------|-----------|------------|--------------|-----------|
    |  0 |   2010 | 0.0255272 | 0.00570401 |  0.000498539 | 0.0505558 |
    |  1 |   2011 | 0.0518655 | 0.00618471 |  0.0247276   | 0.0790035 |
    |  2 |   2012 | 0.0866021 | 0.00858274 |  0.0489419   | 0.124262  |
    |  3 |   2013 | 0.07284   | 0.00689142 |  0.0426011   | 0.103079  |
    |  4 |   2014 | 0.0945821 | 0.00756229 |  0.0613995   | 0.127765  |
    |  5 |   2015 | 0.0516931 | 0.00476368 |  0.0307906   | 0.0725957 |
    |  6 |   2016 | 0.0376087 | 0.00368542 |  0.0214374   | 0.05378   |
    |  7 |   2017 | 0.0445894 | 0.00438615 |  0.0253434   | 0.0638354 |
    |  8 |   2018 | 0.0294596 | 0.00431011 |  0.0105472   | 0.0483719 |
    |  9 |   2019 | 0.0318128 | 0.0106526  | -0.0149297   | 0.0785554 |



```python
print(tabulate(rand_inc, headers = 'keys', tablefmt = 'github'))
```

    |    |   Year |      Rate |         SE |          LCI |       UCI |
    |----|--------|-----------|------------|--------------|-----------|
    |  0 |   2010 | 0.0255272 | 0.00570401 |  0.000498539 | 0.0505558 |
    |  1 |   2011 | 0.0518655 | 0.00618471 |  0.0397437   | 0.0639873 |
    |  2 |   2012 | 0.0866021 | 0.00858274 |  0.0489419   | 0.124262  |
    |  3 |   2013 | 0.07284   | 0.00689142 |  0.0426011   | 0.103079  |
    |  4 |   2014 | 0.0945821 | 0.00756229 |  0.0613995   | 0.127765  |
    |  5 |   2015 | 0.0516931 | 0.00476368 |  0.0307906   | 0.0725957 |
    |  6 |   2016 | 0.0376087 | 0.00368542 |  0.0214374   | 0.05378   |
    |  7 |   2017 | 0.0445894 | 0.00438615 |  0.0253434   | 0.0638354 |
    |  8 |   2018 | 0.0294596 | 0.00431011 |  0.0210119   | 0.0379072 |
    |  9 |   2019 | 0.0318128 | 0.0106526  | -0.0149297   | 0.0785554 |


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
```


```python
%timeit -n 1 -r 3 -o inc_fem2.inc_randpoint()
```

    6.85 s ± 94 ms per loop (mean ± std. dev. of 3 runs, 1 loop each)





    <TimeitResult : 6.85 s ± 94 ms per loop (mean ± std. dev. of 3 runs, 1 loop each)>




```python
import pkg_resources
vs = pkg_resources.get_distribution("ahri").version

f"This vignette was compiled with ahri version {vs}"
```




    'This vignette was compiled with ahri version 0.1.0'


