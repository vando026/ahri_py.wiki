There is a `CalcInc` class and several functions to calculate the HIV incidence rate in the AHRI surviellance area. Because of interval censoring, a seroconversion date has to be imputed between the latest HIV-negative test date and earliest HIV-positive test date. The serodate is drawn from a uniform distribution bounded by these two dates. Further details can be found [here](https://academic.oup.com/ije/article/47/1/236/4079903}). 

Since this is a probabilistic imputation strategy, a dataset has to be created, a date imputed for each censored interval, the data right-censored at the imputed date or latest HIV-negative date, and the person-time incidence rate calculated. To get the uncertainty of the estimates, this procedure should be repeated many times. (You should therefore ignore the seroconversion date that is provided Surveillance,dta dataset.) Thus, this process is computationally expensive. The goal of this Python library is to mainly speed up the computation.  

Currently,  the `CalcInc` class can be used to estimate the HIV incidence rate with single-random point imputation.

<pre>
Class

    CalcInc(args = SetArgs())

Parameter
    args : obj : An object from SetArgs().
</pre>

Example

In the example below, I estimate the (crude) incidence rate for females aged 16 to 49. I select 8 cores, which are used by the multiprocessing library to run the computations in parallel. The incidence rate will be computed from 200 imputed datasets. Since the `verbose` argument is set to False, the progress bar will be suppressed (it doesn't play well on a Jupyter notebook). 


```python
from ahri.args import SetFiles, SetArgs
from ahri.hiv import CalcInc
import numpy as np

args_fem = SetArgs(
    paths = SetFiles('/home/alain/Seafile/AHRI_Data/2020'),
    years = np.arange(2010, 2020),
    age = {"Fem": [16, 49]},
    mcores = 8,
    nsim = 200, 
    verbose = False
)

inc_fem_16_49 = CalcInc(args_fem)
```

    
    


Compared with its `R` [counterpart](https://github.com/vando026/ahri/wiki/5A-HIV-functions#crude-incidence), the crude incidence calculation for men (aged 15--54) and women (aged 15--49) is much, much faster. For 500 imputed datasets, the time takes is around 4.2 seconds. 


```python
import timeit

print(timeit.timeit("CalcInc(args_all)", 
    setup = "from ahri.hiv import CalcInc; \
             from ahri.args import SetArgs, SetFiles; \
             args_all = SetArgs( \
                paths = SetFiles('/home/alain/Seafile/AHRI_Data/2020'), \
                nsim = 500, verbose = False)",
    number=10)/10)


```

    
    
    
    
    
    
    
    
    
    
    
    
    
    
    
    
    
    
    
    
    4.188530697200622


Other HIV incidence rate functions are under development.

To do:
- Get standard errors, confidence intervals for each annual estimate. 
- Calculate age adjusted incidence. 

