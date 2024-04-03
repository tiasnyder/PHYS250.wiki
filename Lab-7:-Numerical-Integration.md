# Goal

The goal of this lab is to implement the trapezoid method of integration for different physical situations. This will allow us to approximate the integral of a given function over a certain amount of time. Using smaller segments will allow us to obtain the most accurate result because it will cover more of the area underneath the curve. We will also incorporate the Monte Carlo method which approximates complex functions through random sampling. The more samples that are used, the more accurate the the solution to the problem or function will be. 

# Overview & Important Figures 

## Write a function to implement the trapezoid integration method 

The trap function will input an array of y values and an array of x values, spanning from xmin to xmax. The function will integrate using the trapezoid method and return the integral of f(x) between xmin and xmax.

```python
# write your function here
def trap(x,y):
  area = 0
  for i in range(1,len(x)):
    area += 0.5*(y[i-1]+y[i])*(x[i]-x[i-1])
  return area
```

## Calculate the area under the half circle 

The general equation for a circle is: r^2 = x^2 + y^2. For a circle of radius = 2, we can solve for y using: y = (2^2-x^2)^1/2. The function mycircle will input the x value and radius. Solving for the y coordinate, it will output y. 

```python
# write your function mycircle here
def mycircle(x,r=2):
  y = np.sqrt(r**2 - x**2)
  return y
```

Using the area under the half circle with integration, we will use the trap and mycircle function. 

```python
x = np.linspace(-2,2,100)
r = 2

circle_y = mycircle(x,r)
trap_area = trap(x,circle_y)

print(f"The area under the circle using the trapezoid method is: {trap_area:.6}")
```

To determine the accuracy of the integral, we will compare the answer with the accepted value of the integral. 

```python
expected = 0.5*np.pi*r**2
error = ((expected - trap_area) / expected)*100

print(f"The percent error is: {error:.2f}%")
```

## Impact of spacing in the x array

### Describe how the accuracy of your integral changes as the size of the steps in the x direction decreases.

As the size of steps in the x direction decreases from 1000 to 100, the percent error goes from 0.00% to 0.11%. Therefore, the more steps there are, the more accurate the integral will be. 

```python
x = np.linspace(-2,2,1000)
r = 2

circle_y = mycircle(x,r)
trap_area = trap(x,circle_y)

print(f"The area under the circle using the trapezoid method is: {trap_area:.6}")

expected = 0.5*np.pi*r**2
error = ((expected - trap_area) / expected)*100

print(f"The percent error is: {error:.2f}%")
```

## Integral of the Gaussian Distribution: The gaussian function (normal distribution) inputs x (average distribution), mean, and sigma (standard deviation of the distribution). The function then returns f(x).

```python
def mygauss(x,mean,sigma):
  y = (1 / (np.sqrt(2*np.pi)*sigma)) * np.exp(-0.5*((x - mean)/sigma)**2)
  return y
```

## Integrate your gaussian

The first step is to integrate the gaussian between -sigma and sigma.

```python
mean = 0
sigma = 1
x = np.linspace(-sigma,sigma,100)

measured_array = mygauss(x,mean,sigma)
measured = trap(x,measured_array)
expected = .682

print(f"The measured value of the Gaussian Distribution is: {measured:.6f}")

error = np.abs(((expected - measured) / expected) * 100)
print(f"The percent error is: {error:.2f}%")
```
The percent error was 0.10%. 

The second step is to integrate the gaussian between -2 sigma and 2 sigma.

```python
mean = 0
sigma = 1
x = np.linspace(-2*sigma,2*sigma,100)

measured_array = mygauss(x,mean,sigma)
measured = trap(x,measured_array)
expected = .954

print(f"The measured value of the Gaussian Distribution is: {measured:.6f}")

error = np.abs(((expected - measured) / expected) * 100)
print(f"The percent error is: {error:.2f}%")
```
The percent error was 0.05%.

The last step is to integrate the gaussian between -3 sigma and 3 sigma.

```python
mean = 0
sigma = 1
x = np.linspace(-3*sigma,3*sigma,100)

measured_array = mygauss(x,mean,sigma)
measured = trap(x,measured_array)
expected = .996

print(f"The measured value of the Gaussian Distribution is: {measured:.6f}")

error = np.abs(((expected - measured) / expected) * 100)
print(f"The percent error is: {error:.2f}%")
```
The percent error was 0.13%. 

By testing -sigma to sigma, -2 sigma to 2 sigma, and -3 sigma to sigma, it can be seen that the least percent error is found when using -2 sigma to 2 sigma. 

## Using python built-in functions

We can revisit the previous parts and use python's built-in functions to complete the integration. In particular, we will use the scipy.integrate.trapezoid function.

```python
# import scipy.integrate.trapezoid
from scipy.integrate import trapz

# set up x and y arrays for the half circle
x = np.linspace(-2,2,1000)
y = mycircle(x)

# call scipy.integrate.trapezoid to perform the integration
integration = np.trapz(y,x)

# print your result and the expected answer in a formatted print statement
print(f"The integration is: {integration:.2f}")

expected = 0.5*np.pi*r**2
print(f"The expected value is: {expected:.2f}")
```

```python
# import scipy.integrate.trapezoid

# set up x and y arrays for the gaussian
x = np.linspace(-sigma,sigma,100)
y = mygauss(x,mean,sigma)

# call scipy.integrate.trapezoid to perform the integration between $-1\sigma \le x \le 1\sigma$.
integration = np.trapz(y,x)
# print your result and the expected answer in a formatted print statement
print(f"The integration is: {integration:.2f}")

expected = .682
print(f"The expected value is: {expected:.2f}")
```

## Calculating area using monte carlo 

We will write a function called mcintegrate which will have an optional input argument of visualize with a default of False. The function will create a plot that shows the function being integrates with a black solid line, the points that fall below the function as blue circles, the points that fall above the function as red circles, and a title that reports the area. 

```python
# your monte carlo function here
def mcintegrate(visualize=False):
  xrandom = np.random.uniform(low=-2,high=2,size=1000)
  yrandom = np.random.uniform(low=0,high=2,size=1000)

  plt.figure()

  # plot the random points in the range
  # plt.plot(xrandom,yrandom,"bo")

  x = np.linspace(-2,2,1000)
  y = mycircle(x)

  # plot the curve in black
  plt.plot(x,y,"k",linewidth=4)

  ytest = mycircle(xrandom)

  yes = 0
  no = 0

  for i in range(len(xrandom)):
    if (yrandom[i] < ytest[i]):
      plt.plot(xrandom[i],yrandom[i],"bo")
      yes += 1
    elif (yrandom[i] > ytest[i]):
      plt.plot(xrandom[i],yrandom[i],"ro")
      no += 1

  return yes, no
```

## Running the Monte Carlo Integration function

```python
# your code to calculate the area of a half circle using monte carlo
yes,no = mcintegrate(visualize=True)
print(f"The area of a half circle using monte carlo is: {yes/(yes+no):.2f}")
```

In the figure below, the blue dots represent the area under the curve for f(x) = (r^2 - x^2)^1/2. The red dots represent anything outside of this function. The solid black line shows the function. 

<img width="868" alt="Screenshot 2024-03-18 at 10 41 26 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/4987ea2d-df3e-4ddd-b82a-dbf9b6f7ad59">

