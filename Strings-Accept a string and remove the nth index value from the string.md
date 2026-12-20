# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

```python
def remove(s):
    n = int(input())
    a = ""
    for i in range(len(s)):
        if i != n:
            a = a + s[i]
    return a

s = input()
print(remove(s))
```

Output:

```
Python
3
Pyton
```

Result: The program reads a string and an index, removes the character at that index, and prints the new string.
