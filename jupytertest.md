```python
import ahri
from ahri.args import *
from ahri.read import Pickle
```


```python
path2020 = SetFiles('/home/alain/Seafile/AHRI_Data/2020')
path2020.hivfile
```




    '/home/alain/Seafile/AHRI_Data/2020/RD05-99 ACDIS HIV All.dta'




```python
data2020 = Pickle(paths = path2020)
```
