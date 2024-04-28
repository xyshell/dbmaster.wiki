To onboard a data vendor, so that DBMaster knows how to get access to the data it provides. 

# 1. Create a vendor class under `dbmaster/vendor`

Take Binance crypto exchange as an example, sourced from [binance.py](https://github.com/xyshell/dbmaster/blob/main/dbmaster/vendor/binance.py)

```python
import pandas as pd
from dbmaster.vendor import VendorBase, KlineVendorBase

class Binance(KlineVendorBase):  # subclass KlineVendorBase for now

    @classmethod
    def get_kline(cls, **kwargs) -> pd.DataFrame:
        pass

    @classmethod
    def get_whatever(cls, **kwargs) -> pd.DataFrame:
        pass

    ...
``` 

A few things to explain:
- the vendor class has to be CamelCase, to be recognized by DBMaster
- it has to be named like `get_<catalog>`. In this case, `kline` is the catalog name. Stay with me for now, but read more at [Add a catalog](https://github.com/xyshell/dbmaster/wiki/Add-a-catalog)
- the purpose of `KlineVendorBase` (or the generic one `VendorBase` if you haven't mapped into any catalog yet) is an abstract base class. which enforces some method to be provided in the subclass, and registers it so that DBMaster knows: Oh, there's a vendor called `Binance` which provides a catalog called `kline`.
 