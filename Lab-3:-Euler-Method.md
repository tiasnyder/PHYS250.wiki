# Goal

The goal of this lab is to use the Euler method to model system that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method. 

# Background 

1.) Define what an ordinary differential equation is. 

    An ordinary differential equation is a differential equation that is only dependent on a single independent variable. 

2.) Describe what a Taylor Expansion is and why it is useful. 

    A Taylor Expansion is the infinite sum of terms expressed using the function's derivatives. It's very useful because it can approximate a 
    function as a series of polynomials. 

3.) Describe the general form of the Euler Method and why this is useful for approximating a solution to a differential equation.
  
    The general form of the Euler Method is N[i]=N[i-1]-(N[i-1]/tau)dt. This is useful for approximating a solution to a differential equation 
    because it forms a solution curve with line segments. 

# Air Resistance Lecture 

1.) Describe the Euler method and why it is useful

    The Euler Method is a first-order method for solving ODE's. It's useful in approximating solutions to differential equations.

2.) Describe how more complicated forces can be modeled

    More complicated forces can be modeled by adding necessary forces to the basic equations and plotting over time. 

3.) Describe how the accuracy of the results varies with the timestep
 
    For certain situations, the accuracy of the results over time become poor as we saw with the cyclist. 

4.) How do you know what timestep to use?

    When picking a timestep, you need to divide the maximum time by the change in time.

# Overview & Important Figures 

## Radioactive Decay 

We will use the Euler method to calculate how many radioactive nuclei survive as a function of time. This could apply to anything that is experiencing an exponential decay.

### Functions 

```python
def initialize(N0,tau,tmax,dt):
  """Find the number of steps and initialize the arrays for time and number of nuclei"""
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)

  """Assign the first element of n_nuclei with N0"""
  n_nuclei[0] = N0
  return t, n_nuclei
```

```python
def calculate(t,n_nuclei,dt,tau):
  """Calculate the number of nuclei over time"""
  for i in range(1,len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt 
  return t, n_nuclei
```

### Running the code 
```python
# define initial values
N0 = 100
tau = 1
tmax = 5
dt = .05

# call initialize function
t, n_nuclei = initialize(N0,tau,tmax,dt)

# call your calculate function
t, n_nuclei = calculate(t,n_nuclei,dt,tau)
```

### Visualizing the results 

Make a plot of the number of nuclei versus time for the calculated values. Then, plot the analytical solution to compare. Overall, the calculated values compared very closely to the analytical solution. 

```python
# plot the number of nuclei versus time using black squares
plt.plot(t, n_nuclei, c='k',marker='s',label='Calculated Values')
plt.xlabel('time')
plt.ylabel('nuclei')

# plot the analytic solution using a solid black line
t_line = np.linspace(0,tmax,100)
analytical = N0 * np.exp(-t_line/tau)
plt.plot(t_line,analytical,c='k',label='Analytical Solution')

plt.title("Calculated vs Analytical")
```

<img width="639" alt="Screen Shot 2024-02-05 at 4 45 07 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/7d36bac9-4943-4032-81be-8f72f81fc7ce">

### Investigating how timesteps affect accuracy of the approximation

```python
# code to get number of nuclei and time for dt = 0.05 s
dt1 = 0.05

t1, n_nuclei1 = initialize(N0,tau,tmax,dt1)
t1, n_nuclei1 = calculate(t1,n_nuclei1,dt1,tau)

# code to get number of nuclei and time for dt = 0.2 s
dt2 = 0.2

t2, n_nuclei2 = initialize(N0,tau,tmax,dt2)
t2, n_nuclei2 = calculate(t2,n_nuclei2,dt2,tau)

# code to get number of nuclei and time for dt = 0.5 s
dt3 = 0.5

t3, n_nuclei3 = initialize(N0,tau,tmax,dt3)
t3, n_nuclei3 = calculate(t3,n_nuclei3,dt3,tau)
```

```python
# code to plot the 3 different results
plt.plot(t1,n_nuclei1,c='c',marker='*')
plt.plot(t2,n_nuclei2,c='r',marker='s')
plt.plot(t3,n_nuclei3,c='b',marker='o')

# code to plot the analytic solution
t_line = np.linspace(0,tmax,100)
analytical = N0 * np.exp(-t_line/tau)
plt.plot(t_line,analytical,c='k',label='Analytical Solution')
plt.xlabel("time")
plt.ylabel("nuclei")
```

<img width="621" alt="Screen Shot 2024-02-05 at 4 37 56 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/0de8a1ff-f06f-4ca2-ad87-27d757229263">


