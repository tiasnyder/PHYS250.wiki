# Goal

The goal of this lab is to use the Euler method to model system that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method.

# Overview & Important Figures 

We are focusing on applying the Euler to 2D projectile motion with air resistance. The Euler method is a bit more complex here than with radioactive decay, because we will need to keep track of both the position and velocity versus time in both the x and y direction.

## Entering the givens and initial conditions: 
```python
# enter the mass, radius of cannon ball
m = 10 # what is a good value for the mass of a cannon ball
r = .1 #radius of cannon ball

# enter acceleration
g = 9.8

# enter initial conditions
theta0_deg = 30 # degrees
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

# solve for v0
v0 = 100 # np.sqrt(2*m*(-g))

# determine the initial x and y velocities
v0x = v0*np.cos(theta0)
v0y = v0*np.sin(theta0)

# enter time step dt
dt = 0.2
```

## Air resistance: 

Determining the coefficient of air resistance B2 for a cannon ball using Fdrag = C*rho*A*v^2.

```python
# calculate B2 here and save it as myB2
rho = 1.225
C = 0.5
A = np.pi * r**2
myB2 = C * rho * A

print(myB2)
```

## Y Acceleration: 
The function for acceleration in the y-direction should input the mass and velocity of the object and the coefficient of quadratic drag term. To calculate, you need to keep track of the direction of velocity and make sure the drag force is always opposite of velocity. The function will then return acceleration.

```python
# write your function to calculate the vertical acceleration
def accel_y(Vy,B2,m):
  g = 9.8

  if Vy < 0:
    a = -g + (B2/m)*Vy**2
  else:
    a = -g - (B2/m)*Vy**2
  return a
```

## X Acceleration

The function for acceleration in the x-direction should input the velocity of the object and the coefficient of quadratic drag term. Other than having no gravity in the horizontal direction, calculating the acceleration should be relatively the same as in the vertical direction. The output of the function should be acceleration.

```python
# write your function to calculate the horizontal acceleration
def accel_x(Vx,B2):
  if Vx < 0:
    a = B2*Vx**2
  else:
    a = -B2*Vx**2
  return a
```

# When to stop the calculation? 
QUESTION: Our estimate of tmax is not going to work well here because of the influence of air resistance. Therefore, we need another way to figure out when to stop the calculation. Any ideas? Write your thoughts here.

ANSWER: The calculation will run until the y component is less than or equal to 0. In other words, when the y component is equal to 0, it has hit the ground.

```python
# write your calculate function to compute the Euler solution for position and velocity
# NOTE: this function will initialize the x/y position and velocities as empty lists

def calculate(x0,y0,v0x,v0y,dt,B2,m):
  # a = -9.8
  Vx = [v0x]
  Vy = [v0y]
  x = [x0]
  y = [y0]
  t = [0]
  i = 1

  while y[i-1] >= 0:
    t.append(t[i-1] + dt)
    y.append(y[i-1]+Vy[i-1]*dt)
    x.append(x[i-1]+Vx[i-1]*dt)
    Vx.append(Vx[i-1] + accel_x(Vx[i-1],myB2)*dt)
    Vy.append(Vy[i-1] + accel_y(Vy[i-1],myB2,m)*dt)
    i = i+1
  return t,x,y,Vx,Vy
```

## Running the code:
```python
# Call your function to run the calculation
t,x,y,Vx,Vy = calculate(x0,y0,v0x,v0y,dt,myB2,m)
```

## Plot the results: 

Using subplots, we will plot the x-direction, the y-direction, the x-velocity, and the y-velocity versus time all in one figure.
 
```python
# plot your results
plt.figure(figsize=(12,12))

plt.subplot(2,2,1)
plt.plot(t,x)
plt.xlabel('Time')
plt.ylabel('X Position')

plt.subplot(2,2,2)
plt.plot(t,y)
plt.xlabel('Time')
plt.ylabel('Y Position')

plt.subplot(2,2,3)
plt.plot(t,Vx)
plt.xlabel('Time')
plt.ylabel('X Velocity')

plt.subplot(2,2,4)
plt.plot(t,Vy)
plt.xlabel('Time')
plt.ylabel('Y Velocity')
```

<img width="1005" alt="Screenshot 2024-02-27 at 5 18 53 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/c6aa1c96-3d23-450c-b288-5e9d1028c962">

<img width="1006" alt="Screenshot 2024-02-27 at 5 19 12 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/62c0aaa5-f3d9-49c4-9536-0d29ae83fba4">

## Exploring Range: 

We will generate a graph of x vs y for different starting angles using a loop. 

```python
theta0_deg = np.arange(15,90,15)
theta0_rad = np.radians(theta0_deg)

plt.figure()
for theta0 in theta0_rad:
  v0x = v0*np.cos(theta0)
  v0y = v0*np.sin(theta0)
  t,x,y,Vx,Vy = calculate(x0,y0,v0x,v0y,dt,myB2,m)
  plt.plot(x,y)
```

<img width="547" alt="Screenshot 2024-02-27 at 5 21 00 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/d1cc5096-98b6-43a4-b8ef-d9c77966eff4">

# Summary Questions: 

(1) How does the range vary with the initial angle of t? 

ANSWER: When theta is 45, it will go travel the furthest in the x-direction. Similarly, when the angle is smaller, it will travel highest in the y-direction. Therefore, the range will change in both the x and y direction as the angle changes.

(2) Compare the range values for with and without air resistance.

ANSWER: With air resistance, the range seems to be shorter compared to no air resistance. Considering that air resistance opposes the motion of the projectile, this assumption makes sense. The reduction in velocity thereby affects the position in both the x and y directions.