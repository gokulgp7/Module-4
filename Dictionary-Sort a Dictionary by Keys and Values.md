# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
dictionary = {'b': 20, 'a': 40, 'd': 10, 'c': 30}

print("Original Dictionary:", dictionary)

sort_keys = dict(sorted(dictionary.items()))
print("Sorted by Keys:", sort_keys)

sort_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))
print("Sorted by Values:", sort_values)

## Sample Output
Original Dictionary: {'b': 20, 'a': 40, 'd': 10, 'c': 30}
Sorted by Keys: {'a': 40, 'b': 20, 'c': 30, 'd': 10}
Sorted by Values: {'d': 10, 'b': 20, 'c': 30, 'a': 40}
## Result
Aim:

To write a Python program to sort a dictionary alphabetically by keys and values.

Algorithm:

1. Define a dictionary with key-value pairs.
2. Use sorted(dictionary.items()) to sort the dictionary by keys.
3. Use sorted() with key=lambda item: item[1] to sort the dictionary by values.
4. Convert the sorted items into dictionaries using dict().
5. Display the original and sorted dictionaries.

Python Program:

python

dictionary = {'b': 20, 'a': 40, 'd': 10, 'c': 30}

print("Original Dictionary:", dictionary)

sort_keys = dict(sorted(dictionary.items()))
print("Sorted by Keys:", sort_keys)

sort_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))
print("Sorted by Values:", sort_values)

Output:

text

Original Dictionary: {'b': 20, 'a': 40, 'd': 10, 'c': 30}
Sorted by Keys: {'a': 40, 'b': 20, 'c': 30, 'd': 10}
Sorted by Values: {'d': 10, 'b': 20, 'c': 30, 'a': 40}

Result:
Thus, the Python program to sort a dictionary by keys and values was executed successfully.
