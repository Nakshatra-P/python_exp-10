# Experiment: Introduction to Pandas

## Aim

To study the basic functionalities of the Pandas library in Python, including creating and manipulating Series and DataFrames, exploring dataset structure, performing data access operations, modifying data, and conducting basic statistical analysis.

---

## Theory

### Introduction to Pandas

Pandas (Panel Data) is a powerful open-source Python library used for data manipulation and analysis. It is widely used for:

- Structured Data Handling  
- Exploratory Data Analysis (EDA)  
- Data Cleaning and Preprocessing  

Pandas provides two primary data structures:

1. **Series** – A one-dimensional labeled array capable of holding data of any type (integers, strings, floats, etc.).
2. **DataFrame** – A two-dimensional labeled data structure with rows and columns, similar to a table in a database or an Excel spreadsheet.

---

### 1. Creating a Series

A Series is created using `pd.Series()` and can store a list of values.

```python
import pandas as pd

s = pd.Series([10, 20, 30, 30])
display(s)
```

This creates a one-dimensional array with automatically assigned index values.

---

### 2. Creating a DataFrame

A DataFrame is created using `pd.DataFrame()` from a dictionary or other structured data.

```python
data = {
    "Name": ["A", "B", "C"],
    "Marks": [85, 90, 78]
}
df = pd.DataFrame(data)

display(df)
display(df.head(2))
display(df.tail(2))
```

The DataFrame contains:
- Columns: Name, Marks  
- Rows: Student records  

---

### 3. Understanding DataFrame Structure

The structure and properties of a DataFrame can be examined using:

```python
print(df.shape)
print(df.ndim)
print(df.size)

display(df.columns)
display(df.dtypes)
```

- `df.shape` → Returns (rows, columns)  
- `df.ndim` → Returns number of dimensions  
- `df.size` → Returns total number of elements  
- `df.columns` → Displays column names  
- `df.dtypes` → Shows datatype of each column  

These attributes help in understanding dataset structure and metadata.

---

### 4. Accessing Data

Data can be accessed in multiple ways:

```python
display(df["Name"])
display(df.loc[1])
display(df.iloc[1, 1])
display(df.loc[1, "Marks"])
```

- `df["Name"]` → Access a column  
- `df.loc[1]` → Access row by label  
- `df.iloc[1, 1]` → Access row and column by index position  
- `df.loc[1, "Marks"]` → Access a specific cell  

`loc` is label-based indexing.  
`iloc` is position-based indexing.

---

### 5. Modifying Data

#### Adding a Column

```python
df["Grade"] = ["First Class", "Distinction", "Second Class"]
display(df)
```

#### Updating Data

```python
df.loc[0, "Marks"] = 81
display(df)

df.iloc[0, 1] = 82
display(df)
```

#### Deleting a Column

```python
df.drop("Grade", axis=1, inplace=True)
display(df)
```

`axis=1` specifies column deletion.

---

### 6. Basic Statistical Analysis

Pandas provides built-in statistical functions:

```python
mean1 = df["Marks"].mean()
print(mean1)

min1 = df["Marks"].min()
print(min1)

max1 = df["Marks"].max()
print(max1)
```

- `mean()` → Average  
- `min()` → Minimum value  
- `max()` → Maximum value  

---

### 7. Filtering Data

Conditional filtering is used to extract specific rows:

```python
df1 = df[df["Marks"] > 80]
display(df1)
```

This returns students scoring more than 80.

---

## Conclusion

From this experiment, we learned how to use the Pandas library to create and manipulate Series and DataFrames. We explored methods to inspect data structure, access and modify specific rows and columns, perform statistical analysis, and apply filtering conditions.

Pandas proves to be a powerful and efficient tool for handling structured datasets, making it essential for data analysis, data cleaning, and exploratory data analysis in Python.
