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
- it has to be named like `get_<catalog>`. In this case, `kline` is the catalog name.
- the purpose of `KlineVendorBase` (or the generic one `VendorBase` if you haven't mapped into any catalog yet) is an abstract base class. which enforces some method to be provided in the subclass, and registers it so that DBMaster knows: Oh, there's a vendor called `Binance` which provides a catalog called `kline`.

# 2. Add or extend a catalog

Say we've already had `kline` catalog and `Binance` vendor, and you want to onboard a new vendor e.g. yahoo finance. You need to extend the existed `kline` by adding yahoo finance implementation at [kline.py](https://github.com/xyshell/dbmaster/blob/main/dbmaster/catalog/kline.py). In this case, check how `KlineBinance` is implemented in the file.

Or if you are adding some dataset that hasn't been categorized yet, you will need to create a new catalog (i.e. create a new py file, e.g. marketcap.py, returns.py, macro.py, etc)

Take `KlineBinance` as an example to illustrate how to create a datalog:

```python
import sqlalchemy as sa

engine = sa.create_engine(f"sqlite:///{config.catalog.kline.path}")  # db path specified in config.toml 
metadata = sa.MetaData()


class KlineBinance(CatalogBase):  # subclass from CatalogBase
    table = [
        sa.Table(
            f"kline_binace_{freq}",
            metadata,
            Column("Symbol", String, primary_key=True),
            Column("OpenTime", DateTime, primary_key=True),
            Column("CloseTime", DateTime),
            Column("Open", Float),
            Column("High", Float),
            Column("Low", Float),
            Column("Close", Float),
            Column("BaseVolume", Float),
            Column("QuoteVolume", Float),
        )
        for freq in BINANCE_KLINE_FREQ   # nothing but ['1d', '4h', '1h', '30m', '15m']
    ]  # define a list of tables by freq

    @classmethod
    def __initialize__(cls, engine=engine, metadata=metadata) -> None:
        cls.engine = engine
        cls.metadata = metadata

    @classmethod
    def get(cls, **kwarg) -> pd.DataFrame:  # how to get persisted dataset
        ...
        return df

    @classmethod
    def set(cls, df: pd.DataFrame, **kwargs) -> Any:  # how to save the data got from Binance.get_kline to database
        ...
        res = df.to_sql(table_name, con=engine, if_exists="append", index=False)
        logger.info(f"Inserted {res} rows.")

```

Explanation:
- a catalog class has to be **CamelCase**, and named by **CatalogVendor**. In this case, catalog is `Kline`, and vendor is `Binance`. Or you have to override the class property `name` and `vendor` defined in the base class `DatasetBase`（Which I don't recommend).
- a catalog might have one or more tables. So class property `table` takes in a singular or list of [sqlalchemy tables](https://docs.sqlalchemy.org/en/20/tutorial/metadata.html#setting-up-metadata-with-table-objects)
- `def __initialize__` is some boilerplate (bear with me and just copy it over). It allows the base class to create schemas under the hood when the catalog class is defined. Check `DatasetBase.__init_subclass__` if interested.
- `def get` is a getter function to get data from, for convenience. Check for example [test_kline.py](https://github.com/xyshell/dbmaster/blob/main/tests/test_kline.py). You can leave it empty if you don't need to get data in python.
- `def set` is important to make it right. It receives a `pd.DataFrame` from `vendor.get_catalog()` function, and tells DBMaster how to write it into the database.





 