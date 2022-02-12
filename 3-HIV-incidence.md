The`CalcInc` class computes the annual HIV incidence rates in the HIV incidence rate in the AHRI surviellance area. Because of interval censoring, a seroconversion date has to be imputed between the latest HIV-negative test date and earliest HIV-positive test date. There are two methods for doing this, which does mid-point imputation or single random-point imputation. The former strategy is not recommended. For the latter methods, the seroconversion date is drawn from a uniform distribution bounded by these two dates. Further details can be found [here](https://academic.oup.com/ije/article/47/1/236/4079903}). 

Since the single random-point nethod is a probabilistic imputation strategy, a dataset has to be created, a date imputed for each censored interval, the data right-censored at the imputed date or latest HIV-negative date, and the person-time incidence rate calculated. To get the uncertainty of the estimates, this procedure should be repeated many times. Thus, this process is computationally expensive. The goal of this library is to mainly speed up the computation.  

The calculations are based on the approach described in the [R package epitools](http://127.0.0.1:16661/library/epitools/html/ageadjust.direct.html).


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

In the example below, I estimate the age adjusted incidence rate for females aged 16 to 49 using both imputation methods. To parallelize the calculations, I set the cores to 8 (this value is automatically calculated for you if you don't set it). For the single random-point method, the incidence rate will be computed from 10 imputed datasets. Only one dataset is used for the midpoint method (since this imputation strategy is  deterministic.) If the `verbose` argument is set to True, a progress bar is shown. An `inc_fem_16_49` method is created.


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

inc_fem_16_49 = CalcInc(args_fem)
mid_inc = inc_fem_16_49.inc_midpoint()
```

    Loading AHRI module



```python
rand_inc = inc_fem_16_49.inc_randpoint()
```

The `nsim`, `verbose` and `mcores` instance attributes can be reset.  


```python
inc_fem_16_49.nsim = 20
inc_fem_16_49.inc_randpoint()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year</th>
      <th>Rate</th>
      <th>SE</th>
      <th>LCI</th>
      <th>UCI</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2010</td>
      <td>0.023691</td>
      <td>0.005064</td>
      <td>0.013766</td>
      <td>0.033616</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2011</td>
      <td>0.032591</td>
      <td>0.003551</td>
      <td>0.025631</td>
      <td>0.039551</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2012</td>
      <td>0.053326</td>
      <td>0.004403</td>
      <td>0.034007</td>
      <td>0.072645</td>
    </tr>
    <tr>
      <th>3</th>
      <td>2013</td>
      <td>0.050626</td>
      <td>0.004030</td>
      <td>0.032942</td>
      <td>0.068310</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2014</td>
      <td>0.064808</td>
      <td>0.004415</td>
      <td>0.056154</td>
      <td>0.073462</td>
    </tr>
    <tr>
      <th>5</th>
      <td>2015</td>
      <td>0.040061</td>
      <td>0.003448</td>
      <td>0.024931</td>
      <td>0.055191</td>
    </tr>
    <tr>
      <th>6</th>
      <td>2016</td>
      <td>0.031841</td>
      <td>0.003075</td>
      <td>0.025814</td>
      <td>0.037868</td>
    </tr>
    <tr>
      <th>7</th>
      <td>2017</td>
      <td>0.034817</td>
      <td>0.003352</td>
      <td>0.028247</td>
      <td>0.041388</td>
    </tr>
    <tr>
      <th>8</th>
      <td>2018</td>
      <td>0.021775</td>
      <td>0.003083</td>
      <td>0.008247</td>
      <td>0.035303</td>
    </tr>
    <tr>
      <th>9</th>
      <td>2019</td>
      <td>0.019132</td>
      <td>0.006192</td>
      <td>0.006995</td>
      <td>0.031268</td>
    </tr>
  </tbody>
</table>
</div>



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
     'nsim',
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

Compared with its `R` [counterpart](https://github.com/vando026/ahri/wiki/5A-HIV-functions#crude-incidence), this python library is optimized for the incidence rate calculations. For example, for ~11,000 female repeat-testers aged 15--49 years between 2015 and 2019, the time taken for 300 simulations on my Dell laptop with 12 cores is less than 1.5 seconds. 


```python
args_fem = SetArgs(
    root = '/home/alain/Seafile/AHRI_Data/2020',
    years = np.arange(2005, 2020),
    age = {"Fem": [16, 49]},
    mcores = 12,
    nsim = 300, 
    verbose = True
)

inc_fem = CalcInc(args_fem)
%timeit -n 1 -r 3 inc_fem_16_49.inc_randpoint()
```

    1.42 s ± 184 ms per loop (mean ± std. dev. of 3 runs, 1 loop each)

