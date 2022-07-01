## The SetArgs class

The `SetArgs` class is at the heart of the `ahri` library. This is where you set the path to your datasets, as well as supply parameters that will standardize your data transformations and tailor the specific HIV incidence rates that you need.

For this vignette we will load the demo datasets that ship with this library. In the previous vignette, we saw how to use the `root` argument to set the paths to these datasets. I repeat this code for completeness. 



```python
# Create an instance to read the demo files
import os
import pkg_resources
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
    


Let's say that we want to keep observations only from 2008 to 2018 for men aged 15 to 54 years and women aged 15  to 49 years. In addition, we drop all observations from the TasP areas. (In 2017, TasP areas to the North of the surveillance area were added to the standard release datasets.) You supply these parameters to the `SetArgs` class like so:




```python
demo_args = SetArgs(demo_path, 
    years = [y for y in range(2008, 2019)], 
    age = {"Fem": [15, 49], "Mal": [15, 54]},
    drop_tasp = True)
```

Once you have set the arguments, you supply the instance (`demo_args`) as an argument to the `SetData` class. The class returns an instance attribute (`hiv_data`) of the HIV data subset by age, sex, and area. It also returns an instance attribute of the repeat testers dataset (called `repeat_testers_data`). Repeat-testers are participants that have a first HIV-negative test result followed by a second valid HIV test result. This dataset is used to estimate the HIV incidence rates. The `repeat_testers_data` is derived from the  `hiv_data` attribute, so the age, sex, and area settings are inherited. 



```python
dat = SetData(demo)
# print out the hiv dataset
dat.hiv_data[0:5]
# print out the repeat tester dataset
# dat.repeat_tester_data
```




    array([[795, 17843.0, Timestamp('2015-11-16 00:00:00'), 'Positive', 1,
            31, NaT, Timestamp('2015-11-16 00:00:00'), 2015, 1984],
           [795, 17843.0, Timestamp('2017-09-16 00:00:00'), 'Positive', 1,
            33, NaT, Timestamp('2017-09-16 00:00:00'), 2017, 1984],
           [800, 17843.0, Timestamp('2016-11-16 00:00:00'), 'Negative', 1,
            23, Timestamp('2016-11-16 00:00:00'), NaT, 2016, 1993],
           [1356, 6496.0, Timestamp('2005-05-11 00:00:00'), 'Negative', 0,
            21, Timestamp('2005-05-11 00:00:00'), NaT, 2005, 1984],
           [1356, nan, Timestamp('2011-05-04 00:00:00'), 'Positive', 0, 27,
            NaT, Timestamp('2011-05-04 00:00:00'), 2011, 1984]], dtype=object)




```python
dat.hiv_data.Age.agg([min, max])
```




    min    15
    max    33
    Name: Age, dtype: int64



The `SetData` class also returns an instance attribute of the Surveillance dataset (called `epi_data`), which is also subset by the age, sex, and area arguments. 


```python
# print out the hiv dataset
# dat.epi_data
```


```python
import pkg_resources
vs = pkg_resources.get_distribution("ahri").version

f"This vignette was compiled with ahri version {vs}"
```




    'This vignette was compiled with ahri version 0.0.3'


