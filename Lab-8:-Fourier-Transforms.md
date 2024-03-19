# Goal

The goal of this lab is to understand the basic idea of the fourier transform which is that almost all functions can be written as the sum of cosine and sine functions. 

# Overview & Important Figures 

## Summing Cosine Functions

The general form of a cosine function is f(t) = Acos(omega*t+phi). We will make three different cosine functions over the range 0 < t < 4. We must create a time array for this range with 100 steps, set the angular frequencies to [pi,2pi,4pi], set the amplitudes to [0.5,1,0.75], and the phase shifts to [pi/2,pi,3pi/2].

```python
# use linspace to set up time array called t
t = np.linspace(0,4,100)

# set up the three cosine curves
omega = [np.pi,2*np.pi,4*np.pi]
A = [0.5,1,0.75]
phi = [np.pi/2,np.pi,3*np.pi/2]

# use function to calculate cosine
def cosine(t,A,omega,phi):
  cos = A*np.cos(omega*t+phi)
  return cos 

cos1 = cosine(t,A[0],omega[0],phi[0])
cos2 = cosine(t,A[1],omega[1],phi[1])
cos3 = cosine(t,A[2],omega[2],phi[2])

# use function to calculate cosine sum 
sum_cos = np.zeros(len(t))

for i in range(len(omega)):
    sum_cos += cosine(t, A[i], omega[i], phi[i])
```

```python
# create your graph here
plt.figure()

plt.plot(t,cos1,label='cos #1')
plt.plot(t,cos2,label='cos #2')
plt.plot(t,cos3,label='cos #3')
plt.plot(t, sum_cos, color='black', linestyle='--', label='Sum of Cosines')
plt.xlabel('Time')
plt.ylabel('Position')
plt.title('Cosine Graphs')
plt.legend()
```

<img width="574" alt="Screenshot 2024-03-18 at 10 52 35 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/2c6e31f9-87ae-4fb8-a5b1-e767f5270b6f">

## Compute the Fourier Transform of the Summed Wave 

Using numpy's fft function, we can compute the Fourier transform of the summed wave.

```python
# get the FFT of the summed wave
# save the output into the variable Y
Y = np.fft.fft(sum_cos)

#######################################################
## the following code will help convert the output from
## fft into a result we can interpret
#######################################################

n=len(t)

power = np.abs(Y[1:int(n/2)])/(n/2+1) # the power

# the following code converts the time array to a frequency array
TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(n/2))*df


# create a figure showing power versus frequency
# label the axes
# add a grid using plt.grid()
plt.figure()

plt.plot(frequency[0:-1],power,label='Power vs Frequency')
plt.xlabel('Frequency')
plt.ylabel('Power')
plt.grid()
plt.legend()
```

<img width="556" alt="Screenshot 2024-03-18 at 10 54 10 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/cb2fe070-9c9a-49d7-bd76-4ddab778b997">

### Which frequencies have a significant amplitude (coefficient > 0.10)?

