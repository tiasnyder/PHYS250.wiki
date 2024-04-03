# Goal

The goal of this lab is to model the motion of a planet orbiting a star. Initially we will model the Earth orbiting the Sun. However, this should be able to be changed so that we can model other planets in orbit. This is important so that we can see how orbits change when factors such as velocity are changed. We can also model and understand the changes of the x, y, and velocity as the total time elapsed changes.

# Overview & Important Figures 

## Initialize Function 

Write a function that will input the initial x and y position, the initial x and y velocity, total time, and time step. The length of the array will be equal to tmax/dt. The function will then create empty arrays for time, x, y, vx, and vy. The time, x and y position, and x and y velocity will all be returned as arrays. 

```python
# write your initialize function here
def initialize(x0,y0,v0x,v0y,tmax,dt):
  nsteps = int(tmax/dt)

  t = np.zeros(nsteps)
  x = np.zeros(nsteps)
  y = np.zeros(nsteps)
  vx = np.zeros(nsteps)
  vy = np.zeros(nsteps)

  x[0] = x0
  y[0] = y0
  vx[0] = v0x
  vy[0] = v0y

  return t,x,y,vx,vy
```

## Distance Function 

This function will input x and y positions and calculate the distance between the Earth and Sun given the Earth's x and y positions. We assume that the Sun is located at x = 0 and y = 0.

```python
# write your distance function here
def distance(x,y):
  r = np.sqrt(x**2 +y**2)

  return r
```

## Calculate Function 

This functions will input time, x and y position, x and y velocity, time step, and cromer. The function will calculate vx,vy, and time. In order to calculate x and y, we will need to pass in an argument for cromer, where True will use the Euler-Cromer and false will use the Euler. 

```python 
# write your calculate function
def calculate(t,x,y,vx,vy,dt,cromer=True):

  for i in range(1,len(t)):
    rSE = distance(x[i-1],y[i-1])

    vx[i] = vx[i-1] - ((4*np.pi**2)/rSE**3)*x[i-1]*dt
    vy[i] = vy[i-1] - ((4*np.pi**2)/rSE**3)*y[i-1]*dt

    if cromer == True:
      x[i] = x[i-1] + vx[i]*dt
      y[i] = y[i-1] + vy[i]*dt

    else:
      x[i] = x[i-1] + vx[i-1]*dt
      y[i] = y[i-1] + vy[i-1]*dt

    t[i] = t[i-1] + dt

  return t,x,y,vx,vy
```

## Plotting Function 

Make a function that will input time, x and y position, and x and y velocity. The function will set a figure size with subplots. The plots will include X versus Y, X Position and Y Position versus Time, Distance versus Time, X Velocity and Y Velocity versus Time, and Velocity versus Time. 

```python
# write your make_plots function here
def make_plots(t,x,y,vx,vy):
  r = distance(x,y)
  v = np.sqrt(vx**2 + vy**2)

  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.subplot(1,3,1)
  plt.scatter(x,y,c=t,s=10,label='X Position vx Y Position')
  plt.xlabel('X Position (AU)')
  plt.ylabel('Y Position (AU)')
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')

  plt.legend()

  plt.subplot(1,3,2)
  plt.plot(t,x,label='X Position vs Time')
  plt.xlabel('Time (yr)')
  plt.ylabel('X Distance (AU)')

  plt.plot(t,y,label='Y Position vs Time')
  plt.xlabel('Time (yr)')
  plt.ylabel('Y Distance (AU)')

  plt.plot(t,r,label='Distance vs Time')
  plt.xlabel('Time (yr)')
  plt.ylabel('Distance (AU)')

  plt.legend()

  plt.subplot(1,3,3)
  plt.plot(t,vx,label='X Velocity vs Time')
  plt.xlabel('Time (yr)')
  plt.ylabel('X Velocity (AU/yr)')

  plt.plot(t,vy,label='Y Velocity vs Time')
  plt.xlabel('Time (yr)')
  plt.ylabel('Y Velocity (AU/yr)')

  plt.plot(t,v,label='Velocity vs Time')
  plt.xlabel('Time (yr)')
  plt.ylabel('Velocity (AU/yr)')

  plt.legend()

  return
```

## Main Function 

In the main program, we will input the initial x and y position and velocity, total time, timestep, and cromer. The function will then call initialize, calculate, and plotting. It will return the time, x and y position, and x and y velocity all in arrays. 

```python
# write your main function here
def main(x0,y0,v0x,v0y,tmax,dt,cromer=True):
  t,x,y,vx,vy = initialize(x0,y0,v0x,v0y,tmax,dt)

  t,x,y,vx,vy = calculate(t,x,y,vx,vy,dt,cromer=cromer)

  make_plots(t,x,y,vx,vy)

  return t,x,y,vx,vy
```

## Run the Program 

```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 1 # time in years
dt = .002 # time step in years
cromer = True

# call main
t,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)
```

The figure below shows the x position versus y position of Earth orbiting the Sun which creates an ellipse. The second graph represents distance versus time for the x position, y position, and velocity where velocity is almost a straight line during the orbit. The last graph shows the velocity versus time for the x position, y position, and velocity where (again) is almost a straight line during the orbit. 

<img width="1238" alt="Screenshot 2024-02-27 at 7 13 34 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/f14dbe0e-820c-4571-a3a6-c7a2d6f31602">


QUESTION: Describe the Earth's orbit. How does the radius change with time? How does the magnitude of the velocity or speed change with time?

ANSWER: The Earth's orbit is an ellipse with the Sun as one of the foci. Depending on where the Earth is in its orbit, the radius will vary. The magnitude of the velocity also varies with time because the ellipse is only nearly circular. According to Kepler's Second Law, Earth will move faster as it gets closer to the Sun. 

## Modifying Initial Velocity 

The cell below will increase the initial velocity by one. 

```python
# write your code here to increase the initial velocity by one

x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi + 1 # initial y velocity in AU/yr
tmax = 1.9 # time in years
dt = 0.002 # time step in years
cromer = True


# call main
t,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)
```

It can be seen below that the distance versus time and velocity versus time is effected when Earth's velocity increases. This is because the radius varies and the magnitude of the velocity changes depending on where the Earth is in its orbit.

<img width="1235" alt="Screenshot 2024-02-27 at 7 50 42 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/189ad4d5-5a6b-412d-993c-70b4f8a6b624">

Repeat the above but decrease the initial velocity by one instead. 

```python
# write code to decrease initial velocity by one

x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi - 1 # initial y velocity in AU/yr
tmax = 0.7 # time in years
dt = 0.002 # time step in years
cromer = True

# call main
t,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)
```

It can be seen below that the distance versus time and velocity versus time is effected when Earth's velocity decreases. This is because the radius varies and the magnitude of the velocity changes depending on where the Earth is in its orbit.

<img width="1249" alt="Screenshot 2024-02-27 at 7 51 42 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/b64f874c-7868-43ea-9786-20e419b41cea">

QUESTIONS:

(1) Describe what happens to the Earth's orbit when you increase the initial velocity. Describe how the distance between the Earth and Sun changes with time. Describe how the Earth's speed changes with time. What is the relationship between speed and distance from the Sun?

ANSWER: When you increase the initial velocity, the Earth's orbit will change to be more elliptical. As time changes, the distance between the Earth and Sun will decrease. Increasing the initial velocity will overall cause the Earth's speed to be higher with time. The relationship between the speed and distance from the Sun is inverse. In other words, as distance from the Sun decreases, speed increases. 

(2) Describe what happens to the Earth's orbit when you decrease the initial velocity. Describe how the distance between the Earth and Sun changes with time. Describe how the Earth's speed changes with time. What is the relationship between speed and distance from the Sun?

ANSWER: When you decrease the initial velocity, the Earth's orbit will change to be less elliptical and more circular. As time changes, the distance between the Earth and Sun will increase. Increasing the initial velocity will overall cause the Earth's speed to be lower with time. The relationship between the speed and distance from the Sun is still inverse as stated in the question above. 

(3) Kepler's 1st Law states that the planets orbit the Sun in elliptical orbits, with the Sun at one of the foci. Are your modeling results consistent with Kepler's 1st Law? What determines if a planet or other solar system body orbits in a circular or elliptical orbit?

ANSWER: The modeling is somewhat consistent with Kepler's 1st Law because the planet does orbit the Sun. However, our model shows a perfectly circular orbit rather than an ellipse. To determine if a planet or other solar system orbits in a circular or elliptical orbit we can examine whether or not the radius changes throughout the orbit. 

(4) Kepler's 2nd Law states that planets sweep out equal area in equal time. This means that planets travel faster when they are closer to the Sun, and slower when they are further from the Sun. Are your modeling results consistent with Kepler's 2nd Law?

ANSWER: According to our plots, our results are consistent with Kepler's 2nd Law which says that planets travel faster when they are closer to the Sun, and slower when they are further from the Sun. 

## Stability of Orbital Model 

```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 2 # time in years
dt = 0.01 # time step in years
cromer = True

# call main
t,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)

x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 3 # time in years
dt = 0.01 # time step in years
cromer = True

# call main
t,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)

x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 4 # time in years
dt = 0.01 # time step in years
cromer = True

# call main
t,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)
```

All of the graphs below support the idea that the Earth is in a stable orbit if you increase the elapsed time. This is because the Earth is completing more cycles which is what is shown on each graph as more time is added. 

<img width="1240" alt="Screenshot 2024-02-27 at 8 06 43 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/aa842468-93de-4991-96a1-65825c9ce577">

<img width="1241" alt="Screenshot 2024-02-27 at 8 07 14 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/85412cea-d1c6-45f2-8ff7-9458d0c69dc6">

QUESTION: Does the orbit stay stable? If the orbit stays stable, then the points from multiple orbits will fall on top of each other.

ANSWER: Looking at the graphs above, the orbit does stay stable because the points from each orbit for x versus y position fall on top of each other. 

## Euler vs Euler-Cromer 

We will rerun the previous data but using the Euler method instead of the Euler-Cromer.

```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 4 # time in years
dt = 0.01 # time step in year
cromer = False

# call main
t,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)
```

<img width="1228" alt="Screenshot 2024-02-27 at 8 11 02 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/769acef5-2d4b-418c-8e49-7e082de727f4">

QUESTIONS:

(1) does orbit stay stable when using the Euler method?

ANSWER: The orbit does not stay stable with the Euler method. This is shown because the graph appears to be "spiraling" out of control as more time passes. 

(2) describe what happens to the radius and speed over time. What does this imply about the total energy of our Earth-Sun model?

ANSWER: Over time, the radius increases while the speed decreases. This implies that the total energy of the Earth-Sun model is not consistent. 

(3) are your results consistent with what we observed when using the Euler method to model the simple harmonic motion of a mass on a spring?

ANSWER: These results are consistent with the Euler method for the simple harmonic motion of a mass on a spring because both show that the Euler method cannot model oscillatory motion. 

(4) is the Euler method appropriate to use when modeling planetary motion?

ANSWER: In conclusion, the Euler method is not appropriate to use when modeling planetary motion. 

## Adapting the Model 

Find the motion of mars orbiting around the Sun. Calculate v0y by using the equation (2pi*radius)/period. The radius of Mars is given and the period of Mars (in years) should be looked up. 

```python
x0_mars = 1 # initial x position in AU
y0_mars = 0 # initial y position in AU
v0x_mars = 0 # initial x velocity in AU/yr
v0y_mars = (2*np.pi*1.52)/1.88 # initial y velocity in AU/yr
tmax = 0.65 # time in years
dt = 0.01 # time step in year
cromer = True

# call main
t,x,y,vx,vy = main(x0_mars,y0_mars,v0x_mars,v0y_mars,tmax,dt,cromer=cromer)
```

<img width="1249" alt="Screenshot 2024-02-27 at 8 15 18 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/82bb0cc7-2934-46f6-a4f4-7df79915a4ac">
