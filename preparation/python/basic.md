# Basic

## Python

module vs package (module just one python class where as package is `__init__` with multi py files)  
PIP --> Python Installer Package - Way to install py package  
Interpreter, Compiler language, easy to learn, community support, 3rd party lib support, AI support, lightweight  
List[] & Set -> Mutable  
Tuple() (Immutable object)  
global (global variable  
`_var` (protected)  
`__var` (private and not available outside of class

- steeaming using generator
- generator gives lazy loading of data using yield
- pandas has in-build feature to load data files in chunks internally using yield only
- db instead of full data in memory - use cursor and buffering to avoid full network traffic, memory etc
- stream data to avoid memory over utilization
- streaming generator to stream data as an when needed
- Memory optimization on large file where streaming not possible due to calculation req
- dtypes - change if ids can fit as int32, int16 from default int64 in pandas
- try to partition the file (1gb instead of 20 gb) as parquet which is binary
- parquet file partition can also help read specific column - reduce network traffic, memory etc
- structure files like (e.g., date=2026-09/). If your calculation only cares about a specific month
- chunking + parallelism - use distributed parallalism for large data like pyspark or dask
- stream generator not possible - other option
- downsize integer/float to smallest safest like int64 to int32 etc
- partition - parquet - binary - partition pruning by selective column - folder by dates
- Dask/PySpark
- `data = (x * 2 for x in range(10_000_000))` (lazy generator loading)
- `data = tuple(x * 2 for x in range(10_000_000))` (tuple creation)
- `[...]` → list comprehension → eager
- `(...)` → generator expression → lazy
- `tuple(...)` → materializes tuple → eager
- NumPy is a library for fast math on large lists of numbers.
- A normal Python list stores each number as a separate object scattered in memory.
- Pandas is a library for working with tables, like an Excel sheet or a database table, inside Python. It is built on top of NumPy
- so i assume numpy is wrapper on the top of array (contigious) with extra function and feature and pandas is another library on the top of numpy and pandas deal with 2d arrays and provide even more flexility like a columnar table
- Numpy defines its own array type, ndarray, implemented in C. An ndarray is a small header describing the data, plus a raw memory buffer
- Corrected version of your sentence: NumPy is a C-based library with its own contiguous N-dimensional array type plus fast math. Pandas builds on NumPy arrays, stores same-dtype columns as 2D blocks, and adds labels and table operations like a columnar table.
- Java splits memory into stack, heap (young/old), metaspace, and off-heap, with tracing GC that compacts. CPython has a single private heap built on pymalloc, stores everything (including ints) as heap objects, uses reference counting plus a cyclic GC, and never moves objects. For numeric workloads, escape that overhead with NumPy or Arrow buffers, which behave like Java primitives and off-heap memory.

```python
positions.merge(
    prices,
    on="instrument_id",
    how="left",
    validate="many_to_one"
)
Multiple positions may reference an instrument, but prices must contain at most one row per instrument.
If the data violates that assumption, Pandas raises an error instead of silently producing an unexpected Cartesian multiplication.

df["price"].isna()
this gives series(series mean 1 label df in simple term)
```

```python
class Position:
    def __init__(self, instrument_id, quantity, price):
        self.instrument_id = instrument_id
        self.quantity = quantity
        self.price = price

    def market_value(self):
        return self.quantity * self.price
position = Position("AAPL", 100, 250)

print(position.market_value())
# 25000
```

```python
class RiskEngine:
    def calculate(self):
        raise NotImplementedError


class VaREngine(RiskEngine):
    def calculate(self):
        return "Calculating VaR"


class StressEngine(RiskEngine):
    def calculate(self):
        return "Calculating Stress"
# overriding - here Risk Engine class is parent class

class RiskEngine:
    def __init__(self, engine_name):
        self.engine_name = engine_name


class VaREngine(RiskEngine):
    def __init__(self, engine_name, confidence_level):
        super().__init__(engine_name)
        self.confidence_level = confidence_level
```
```python
class MarketDataService:
    def get_price(self, instrument_id):
        return 250


class VaREngine:
    def __init__(self, market_data_service):
        self.market_data_service = market_data_service

    def calculate(self, instrument_id, quantity):
        price = self.market_data_service.get_price(instrument_id)
        return price * quantity

market_data = MarketDataService()
var_engine = VaREngine(market_data)
print(var_engine.calculate("AAPL", 100))
```
```python
def my_decorator(func):
    def wrapper():
        print("Before function execution")
        func()
        print("After function execution")
    return wrapper


@my_decorator
def calculate_risk():
    print("Calculating risk")


calculate_risk()

result will be:
Before function execution
Calculating risk
After function execution
```
- Understand decorators as function wrapping and higher-order functions, not merely as Python's equivalent of Spring AOP.

```python
with open("positions.csv", "r") as file:
    data = file.read()

# Python automatically closes the file when execution leaves the with block, including when an exception occurs.
```

```python

def calculate_market_value(price, quantity):
    return price * quantity

OR with lambda (A lambda is a small anonymous function.)

calculate_market_value = lambda price, quantity: price * quantity
```

```python
high_prices = []
for price in prices:
    if price > 100:
        high_prices.append(price)

OR equivalent is

high_prices = [price for price in prices if price > 100]

# [ <1. what to keep/transform>  <2. the loop>  <3. optional filter> ]

# java equivalent
List<Double> highPrices = prices.stream()
.filter(price -> price > 100)
.toList();
```