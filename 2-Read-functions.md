Reading in the data: the Pickle class
=====================================

In this document, I describe functions for reading in the .dta datasets,
writing them to .pkl, and loading them into memory. First, create an
instance from the `SetFiles` class, which sets the path to the datasets.
For example, the path to the 2020 .dta datasets is below:

``` python
from ahri.args import SetFiles
from ahri.read import Pickle
path2020 = SetFiles(root = '~/AHRI_Data/2020')
```

The `Pickle` class provides methods to read in single AHRI datasets. The
class takes the root path instance, reads in the data, does some basic
data processing, and harmonizes variable names for future merging. You
need only to run the specific method once, which will write the data.pkl
to the root/python subfolder. Create an instance from the `Pickle` class
as follows:

``` python
data2020 = Pickle(paths = path2020)
```

Reading the HIV data: the Pickle.hiv_dta method
-----------------------------------------------

To read in the `RD05-99 ACDIS HIV All.dta` dataset, use the `hiv_dta`
method.

``` python
data2020.hiv_dta()
```

The `hiv_dta` method takes two arguments: `drop_tasp` and `drop15less`.
The `drop15less` drops all HIV tests from participants less than 15
years of age, which is the default. The `hiv_dta` argument performs one
important task, which is to keep or drop observations from the
Treatment-as-Prevention (TasP) trial areas. In 2017, TasP areas to the
North of the PIP surveillance area were added to the datasets. I think
it is safe to drop TasP observations if your analysis includes data
prior to 2017. No-one has systematically studied the demographic and
health differences between the TasP and PIP surveillance areas. Decide
if you want to keep TasP observations or not at the very beginning, and
then move on with your analysis without worrying about it again.

Reading the Surveillance data: the Pickle.epi_dta method
--------------------------------------------------------

To read the large `SurveillanceEpisodes.dta` dataset, you run:

``` python
data2020.epi_dta()
```

The `epi_dta` alsp has a `drop_tasp` argument, which defaults to `True`.
The `SurveillanceEpisodes.dta` dataset is a bit overwhelming, so by
default the `epi_dta` keeps only variables related to migration (and one
or two others), for which this dataset is best suited. You can however
include addtional variables using the `addvars` argument, which must
take a list. For example, let’s say you are interested in adding the
employment variables, then:

``` python
data2020(addvars=["UnEmployment", "CurrentlyEmployed"])
```

Reading the Bounded Structures data: the Pickle.pip_dta method
--------------------------------------------------------------

We can read and load the `RD01-03 ACDIS BoundedStructures.dta` dataset
using the `pip_dta` method.

``` python
data2020.pip_dta()
```

Writing the data
================

After reading the data, the `Pickle` method will write a .pkl dataset to
a to a `python` subfolder on your `root` path. The write file paths are
attributes of a `SetFiles` instance and can be accessed with:

``` python
path2020.hiv_pkl
```

    ## '~/AHRI_Data/2020/python/ACDIS_HIV_All.pkl'

``` python
path2020.epi_pkl

# Or
```

    ## '~/AHRI_Data/2020/python/SurveillanceEpisodes.pkl'

``` python
path2020.show_pkl()
```

    ## ~/AHRI_Data/2020/python/ACDIS_HIV_All.pkl
    ## ~/AHRI_Data/2020/python/SurveillanceEpisodes.pkl
    ## ~/AHRI_Data/2020/python/ACDIS_PIP.pkl

If you wish, you can change the folder to which it writes:

``` python
path2020.hiv_pkl = "/home/alain/my_other_path"
```

Note, that your decision to drop TasP areas will be written to the .pkl
dataset, and this state will persist through all `ahri` methods that
call the `SetFiles.hiv_pkl` dataset. If you don’t want this, or if you
want to change it, do:

``` python
data2020.hiv_dta(drop_tasp = False)
```
