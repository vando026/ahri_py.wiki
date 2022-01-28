The Pickle class: read and write methods
========================================

Here I describe the class and methods for reading in the .dta datasets
and writing them to a Python pickle (.pkl) format. As described in Part
1, start by creating an instance from the `SetFiles` class, which sets
the path to the .dta datasets. As an example:

``` python
from ahri.args import SetFiles
path2020 = SetFiles(root = '~/AHRI_Data/2020')
```

The `Pickle` class provides methods to read in individual AHRI datasets.
The class also does some basic data processing and harmonizes variable
names for future merging. Create an instance from the `Pickle` class as
follows:

``` python
from ahri.read import Pickle
data2020 = Pickle(paths = path2020)
```

The Pickle.hiv_dta method
-------------------------

The `hiv_dta` method reads in the `RD05-99 ACDIS HIV All.dta` dataset:

``` python
data2020.hiv_dta(drop15less = True, drop_tasp = True)
```

The method takes two arguments: `drop_tasp` and `drop15less`. The
`drop15less` drops all HIV tests from participants less than 15 years of
age, which is the default. The `drop_tasp` argument keeps or drops
observations from the Treatment-as-Prevention (TasP) trial areas. In
2017, TasP areas to the North of the PIP surveillance area were added to
the datasets. I think it is safe to drop TasP observations if your
analysis includes data prior to 2017. No-one has systematically studied
the demographic and health differences between the TasP and PIP
surveillance areas.

After reading the data, the `hiv_dta` method will also write a .pkl
dataset to a `python` subfolder on your `root` path. The write file
paths are attributes of a `SetFiles` instance and can be accessed with:
You need only to run the specific method once, which will write the .pkl
data to the root/python subfolder. Note, that your decision to drop TasP
areas will be written to the .pkl dataset, and this state will persist
through all `ahri` methods that call the `SetFiles.hiv_pkl` dataset. If
you don’t want this, or if you want to change it, do:

``` python
path2020.hiv_pkl
```

    ## '~/AHRI_Data/2020/python/ACDIS_HIV_All.pkl'

If you wish, you can change the folder to which it writes:

``` python
path2020.hiv_pkl = "/home/alain/my_other_path"
```

The Pickle.epi_dta method
-------------------------

The `epi_dta` reads the large `SurveillanceEpisodes.dta` dataset:

``` python
data2020.epi_dta(drop_tasp = True, addvars = None)
```

The `epi_dta` method has a `drop_tasp` argument, which defaults to
`True`. The `SurveillanceEpisodes.dta` dataset is a bit overwhelming, so
by default the `epi_dta` keeps only variables related to migration (and
one or two others), for which this dataset is best suited. You can
however include addtional variables using the `addvars` argument, which
must take a list. For example, let’s say you are interested in adding
the employment variables, then:

``` python
data2020.epi_dta(addvars=["UnEmployment", "CurrentlyEmployed"])
```

The `epi_dta` method writes a .pkl dataset to the following path:

``` python
path2020.epi_pkl
```

    ## '~/AHRI_Data/2020/python/SurveillanceEpisodes.pkl'

The Pickle.pip_dta method
-------------------------

We can read and load the `RD01-03 ACDIS BoundedStructures.dta` dataset
using the `pip_dta` method.

``` python
data2020.pip_dta()
```

The primary use of this method is to identify which Bounded Structures
are in the TasP areas so they can be dropped from the HIV and
Surveillance datasets.
