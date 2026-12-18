# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program

```python
x = ('a', 'n', 'k', 5, 8, 'p')

print("'n' in tuple:", 'n' in x)
print("8 in tuple:", 8 in x)
```

## Output

```
'n' in tuple: True
8 in tuple: True
```

## Result

The program checked the tuple for the element `'n'` and the integer `8` using the `in` operator. Both elements are present in the tuple `('a', 'n', 'k', 5, 8, 'p')`, so the program printed `True` for each.
