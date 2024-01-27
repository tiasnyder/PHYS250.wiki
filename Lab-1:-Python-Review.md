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
entry_with_two = my_lists[0][1]
print("The entry with 'Two' is:", entry_with_two)
```

## Loops

```python 
"""using a while loop to print out even numbers from 0-10"""
number = 0

while number <= 10:
  print(number)
  number += 2
```

```python 
"""using a for loop with a range function to print out even numbers from 0-10"""
number = 0

for number in range(0,11,2):
  print(number)
```

```python
"""using a for loop to add up multiples of 3 that are less than 100"""
mult_of_3 = 0

for number in range(0,100,3):
  mult_of_3 += number

print("The sum of the multiples of 3 that are less than 100 is:", mult_of_3)
```

```python
"""using a while loop to add up multiples of 3 that are less than 100"""
total = 0
number = 0

while total < 100:
  total += number
  number += 3

print("The sum of the multiples of 3 that are less than 100 is:", total)
```

```python
"""using a for loop to iterate over each entry in a list"""
fib = [1,2,3,5,8,13,21,34,55,84]

print("Iterating over each entry in the list:")
for entry in fib:
  print(entry)
```

```python
"""using a for loop to put all entries in a list into a single string"""
words = ['Once upon a ','midnight dreary ','while I pondered ','weak and weary']

string = ''
for word in words:
  string += word

print(string)
```

## Conditionals

```python
"""testing to see what product is larger"""
prod1 = 25 * 32
prod2 = 17 * 49

if prod1 > prod2:
  print("The product of 25*32 is larger")
elif prod1 < prod2:
  print("The product of 17*49 is larger")
else:
  print("The products are equal")
```

```python
"""testing to see whether or not decimals will affect if the products are equal"""
prod1 = 1 / 2
prod2 = 1.0 / 2

if prod1 > prod2:
  print("1/2 is greater than 1.0/2")
elif prod1 < prod2:
  print("1.0/2.0 is less than 1/2")
else:
  print("1/2 and 1.0/2.0 are equal")
```

```python
"""testing to find the differences between two strings"""
x = "00000000000000000000000000000000000000000000000000"
y = "00000000000000000000000000000000000000000000O00000"

differences = [(i, x[i], y[i]) for i in range(len(x)) if x[i] != y[i]]
print("Differences:")
for index, char_x, char_y in differences:
  print(f"At index {index}: '{char_x}' in x, '{char_y}' in y.")
```

## Functions 

```python 
def addone(x):
   """add one to the input number"""
   return x+1
```

```python
def feet2miles(feet = 100):
  """converting from feet to miles"""
  miles = feet / 5280
  return miles

m = feet2miles(5280)
print(m)

m = feet2miles(1)
print(m)

m = feet2miles(1000)
print(m)

"""creating arrays to store feet and miles for certain values in a range"""
import numpy as np

myfeet = np.arange(1000, 21000, 1000)

mymiles = feet2miles(myfeet)

print("Array in feet:", myfeet)
print("Array in miles:", mymiles)
```

# Important Figures 

## Kinematics 

```python
"""plotting sine and cosine functions on a graph"""
import numpy as np
import matplotlib.pyplot as plt

theta = np.linspace(0, 2*np.pi, 100)

sin_values = np.sin(theta)
cos_values = np.cos(theta)

plt.subplot(2,1,1)
plt.plot(theta, sin_values, label='sin(theta)')
plt.title('sin(theta)')
plt.xlabel('Theta (radians)')
plt.ylabel('sin(theta)')
plt.legend()

plt.subplot(2,1,2)
plt.plot(theta, cos_values, label='cos(theta)')
plt.title('cos(theta)')
plt.xlabel('Theta (radians)')
plt.ylabel('cos(theta)')
plt.legend()

plt.tight_layout()
plt.show()
```

<img width="712" alt="Screen Shot 2024-01-27 at 4 47 30 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/0b9b5b75-ec52-499b-84a5-8d9ddb6358a2">

These figures are important because they show the different values for sine and cosine at different values of theta.

```python
"""creating equations to determine the position, velocity, and acceleration of a ball dropped off of a cliff"""
y0=50
v = 15
g = 9.8

def height(t):
    return y0 + v*t - 0.5*g*t**2

def velocity(t):
    return v - g*t

def acceleration(t):
    return -g*np.ones(len(t))

time_values = np.linspace(0, np.sqrt(2*50/9.8), 100)

# Calculate height, velocity, and acceleration for each time value
height_values = height(time_values)
velocity_values = velocity(time_values)
acceleration_values = acceleration(time_values)

plt.figure(figsize=(12, 8))

plt.subplot(3, 1, 1)
plt.plot(time_values, acceleration_values)
plt.title('Acceleration vs. Time')
plt.xlabel('Time (s)')
plt.ylabel('Acceleration (m/s^2)')

plt.subplot(3, 1, 2)
plt.plot(time_values, velocity_values)
plt.title('Velocity vs. Time')
plt.xlabel('Time (s)')
plt.ylabel('Velocity (m/s)')

plt.subplot(3, 1, 3)
plt.plot(time_values, height_values)
plt.title('Position vs. Time')
plt.xlabel('Time (s)')
plt.ylabel('Height (m)')

plt.tight_layout()
plt.show()
```

<img width="1266" alt="Screen Shot 2024-01-27 at 4 48 56 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/cf43dd98-0c64-436d-89d2-cfe726ebc1dd">

<img width="1252" alt="Screen Shot 2024-01-27 at 4 49 10 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/5e457cc3-8f8e-4a1f-986c-0f8b88f793cd">

These figures are important because they go through each time increment for the ball's position, velocity, and acceleration. The different functions allow us to find each of these values over time given initial height, initial velocity, and gravity. 
