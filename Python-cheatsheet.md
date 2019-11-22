Welcome to the method-201a wiki!

# Python
## Basics of Python
You can use **Jupyter** notebooks to store and run Python code (and R too!)

To display something, use the **print** command.

> print(CONTENT)

**Numerals** can be either integers (whole numbers) or floats (with decimals)

> 1 (integer) and 1.0 (float)

**Variables** store data values in Python (and in many other programming languages). Variables can include both **string** data (e.g., FIPS="06001240650") or numeric data (e.g., pct_BA_higher=BA_Higher/Total_pop). Strings in Python are always stored in between double or single quotation marks.

**Conditional statements** help you tell python to include, or exclude certain things, you know them: 

```
A == B: True if A equals B
A != B: True if A is not equal to B
A > B: True if A is greater than B. Same syntax for "<"
A >= B: True if A is greater than or equal to B. Same syntax for "<="
```
Example using an `if` `else` statement:
```
if year>=1789 and year<1797:
    print("George Washington")
elif year>=1797:
    print("John Adams")
else:
    print("King George")
```
## Basics for Planning
Python needs libraries to do some of the more fun stuff. Some important ones:
* **numpy**: used for math and logic operations
* **pandas**: used for the storing and basic handling of data
* **matplotlib**: used for data visualization, creating plots, graphs, etc
* **math**: from datascience, a collection of math functions

Example of importing
```
import numpy as np
import pandas as pd
import math
from datascience import *
```
For floats, you can use pandas to decide how many decimals you want to go beyond, e.g. for two decimals:
```
pd.options.display.float_format = '{:.2f}'.format
```
Tables, like we use in excel, in Python are collections of **arrays**.
Arrays are built together to create **dataframes**.

To read a CSV:
```
pd.read_csv('ACS_17_5YR_B07013_with_ann.csv', delimiter = ',')
```
Delimiter means that a comma (in the above example) is going to separate our values. 
You can make it into a dataframe by stating:
```
df = pd.read_csv('ACS_17_5YR_B07013_with_ann.csv', delimiter = ',')
```
Read the df showing only the first 5 using `head`:
```
df.head()
```
To understand what types of data we have use `info`:
```
df.info()
```
**rename** allows us to rename the columns:
```
df.rename(columns={"GEO.id":"fullfips", "GEO.id2":"fips", "GEO.display-label":"label"}, inplace=True)
```
If you want to change the type of variable something is, you can apply `str` or `int` or `float`
```
df["GEO.id2"]=df["GEO.id2"].apply(str)
```

# DONE THROUGH OCT 3