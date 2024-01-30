# Goal

The goal of this lab is to introduce the basic plotting and visualization functions in python.

# Overview & Important Figures 

## Reading in Data from a File


```python
!wget http://www-personal.umich.edu/~mejn/cp/data/stars.txt
star_data = np.loadtxt('stars.txt')

"""Assign columns from the data file to a name"""
temp = star_data[:,0]
mag = star_data[:,1]

"""Open a figure"""
plt.figure(figsize=(7,6))

"""Plot the names of the columns on a graph"""
plt.plot(temp, mag, 'b*', alpha = 0.2)


"""Create ranges for x and y"""
plt.xlim(0,13000)
plt.ylim(-5,20)

"""Invert the x and y axis for luminosities"""
ax = plt.gca()
ax.invert_xaxis()
ax.invert_yaxis()

"""Label your x and y axis"""
plt.xlabel('Temperature')
plt.ylabel('Magnitude')

"""Create a position on the graph for White Dwarfs"""
white_dwarfs = "White Dwarfs"
white_dwarfs_position = (11000, max(mag))
plt.text(*white_dwarfs_position, white_dwarfs, ha = 'left', va = 'bottom', color = 'red', fontsize = 10)

"""Create a position on the graph for Giants"""
giants = "giants"
giants_position = (5000,0)
plt.text(*giants_position, giants, ha = 'right', va = 'top', color = 'blue', fontsize = 10)

plt.show()
```

<img width="643" alt="Screen Shot 2024-01-30 at 1 14 50 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/a80a3e07-b37a-40a8-b231-33d6c8945377">

```python
"""Plot with the color of the star as its temperature"""
plt.scatter(temp, mag, c = temp, marker = '*', alpha = 0.8)
```

<img width="609" alt="Screen Shot 2024-01-30 at 1 16 56 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/65f519bd-fb75-4c5f-9f63-2186246a711f">

## Polar Plot 

```python
"""Create an array of radial values in a range"""
r = np.linspace(0,2,200)

"""Create an array of theta values"""
theta = 2 * np.pi * r

fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2]) 
ax.set_rlabel_position(-22.5) 
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```

<img width="472" alt="Screen Shot 2024-01-30 at 1 18 51 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/47ed6d02-dccf-4f22-8000-6185aa608072">

```python
"""Create a polar plot for sine and cosine on the same plot"""
theta = np.linspace(0,2*np.pi,200)
r = np.sin(theta)

fig, ax = plt.subplots(subplot_kw={'projection': 'polar'},figsize=(6,6))

ax.plot(theta, r)

r1 = np.cos(theta)
ax.plot(theta,r1)

ax.set_rticks([0.25, .5, .75,1])
ax.grid(True)
```

<img width="557" alt="Screen Shot 2024-01-30 at 1 20 38 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/bcc10c97-5fbf-4e14-b7a2-a67bc75ba0d1">

## Displaying an Image 

```python 
"""Read in a data file and assign it to a name to plot the image in the data file"""
!wget http://www.envisionarchitects.com/files/9615/5017/1251/Siena_Obs_3.jpg
myimage = image.imread("Siena_Obs_3.jpg")

plt.imshow(myimage)
```

<img width="571" alt="Screen Shot 2024-01-30 at 1 22 31 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/90aa6e92-4989-4838-96ef-729dd1f04a57">

## Fitting a Straight Line to Data 

```python
!wget http://www-personal.umich.edu/~mejn/cp/data/millikan.txt
millikan_data = np.loadtxt('millikan.txt')

freq = millikan_data[:,0]
volt = millikan_data[:,1]

"""Fit a line to the data from the file"""
c = np.polyfit(freq,volt,1)

plt.figure(figsize=(7,6))

plt.xlabel("Frequency")
plt.ylabel("Voltage")

xline = np.linspace(min(freq),max(freq),100)
yline = np.polyval(c,xline)

plt.plot(freq, volt, 'b*', alpha = 0.8)
plt.plot(xline, yline)

slope, intercept = c

e = 1.6 * 10**-19

work_function = intercept
planks_constant = slope * e

print("The work function is: ", work_function)
print("Plank's constant is: ", planks_constant)
```

<img width="653" alt="Screen Shot 2024-01-30 at 1 25 34 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/1caa2b0f-4f13-4f22-8d3a-60483c67eafb">

## Histogram of Data 

```python
plt.figure(figsize=(8,6))

"""Assign random numbers to a plot and print the average values & STD"""
gauss_values = np.random.normal(size=1000)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

average_value = np.mean(gauss_values)
std_deviation = np.std(gauss_values)

# add code to plot a vertical line at the average
# use plt.axvline()

plt.axvline(average_value, color = 'red')

"""Plot dotted vertical lines at the (average + STD) and (average - STD)"""
plt.axvline(average_value + std_deviation, color='green', linestyle='dotted', linewidth=2, label='Average + Std')
plt.axvline(average_value - std_deviation, color='blue', linestyle='dotted', linewidth=2, label='Average - Std')
```

<img width="696" alt="Screen Shot 2024-01-30 at 1 30 19 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/afd2e055-98e5-4169-a014-676c02946ecd">

## Multipanel Plot 

```python
"""Plot Sine, Cosine, & Theta on each of their own plots and then all together"""
plt.figure(figsize=(10,8))

"""Assign values using the math library"""
theta = np.linspace(0, 10, 100)
sin = np.sin(theta)
cos = np.cos(theta)
tan = np.tan(theta)

plt.subplot(2,2,1)

plt.plot(theta, sin, color='red')
plt.title('Subplot 1 - Sin(theta)')

plt.subplot(2,2,2)

plt.plot(theta, cos, color = 'blue')
plt.title('Subplot 2 - Cos(theta)')

plt.subplot(2,2,3)

plt.plot(theta, tan, color = 'green')
plt.title('Subplot 3 - Tan(theta)')

plt.subplot(2,2,4)

plt.plot(theta, sin, label='sin(theta)', color='red')
plt.plot(theta, cos, label='cos(theta)', color = 'blue')
plt.plot(theta, tan, label='tan(theta)', color = 'green')
plt.title('Subplot 4 - Sin(theta), Cos(theta), & Tan(theta)')
```

<img width="893" alt="Screen Shot 2024-01-30 at 2 11 59 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/b076ca79-7c0d-4af7-b124-c8c8ea96bee4">

<img width="859" alt="Screen Shot 2024-01-30 at 2 12 42 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/86f218bf-e527-4ad7-8dbe-413f6daf68dc">

## 3D Plots

```python
fig = plt.figure()

"""Set the projection equal to 3D and plot the values"""
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

plt.title('Circular Motion of Sine & Cosine in 3D')
```

<img width="431" alt="Screen Shot 2024-01-30 at 2 14 37 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/c19af00c-c8c4-42ae-a0cd-35eceedb2dd7">
