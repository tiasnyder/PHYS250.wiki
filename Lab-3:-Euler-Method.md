# Goal

The goal of this lab is to use the Euler method to model system that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method. 

# Overview 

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