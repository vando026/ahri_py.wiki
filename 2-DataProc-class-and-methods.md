## The SetArgs and DataProc class

The `DataProc` class works with the `SetArgs` class to read in the standard AHRI .dta datasets and write them to the corresponding .pkl files. 

The `SetArgs` class has lots of functionality, which I describe in the next vignettes, but for now I describe the methods relevant to the `DataProc` class. 

For this vignette, I will use the demo datasets that ship with this module. The demo datasets are in the `data` folder of the installed package. You can find this path and the names like so:


```python
import os
import pkg_resources
import ahri
demo_root = pkg_resources.get_distribution("ahri").module_path
# show the paths and file names
print(demo_root)
demo_path = os.path.join(demo_root, "ahri/data")
os.listdir(demo_path)
```

    Loading AHRI module
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src





    ['RD05-99_ACDIS_HIV_Sample.dta',
     'ACDIS_BoundedStructures.pkl',
     'RD03-99_ACDIS_WGH_Sample.dta',
     'rtdat.pkl',
     'SurveillanceEpisodes_Sample.dta',
     'SurveillanceEpisodes.pkl',
     'ACDIS_HIV_All.pkl',
     'RD04-99_ACDIS_MGH_Sample.dta',
     'RD01-03_ACDIS_BS_Sample.dta']



Given this root path, I create a new instance from the `SetArgs` class. I also update the datafile names using the `path_*` methods from the `DataProc` class. This update has to be done because the demo datasets have different names from the standard AHRI datasets. I use the `show_dta_paths` to print out the root path and file names (useful for debugging). 


```python
from ahri.args import SetFiles, SetArgs
# create instance
demo_args = SetArgs(demo_path, verbose = False) 
# Update to the demo file names
demo_args.path_hiv_dta("RD05-99_ACDIS_HIV_Sample.dta")
demo_args.path_bst_dta("RD01-03_ACDIS_BS_Sample.dta")
demo_args.path_epi_dta("SurveillanceEpisodes_Sample.dta")

# Inspect paths
demo_args.show_dta_paths()
```

    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD05-99_ACDIS_HIV_Sample.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/SurveillanceEpisodes_Sample.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD01-03_ACDIS_BS_Sample.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD04-99 ACDIS MGH ALL.dta
    /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/RD03-99 ACDIS WGH ALL.dta


We are now ready to read the .dta files and write them to .pkl format using the `proc_*` methods from the `DataProc` class. 


```python
from ahri.dataproc import DataProc
# write the .dta files to .pkl format
demo = DataProc(demo_args)
demo.proc_hiv_dta()
demo.proc_epi_dta()
demo.proc_bst_dta()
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
      <th>BSIntID</th>
      <th>PIPSA</th>
      <th>IsUrbanOrRural</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>616</td>
      <td>Northern PIPSA</td>
      <td>Rural</td>
    </tr>
    <tr>
      <th>1</th>
      <td>3455</td>
      <td>Southern PIPSA</td>
      <td>Peri-Urban</td>
    </tr>
    <tr>
      <th>2</th>
      <td>6496</td>
      <td>Southern PIPSA</td>
      <td>Rural</td>
    </tr>
    <tr>
      <th>3</th>
      <td>9305</td>
      <td>Southern PIPSA</td>
      <td>Peri-Urban</td>
    </tr>
    <tr>
      <th>4</th>
      <td>15588</td>
      <td>Southern PIPSA</td>
      <td>Peri-Urban</td>
    </tr>
    <tr>
      <th>5</th>
      <td>16563</td>
      <td>Southern PIPSA</td>
      <td>Rural</td>
    </tr>
    <tr>
      <th>6</th>
      <td>17843</td>
      <td>Southern PIPSA</td>
      <td>Rural</td>
    </tr>
  </tbody>
</table>
</div>



## The proc_* methods

The `proc_*` methods need  only to be run once for conversion to .pkl files. Below is quick summary of their features. 


###  The DataProc.proc_hiv_dta method
The `hiv_dta` method reads in the `RD05-99 ACDIS HIV All.dta` dataset, writes it to a .pkl file, and prints this path when done if `SetArgs.verbose` is True. 

### The DataProc.proc_epi_dta method
The `epi_dta` reads the large `SurveillanceEpisodes.dta` dataset. This dataset is large, approx. ~6 million rows and takes around 34 seconds to read on my system.  


```python
epi_data = demo.proc_epi_dta(addvars = None)
```

The `SurveillanceEpisodes.dta` dataset is a bit overwhelming, so by default the `epi_dta`
keeps only variables related to demographics (age, sex, date of birth, bounded structure residence, etc). You can however include addtional variables using the
`addvars` argument, which must take a list. For example, you are interested
in adding the employment variables, then do:


```python
epi_data = demo.proc_epi_dta(addvars=["CurrentEmployment", "EmploymentType"])
```

### The DataProc.bst_dta method
We can read and load the `RD01-03 ACDIS BoundedStructures.dta` dataset using the `bst_dta` method.  The method returns a dataframe of the Bounded Structure ID (BSIntID) and area of the BSIntID. 


```python
pdat = demo.proc_bst_dta()
```

    File saved to /home/alain/Seafile/Programs/Python/library/ahri_dev/src/ahri/data/ACDIS_BoundedStructures.pkl
    



```python
import pkg_resources
vs = pkg_resources.get_distribution("ahri").version

f"This vignette was compiled with ahri version {vs}"
```




    'This vignette was compiled with ahri version 0.0.3'


