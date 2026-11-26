# Day 04 – Operators

## What is an operator?

Operators are symbols that perform operations on values.

```python
2 + 2   # an operation: + is the operator, and the two 2s are the operands
```

## Arithmetic operators

| Operator | Name             | Example   | Result |
|----------|------------------|-----------|--------|
| `+`      | Addition         | `7 + 2`   | `9`    |
| `-`      | Subtraction      | `7 - 2`   | `5`    |
| `*`      | Multiplication   | `7 * 2`   | `14`   |
| `/`      | Division         | `7 / 2`   | `3.5`  |
| `//`     | Floor division   | `7 // 2`  | `3`    |
| `%`      | Modulo (remainder) | `7 % 2` | `1`    |
| `**`     | Exponent (power) | `7 ** 2`  | `49`   |

### Notes

- `/` always returns a `float`, even when the division is exact: `4 / 2` → `2.0`.
- `//` rounds **down** to the nearest whole number, so `-7 // 2` → `-4` (not `-3`).
- `%` gives the remainder; `n % 2 == 0` is a common way to check whether `n` is even.
- `**` is the exponent operator: `2 ** 3` → `8`.

## Exponent operator

5<sup>3</sup> (5 to the power 3) = 5 × 5 × 5 = 125

```python
5 ** 3       # 125  -> use ** for power in Python
pow(5, 3)    # 125  -> built-in function, same result
5 ^ 3        # 6    -> careful: ^ is NOT power in Python, it is bitwise XOR
```



## Modulo operator

## Bool operator


## Comparison operator