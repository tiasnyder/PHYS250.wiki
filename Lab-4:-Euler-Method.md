## Goal

The goal of this lab is to use the Euler method to model system that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method. 

## Overview 

# Functions 

```python
def initialize(N0,tau,tmax,dt):
  """Calculate the number of steps and initialize the arrays for time and number of nuclei"""
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)

  """Assign the first element of n_nuclei with N0"""
  n_nuclei[0] = N0
  return t, n_nuclei
```