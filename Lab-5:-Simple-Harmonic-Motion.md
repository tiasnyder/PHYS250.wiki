# Goals 

The goal of this lab is to find the position versus time of a mass oscillating on a spring. The purpose of this is to be able to see the simple harmonic motion that is demonstrated in this real life experiment. 

# Overview & Important Figures (PART 1)

## Collecting Data 

Obtain some position vs. time data for a mass oscillating on a spring, modelling simple harmonic motion. 

## Procedure 

For the setup, we gathered a ring stand, spring, mass, and vernier sensor connected to a laptop. We set the mass in motion on the spring and began recording data for position versus time. Then, we saved the graph as a csv file and uploaded it into colab.

## Importing Images & Files

```python
from matplotlib import image
%matplotlib inline
```

```python
from google.colab import files
uploaded = files.upload()
```

The following code will save the image to a variable and print it out.

```python
myimage1 = image.imread("Lab 5 Setup.jpeg")
plt.imshow(myimage1)
``` 

<img width="462" alt="Screenshot 2024-02-27 at 5 51 08 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/4f685e5a-b74a-49da-98f6-3596e705e0cc">

## Uploading Data into Colab 

In the following code, you will insert your file in between the parenthese in files.upload().
```python
# upload your data
from google.colab import files

uploaded = files.upload()

for fn in uploaded.keys():
  print('User uploaded file "{name}" with length {length} bytes'.format(
      name=fn, length=len(uploaded[fn])))
```

```python
# use astropy to read in your data file
from astropy.table import Table
data = Table.read("Comp Lab 5 SHM.csv")
```

In the following code, mean position will center the graph around 0 so that the amplitude will be more clear. 

```python
# save the time and position data
time = data["Data Set 5:Time(s)"]
position = data["Data Set 5:Position(m)"]

# subtract the mean of the position from the position
mean_position = position - np.mean(position)
```

## Visualize & Analyze the Data

```python
# code to plot your position vs time data here
plt.figure(figsize=(10,10))

plt.subplot(2,1,1)
plt.plot(time,position)
plt.xlabel("Time(s)")
plt.ylabel("Position(m)")
plt.title("Time vs Position")

plt.subplot(2,1,2)
plt.plot(time,mean_position)
plt.xlabel("Time(s)")
plt.ylabel("Mean Position(m)")
plt.title("Time vs Mean Position")
```

This graph shows the raw data for the position versus time of the mass oscillating on the spring. 

<img width="1113" alt="Screenshot 2024-02-27 at 5 55 42 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/b473c22f-80b7-49e6-b2ce-9eba466dcdab">

This graph is centered around zero so that the amplitude can be clearly identified for later parts of the lab. 

<img width="1114" alt="Screenshot 2024-02-27 at 5 56 14 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/005d5d52-5902-442f-89ed-0e1cb8c1bf25">

## Determine Parameters of Analytic Solution

Use the graph to estimate the amplitude and period.

```python
# values of period and amplitude from the graph
A = 0.12 # amplitude in m
T = 1.3 # period in sec
```

Calculate omega using the predicted value of the period.
```python
# calculate omega
omega = (2*np.pi) / T
print(omega)
```

## Plot data & Analytic Solution 

Plot the position versus time, as done above, but overplot the analytic solution to compare. 
```python
def calculate_position(A,omega,phi,time):
  position = A*np.cos(omega*time - phi)
  return position
```

```python
plt.figure(figsize=(8,6))
analytical = calculate_position(A,omega,.35,time)

plt.plot(time,analytical)
plt.plot(time,mean_position,'k*')
plt.xlabel("Time(s)")
plt.ylabel("Mean Position(m)")
plt.title("Time vs Mean Position")
```

<img width="915" alt="Screenshot 2024-02-27 at 6 00 56 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/9265de12-cdf0-42f6-91d8-dde00c8c4739">

## Calculate Spring Constant & Initial Conditions

```python
# calculate spring constant
m = 0.1 # kg
k = omega**2 * m
print(k)
```

```python
# calculate intial position here
phi = 0.35
x0 = calculate_position(A,omega,phi,0)
print(x0)
```

```python
# calculate the intial velocity here
vx0 = -A*omega*np.sin(omega*0-phi)
print(vx0)
```

# Overview & Important Figures (PART 2) 

## Calculating Acceleration 

Create a function that inputs the spring constant, mass, and displacement from equilibrium. Using Hooke's Law, the function will calculate acceleration and return it. 

```python
def acceleration(k,m,dx):
  """
  description: calculate the acceleration of a mass on a spring

  parameters: k, m, dx

  return: a
  """

  a = (-k/m) * dx

  return a
```

## Create & Initialize Position & Velocity Arrays 

Create an initialize function that will input initial position, initial velocity, total time, and time step. Then, create empty arrays where the length is nsteps where nsteps = int(tmax/dt). The function will then output the time, position, and velocity arrays.

```python
def initialize(x0,v0,tmax,dt):
  """
  description: initialize the parameters into empty arrays for time, position, and velocity

  parameters: x0,v0,tmax,dt

  return: time,position,velocity

  """

  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)
  position = np.zeros(nsteps)
  velocity = np.zeros(nsteps)

  position[0] = x0
  velocity[0] = v0
  return time, position, velocity
 ```

## Calculating Euler 

Write a function that inputs time array, position array, velocity array, spring constant, mass, and time step. The function will then calculate the position and velocity as a function of time using the Euler method. The time, position, and velocity arrays will be returned. 

```python
def calculate(time,position,velocity,A,k,m,dt):
  """
  description: calculate values for the time, position, and velocity arrays

  parameters: time, position, velocity, k, m, dt

  return: time, position, velocity
  """
  omega = np.sqrt(k/m)
  phi = 0.35

  for i in range(1,len(time)):
      position[i] = position[i-1] + velocity[i-1]*dt
      velocity[i] = velocity[i-1] + acceleration(k,m,position[i-1])*dt
      time[i] = time[i-1] + dt
  return time, position, velocity
```

```python
# from part 1
def calculate_position(A,omega,phi,time):
  position = A*np.cos(omega*time - phi)
  return position
```

## The Main Program 

```python 
# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = .113
vx0 = .199

# set the amplitude, mass and spring constant to the values from Part 1
A = .12
m = .1
k = 2.34

phi = 0.35

# Enter the period you determined from Part 1
T = 1.3
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*T

# call initialize
time, position, velocity = initialize(x0,vx0,tmax,dt)

# call calculate
time, position, velocity = calculate(time,position,velocity,A,k,m,dt)

# plot position versus time
# set the figure size to (8,6)

plt.figure(figsize = (8,6))
plt.plot(time,position)

# overplot your analytic solution from Part 1

omega = (2*np.pi) / T
print(omega)

analytical = calculate_position(A,omega,phi,time)
plt.plot(time,analytical)
```

<img width="679" alt="Screenshot 2024-02-27 at 6 14 05 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/053b2f84-50bd-4dac-b619-b1a833ec0051">

## Conservation of Energy 

For a one dimensional oscillator moving only in the x-direction, the total energy is: E = .5mvx^2+.5kx^2

QUESTION: Does your Euler solution conserve energy?

ANSWER: The Euler solution does not conserve energy. 

QUESTION: Is the Euler method a good approach for modeling oscillatory motion?

ANSWER: The Euler method is not a good approach for modeling oscillatory motion.

```python
# Your plot of energy vs time here
E = .5*m*velocity**2 + .5*k*position**2
plt.plot(time,E,label='Energy')
plt.xlabel('Time (s)')
plt.ylabel('Energy')
plt.title('Energy vs Time')

plt.legend()
```

<img width="569" alt="Screenshot 2024-02-27 at 6 18 18 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/33f3ad7f-53b1-4c34-90d0-9c4d7156c53c">

## Euler-Cromer Solution 

QUESTION: What is different about the Euler vs Euler-Cromer method?

ANSWER: The Euler-Cromer method improves accuracy over time for oscillatory motion by updating dependent variables between position and velocity. 

QUESTION: Does the Euler-Cromer solution conserve energy?

ANSWER: The Euler-Cromer solution does conserve energy! 

```python
# your euler_cromer_calculate

def euler_cromer_calculate(time,position,velocity,A,k,m,dt):
  """
  description: calculate values for the time, position, and velocity arrays

  parameters: time, position, velocity, k, m, dt

  return: time, position, velocity
  """

  omega = np.sqrt(k/m)
  phi = 0.35

  for i in range(1,len(time)):
      velocity[i] = velocity[i-1] + acceleration(k,m,position[i-1])*dt
      position[i] = position[i-1] + velocity[i]*dt
      time[i] = time[i-1] + dt

  return time, position, velocity
```

```python
# copy your main function cell from above
# call euler_cromer_calculate instead of calculate

# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = .113
vx0 = .199

# set the amplitude, mass and spring constant to the values from Part 1
A = .12
m = .1
k = 2.34

phi = 0.35

# Enter the period you determined from Part 1
T = 1.3
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*T

# call initialize
time, position, velocity = initialize(x0,vx0,tmax,dt)

# call calculate
time, position, velocity = euler_cromer_calculate(time,position,velocity,A,k,m,dt)

# plot position versus time
# set the figure size to (8,6)

plt.figure(figsize = (8,6))
plt.plot(time,position)

# overplot your analytic solution from Part 1

omega = (2*np.pi) / T
print(omega)

analytical = calculate_position(A,omega,phi,time)
plt.plot(time,analytical)
```

<img width="691" alt="Screenshot 2024-02-27 at 6 22 38 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/2e09f206-5f27-45d9-8f66-54ad75482525">

```python
# copy your total energy vs time plot from above
# but plot the output from the Euler-Cromer solution here

E = .5*m*velocity**2 + .5*k*position**2
plt.plot(time,E,label='Energy')
plt.xlabel('Time (s)')
plt.ylabel('Energy')
plt.title('Energy vs Time')

plt.legend()
```

<img width="583" alt="Screenshot 2024-02-27 at 6 23 04 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/16c66c99-503d-47bf-8cd0-81b8fbda6df0">


