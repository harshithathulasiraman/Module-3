# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

```python
s = "google"
rev = s[::-1]

if s == rev:
    print("The string is a palindrome")
else:
    print("The string is not a palindrome")
```

Output:

```
The string is not a palindrome
```

Result: The program reverses the string "google" using slicing and compares it with the original. Since "google" and "elgoog" are different, it is not a palindrome.
