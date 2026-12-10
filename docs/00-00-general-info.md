# General Info – Brackets in Python

Python uses three kinds of brackets, and each one means something different.

| Bracket | Name | Used for | Example |
|---------|------|----------|---------|
| `()` | Parentheses (round brackets) | Calling a function, creating a tuple, grouping in math | `print("hi")`, `t = (1, 2, 3)`, `(2 + 3) * 4` |
| `[]` | Square brackets | Creating a list (or NumPy array), indexing, slicing | `l = [1, 2, 3]`, `l[0]`, `l[1:3]` |
| `{}` | Curly braces | Creating a set or a dictionary | `s = {1, 2, 3}`, `d = {"a": 1}` |

## `()` – Parentheses

```python
print("hello")      # call a function
len([1, 2, 3])      # call a function with an argument
t = (10, 20, 30)    # tuple
single = (5,)       # one-element tuple needs a trailing comma; (5) is just the int 5
result = (2 + 3) * 4   # grouping: 20
```

## `[]` – Square brackets

```python
l = [10, 20, 30, 40]   # list
l[0]                   # indexing: 10
l[-1]                  # last element: 40
l[1:3]                 # slicing: [20, 30]

import numpy as np
a = np.array([1, 2, 3])   # NumPy array is built from a list
```

Indexing and slicing with `[]` also work on strings and tuples: `"python"[0]` gives `'p'`, `(1, 2, 3)[1]` gives `2`.

## `{}` – Curly braces

```python
s = {1, 2, 3}                  # set: values only
d = {"id": 101, "name": "Asha"}  # dictionary: key: value pairs
d["name"]                      # access a dict value by key (uses [] ): 'Asha'
```

**Watch out:** `{}` on its own creates an empty **dictionary**, not a set. Use `set()` for an empty set.

```python
empty_dict = {}
empty_set = set()
```

## Quick recap

- `()` → **functions** and **tuples**
- `[]` → **lists**, **indexing**, and **slicing**
- `{}` → **sets** and **dictionaries**
