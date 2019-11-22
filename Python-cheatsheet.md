Welcome to the method-201a wiki!

# Python
## Basics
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
