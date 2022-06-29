## The SetArgs class

The `SetArgs` class is at the heart of the `ahri` library. This is where you set the path to your datasets, as well as supply parameters that will standardize your data transformations and tailor the specific HIV incidence rates that you need.

Starting with the data transformations. For this example, we want observations from 2008 to 2018 for men aged 15 to 54 years and women aged 15  to 49 years. In addition, we drop all observations from the TasP areas.  (In 2017, TasP areas to the North of the surveillance area were added to the standard release datasets.)

We will again work with the demo datasets.In the previous vignette, we saw how to use the `root` argument to set the paths to these datasets. I repeat this code for completeness. 


```python
# Create an instance to read the demo files
import os
import pkg_resources
from ahri.args import SetArgs
from ahri.dataproc import DataProc, SetData
demo_path = pkg_resources.get_distribution("ahri").module_path
demo_path = os.path.join(demo_path, "ahri/data")
demo = SetArgs(demo_path, 
    years = [y for y in range(2008, 2019)], 
    age = {"Fem": [15, 49], "Mal": [15, 54]},
    drop_tasp = True)
demo.path_hiv_dta("RD05-99_ACDIS_HIV_Sample.dta")
demo.path_bst_dta("RD01-03_ACDIS_BS_Sample.dta")
demo.path_epi_dta("SurveillanceEpisodes_Sample.dta")
```

    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD05-99_ACDIS_HIV_Sample.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/SurveillanceEpisodes_Sample.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD01-03_ACDIS_BS_Sample.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD04-99 ACDIS MGH ALL.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD03-99 ACDIS WGH ALL.dta


## SetData class

Once you have set the arguments, you supply the instance as an argument to the `SetData` class. The class returns an instance attribute (`hiv_data`) of the HIV data subset by age, sex, and area. It also returns an instance attribute of the repeat testers dataset (called `repeat_testers_data`). Repeat-testers are participants that have a first HIV-negative test result followed by a second valid HIV test result. This dataset is used to estimate the HIV incidence rates. The `repeat_testers_data` is derived from the  `hiv_data` attribute, so the age, sex, and area settings are inherited. 



```python
dat = SetData(demo)
dat.hiv_data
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
      <th>IIntID</th>
      <th>BSIntID</th>
      <th>VisitDate</th>
      <th>HIVResult</th>
      <th>Female</th>
      <th>Age</th>
      <th>HIVNegative</th>
      <th>HIVPositive</th>
      <th>Year</th>
      <th>BirthYear</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>1</th>
      <td>795</td>
      <td>17843.0</td>
      <td>2015-11-16</td>
      <td>Positive</td>
      <td>1</td>
      <td>31</td>
      <td>NaT</td>
      <td>2015-11-16</td>
      <td>2015</td>
      <td>1984</td>
    </tr>
    <tr>
      <th>2</th>
      <td>795</td>
      <td>17843.0</td>
      <td>2017-09-16</td>
      <td>Positive</td>
      <td>1</td>
      <td>33</td>
      <td>NaT</td>
      <td>2017-09-16</td>
      <td>2017</td>
      <td>1984</td>
    </tr>
    <tr>
      <th>4</th>
      <td>800</td>
      <td>17843.0</td>
      <td>2016-11-16</td>
      <td>Negative</td>
      <td>1</td>
      <td>23</td>
      <td>2016-11-16</td>
      <td>NaT</td>
      <td>2016</td>
      <td>1993</td>
    </tr>
    <tr>
      <th>5</th>
      <td>1356</td>
      <td>NaN</td>
      <td>2011-05-04</td>
      <td>Positive</td>
      <td>0</td>
      <td>27</td>
      <td>NaT</td>
      <td>2011-05-04</td>
      <td>2011</td>
      <td>1984</td>
    </tr>
    <tr>
      <th>6</th>
      <td>1436</td>
      <td>15588.0</td>
      <td>2013-06-01</td>
      <td>Negative</td>
      <td>0</td>
      <td>15</td>
      <td>2013-06-01</td>
      <td>NaT</td>
      <td>2013</td>
      <td>1998</td>
    </tr>
    <tr>
      <th>7</th>
      <td>1436</td>
      <td>15588.0</td>
      <td>2016-06-22</td>
      <td>Negative</td>
      <td>0</td>
      <td>18</td>
      <td>2016-06-22</td>
      <td>NaT</td>
      <td>2016</td>
      <td>1998</td>
    </tr>
  </tbody>
</table>
</div>




```python
dat.repeat_tester_data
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
      <th>IIntID</th>
      <th>Female</th>
      <th>obs_start</th>
      <th>late_neg</th>
      <th>early_pos</th>
      <th>sero_event</th>
      <th>BirthYear</th>
      <th>Age</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1436</td>
      <td>0</td>
      <td>2013-06-01</td>
      <td>2016-06-22</td>
      <td>NaT</td>
      <td>0</td>
      <td>1997</td>
      <td>19</td>
    </tr>
  </tbody>
</table>
</div>



The `SetData` class also returns an instance attribute of the Surveillance dataset (called `epi_data`), which is also subset by the age, sex, and area arguments. 


```python
dat.epi_data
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
      <th>IIntID</th>
      <th>BSIntID</th>
      <th>Female</th>
      <th>ObservationStart</th>
      <th>ObservationEnd</th>
      <th>Year</th>
      <th>Age</th>
      <th>DoB</th>
      <th>BirthYear</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>25</th>
      <td>795</td>
      <td>17843</td>
      <td>1</td>
      <td>2014-04-12</td>
      <td>2014-05-24</td>
      <td>2014</td>
      <td>29</td>
      <td>1984-05-25</td>
      <td>1984</td>
    </tr>
    <tr>
      <th>26</th>
      <td>795</td>
      <td>17843</td>
      <td>1</td>
      <td>2014-05-25</td>
      <td>2014-10-07</td>
      <td>2014</td>
      <td>30</td>
      <td>1984-05-25</td>
      <td>1984</td>
    </tr>
    <tr>
      <th>27</th>
      <td>795</td>
      <td>17843</td>
      <td>1</td>
      <td>2014-10-08</td>
      <td>2014-12-31</td>
      <td>2014</td>
      <td>30</td>
      <td>1984-05-25</td>
      <td>1984</td>
    </tr>
    <tr>
      <th>28</th>
      <td>795</td>
      <td>17843</td>
      <td>1</td>
      <td>2015-01-01</td>
      <td>2015-05-24</td>
      <td>2015</td>
      <td>30</td>
      <td>1984-05-25</td>
      <td>1984</td>
    </tr>
    <tr>
      <th>29</th>
      <td>795</td>
      <td>17843</td>
      <td>1</td>
      <td>2015-05-25</td>
      <td>2015-08-04</td>
      <td>2015</td>
      <td>31</td>
      <td>1984-05-25</td>
      <td>1984</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>121</th>
      <td>1436</td>
      <td>15588</td>
      <td>0</td>
      <td>2016-01-01</td>
      <td>2016-06-30</td>
      <td>2016</td>
      <td>18</td>
      <td>1997-07-01</td>
      <td>1997</td>
    </tr>
    <tr>
      <th>122</th>
      <td>1436</td>
      <td>15588</td>
      <td>0</td>
      <td>2016-07-01</td>
      <td>2016-12-05</td>
      <td>2016</td>
      <td>19</td>
      <td>1997-07-01</td>
      <td>1997</td>
    </tr>
    <tr>
      <th>123</th>
      <td>1436</td>
      <td>15588</td>
      <td>0</td>
      <td>2016-12-06</td>
      <td>2016-12-31</td>
      <td>2016</td>
      <td>19</td>
      <td>1997-07-01</td>
      <td>1997</td>
    </tr>
    <tr>
      <th>124</th>
      <td>1436</td>
      <td>15588</td>
      <td>0</td>
      <td>2017-01-01</td>
      <td>2017-06-30</td>
      <td>2017</td>
      <td>19</td>
      <td>1997-07-01</td>
      <td>1997</td>
    </tr>
    <tr>
      <th>125</th>
      <td>1436</td>
      <td>15588</td>
      <td>0</td>
      <td>2017-07-01</td>
      <td>2017-12-31</td>
      <td>2017</td>
      <td>20</td>
      <td>1997-07-01</td>
      <td>1997</td>
    </tr>
  </tbody>
</table>
<p>76 rows × 9 columns</p>
</div>




```python
import pkg_resources
vs = pkg_resources.get_distribution("ahri").version

f"This vignette was compiled with ahri version {vs}"
```




    'This vignette was compiled with ahri version 0.0.3'


