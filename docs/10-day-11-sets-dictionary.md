# Sets

A set is a collection of **unique** elements. It solves problems that lists and tuples have when values must not repeat.

**Example:** storing a collection of employee IDs, where each ID must be unique.

- **List:** allows duplicate values, so it can't guarantee that IDs are unique.
- **Tuple:** also allows duplicate values, so it isn't a good fit either.
- **Set:** stores only unique elements, so it's the right choice.

**Sets are unordered.** They don't support indexing, so you can't fetch an element by position (for example, `s[0]` raises a `TypeError`).

**Creating an empty set:** use `set()`, not `{}`. Empty braces create an empty dictionary.

```python
s = set()   # empty set
d = {}      # empty dictionary, not a set
```

**Sets are mutable.** You can add and remove elements after creating a set.

**`pop()` behaves differently for sets and lists** (a common interview question):

- **Set:** `s.pop()` removes and returns an *arbitrary* element. Sets are unordered, so there's no "first" or "last" element.
- **List:** `l.pop()` removes and returns the *last* element.
- **Tuple:** has no `pop()` method, because tuples are immutable.

```python
s = {10, 20, 30}
s.pop()          # removes some element; which one isn't guaranteed

l = [10, 20, 30]
l.pop()          # removes 30, the last element
```

# Dictionary

A dictionary is a collection of **key-value pairs**. It is mutable, and you access values by key, not by position. Since Python 3.7, dictionaries keep the order in which keys were inserted.

Dictionaries are written with curly braces `{}`, with a colon `:` between each key and its value:

```python
emp = {"id": 101, "name": "Asha", "skills": ["python", "sql"]}
emp["name"]      # "Asha"
```

**Keys** must be unique and immutable (hashable):

- **Allowed:** strings, numbers, and tuples (as long as everything inside the tuple is also immutable).
- **Not allowed:** lists, sets, and dictionaries, because they're mutable.

**Values** can be any data type, including lists, sets, and other dictionaries.