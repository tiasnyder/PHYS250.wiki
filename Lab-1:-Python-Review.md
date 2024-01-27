# Goal

The goal of this lab was to review important concepts in python.

# Overview 

## Python Syntax

```python
"""using math functions in python correctly"""
import math
angle = math.pi/4.0

from math import pi,cos
print(cos(angle))
```

## Formatted Printing 

```python
"""printing to a desired number of decimal places"""
print(f"pi = {math.pi:.5f}")
```

## Lists

```python
"""making a list"""
fib = [1,2,3,5,8,13,21,34,55,84]
```
```python 
"""printing entries and counting the total number of entries in a list"""
print("The second entry is: ", fib[1])
print("There are", len(fib), "entries in the fib list.")
```
```python
"""referencing a specific number in a list"""
sixth_number = fib[5]
print("The sixth entry in the fib list is: ", sixth_number)
```
```python
"""making a list and using the append function to add numbers to it"""
my_numbers = []

my_numbers.append(16)
my_numbers.append(25)
my_numbers.append(121)
my_numbers.append(169)
my_numbers.append(225)

print("The numbers in my list are:", my_numbers)
```
```python
"""making a list of two lists and using the append function to add numbers to it"""
my_lists = [[], []]

my_lists[0].append('One')
my_lists[0].append('Two')
my_lists[0].append('Three')

my_lists[1].append(1)
my_lists[1].append(2)
my_lists[1].append(3)

print("The list of two lists includes:", my_lists)
```
```python
"""printing out an entry from one of the lists in the list"""
# Print out the entry with 'Two'
entry_with_two = my_lists[0][1]
print("The entry with 'Two' is:", entry_with_two)

## Functions 

```python 
def addone(x):
   """add one to the input number"""
   return x+1
```

# Important Figures 