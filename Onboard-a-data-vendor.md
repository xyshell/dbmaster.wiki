To onboard a data vendor, so that DBMaster knows how to get access to the data it provides. 

# 1. Create a vendor class under `dbmaster/vendor`

Take Binance crypto exchange as an example:

```python
import pandas as pd
from dbmaster.vendor import VendorBase

class Binance(VendorBase):  # subclass VendorBase for now

    @classmethod
    def get_kline(cls, **kwargs) -> pd.DataFrame:
        pass

    @classmethod
    def get_whatever(cls, **kwargs) -> pd.DataFrame:
        pass

    ...
``` 

A few things to notice:
- the vendor class has to be CamelCase
- it has to be named like `get_xxx`
