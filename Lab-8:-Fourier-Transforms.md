# Goal

The goal of this lab is to understand the basic idea of the fourier transform which says that nearly all functions can be written as the sum of cosine and sine functions. 

# Overview & Important Figures 

## Summing Cosine Functions

The general form of a cosine function is f(t) = Acos(omega*t+phi). We will make three different cosine functions over the range 0 < t < 4. We must create a time array for this range with 100 steps, set the angular frequencies to [pi,2pi,4pi], set the amplitudes to [0.5,1,0.75], and the phase shifts to [pi/2,pi,3pi/2]. This will create three different cosine functions which can then be summed together in order to show how the Fourier Transform works. 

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

This graph shows each of the individual cosine functions as well as sum of each function. It's important to notice the relationship between points on the summed graph versus the amplitude, frequency, et cetera on each individual function. 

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

This graph is important because it takes the summed wave and applies the Fourier Transform to it. In other words, this allows us to see how individual frequencies are presented in the sound. We can then take these frequencies to make necessary adjustments for signal filtering or compression. 

<img width="562" alt="Screenshot 2024-03-18 at 10 56 36 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/787c77a3-3428-4b73-8a4b-de3fd2fdf6a4">

### Which frequencies have a significant amplitude (coefficient > 0.10)?

The frequencies with a significant amplitude include 1.2, 1.4, and 1.9 Hz. 

### How do these frequencies relate to the frequencies of the three waves that you used to create the summed wave?

These frequencies relate to the frequencies of the three waves that were summed together because it means that each individual cosine function may have a similar frequency. 

### How does the amplitude of the Fourier coefficients relate to the amplitude of the three cosine waves that were summed to create the summed wave?

The amplitude of the Fourier coefficients relates to the amplitude of the three cosine waves that were summed because it relies on the relative strength of the frequency components. Therefore, if one wave has a significantly larger amplitude than the Fourier coefficient will have a larger magnitude. 

## Analyzing the periodicity in sunspots

```python 
# wget command here
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt
```

```python
# code to read in file
# save the month as month and the number of sunspots as nspots
data = np.loadtxt('sunspots.txt')

# Extract month and number of sunspots
month = data[:, 0]
nspots = data[:, 1]
```

```python
# make your graph here
plt.figure()
plt.plot(month,nspots,label='Number of Sunspots vs Month')
plt.xlabel('Month')
plt.ylabel('Number of Sunspots')
plt.grid()
plt.legend()
```

<img width="570" alt="Screenshot 2024-03-18 at 11 09 04 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/f7b22b4b-7a48-4f0e-8736-66d0008dea8c">

### Analyze the number of sunspots using the Fourier transform 

```python
# run fft on nspots
Y = np.fft.fft(nspots)
```

```python
# copy code from part 2 to convert the output of fft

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

# convert the frequency to period: period = 1/frequency
period = 1/frequency

# plot the power versus period, rather than versus frequency
plt.figure()
plt.plot(period[0:-1],power,label='Power vs Period')
plt.xlabel('Period')
plt.ylabel('Power')
plt.grid()
plt.legend()
```

<img width="567" alt="Screenshot 2024-03-18 at 11 10 11 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/791fa175-7298-4da2-a188-46609ba2a218">

### The Fourier coefficients should indicate that there is one period that has a higher amplitude than the others. Compare this period to the period you estimated from the graph of the number of sunspots versus time. Compare your period with the known value.

According to the graph above, the period with a higher amplitude is around 0.3.  From the number of sunspots versus month graph, the period seems to be about every 200 months. 

## Build a Square Wave from Cosine Functions

Almost every wave can be represented as a series of sine/cosine functions. We will create a square wave by summing sine waves of various frequencies and amplitudes. 

```python
T = 1 # Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T

# try adding 50 sine functions together
t = np.linspace(0,4*T,400)
sum_sin = np.zeros(len(t))

for i in range(1,100,2):
  # compute a new sine function
  sum_sin += a0/i*np.sin(2*i*w0*t)

  # plot the sine versus time
  plt.plot(t,sum_sin)

  # add the new function to the sum

# plot the sumwave vs time
plt.plot(t,sum_sin,label='Sum of Sine Waves')
plt.xlabel('Time')
plt.ylabel('Position of Summed Wave')
plt.legend()
```

This graph allows us to see different behaviors in the graph relating to energy levels by playing around with frequencies and amplitudes. This can be seen towards the max and min of the graph which is displayed with different colors. You can also see the original sine function in blue because it appears to display the most normal pattern .

<img width="586" alt="Screenshot 2024-03-19 at 11 07 18 AM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/e4c1ddc9-7cff-4318-a8b7-1ac5fa83ccb0">

## Analyzing Sound of Musical Instruments 

We will download two sound files which play the same note on a piano and trumpet. Then, we will plot the waveforms of each. 

```python
# wget files
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt 

# load files
piano_data = np.loadtxt('piano.txt')
trumpet_data = np.loadtxt('trumpet.txt')
```

```python
# plot the waveforms
plt.figure(figsize=(10,4))

plt.subplot(1,2,1)
plt.plot(piano_data)
plt.title('Piano')

plt.subplot(1,2,2)
plt.plot(trumpet_data)
plt.title('Trumpet')
```

<img width="728" alt="Screenshot 2024-03-19 at 11 08 55 AM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/48dcf546-bf30-4816-bde3-deebb874e48b">

### Analyze the frequency spectrum 

Using the fft function, we will calculate the frequency array for the piano and trumpet. 

```python
# compute the Fourier transform
piano = np.fft.fft(piano_data)
trumpet = np.fft.fft(trumpet_data)
```

```python
# convert the output from fft to a frequency spectrum
# plot power vs frequency

# piano 
n = len(piano_data)
power = abs(piano)
TMAX = (len(piano))/44100
df = 1/TMAX
freq = np.arange(int(n/2))*df

plt.figure(figsize=(10,4))
plt.subplot(1,2,1)
plt.plot(freq,power[:int(n/2)],label='Power vs Frequency for Piano')
plt.xlabel('Frequency')
plt.ylabel('Power')
plt.legend()

# trumpet
n = len(trumpet_data)
power = abs(trumpet)
TMAX = (len(trumpet))/44100
df = 1/TMAX
freq = np.arange(int(n/2))*df

plt.subplot(1,2,2)
plt.plot(freq,power[:int(n/2)],label='Power vs Frequency for Trumpet')
plt.xlabel('Frequency')
plt.ylabel('Power')
plt.legend()
```

<img width="727" alt="Screenshot 2024-03-19 at 11 10 17 AM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/9d2935a7-0e2c-4a75-b668-5c9adbc8cc87">

## Questions

### 1.) Discuss what one can conclude about the sound of the trumpet and piano based on their frequency spectra.

Based on the frequency spectra for both the piano and trumpet, the trumpet makes a louder, more intense sound. By looking at the graph, the power that comes from the trumpet is way greater than for the piano. 

### 2.) Both instruments are playing the same musical note. From your Fourier transform results, calculate what note they were playing.

Based on a musical note versus frequency table found online, the instruments are playing the A4/B4 chord which is a frequency around 470 Hz.

### 3.) Is the note in the audible range?

According to the tone generator and sources online, the human ear can hear frequencies from 20-20,000 Hz. Therefore, this note is in the audible range. 

## PART 2: Coding Your Own FFT

```python
def dft(y):
  """
  PARAMETERS
  y: array giving amplitude at evenly spaced time intervals

  RETURN
  c: fourier coefficients

  """
  from numpy import zeros
  from cmath import exp,pi

  N = len(y)

  c = np.zeros(N//2+1,complex)

  for n in range(N//2+1):
    for m in range(N):
      c[n] += y[m]*exp(-2j*pi*m*n/N)

  return c
```

```python
# rebuild sum of 3 cosine waves here
om = np.array([np.pi,2*np.pi,4*np.pi])
Twave = 2*np.pi/om
print(Twave)
amp = [0.5,1,0.75]
phi = [np.pi/2,np.pi,3*np.pi/2]
phi = np.zeros(len(om))
t = np.linspace(0,4,100)
plt.figure()
sumwave = np.zeros(len(t))
for i,o in enumerate(om):
  y = amp[i]*np.cos(om[i]*t+phi[i])
  sumwave += y
  plt.plot(t,y,label=f"cos wave {i}")
plt.plot(t,sumwave,lw='3',color='k',ls='-',label='Sum',alpha=0.5)
plt.legend()
```

This graph, similar to the one earlier in the lab, creates three new cosine functions and shows the sum of them together. 
<img width="560" alt="Screenshot 2024-04-05 at 1 18 20 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/757f9bd5-3f62-4942-a561-e1e389fa2f06">

```python
# pass your y array into your dft function
c = dft(sumwave)

# compare the output from your function with the output from np.fft.fft
# plot the frequency spectrum for both
compare = fft(sumwave)

plt.figure()
plt.plot(c,label='DFT',ls='--',lw='2')
plt.plot(compare,label='FFT',lw='1')
plt.xlabel('Frequency')
plt.ylabel('Power')
plt.grid()
plt.legend()
```

This graph takes the discrete fourier transform of the summed function by converting the signal into its frequency domain representation shown below. It can also be seen the the DFT and FFT both create the same Power versus Frequency graph. However, the DFT function takes way longer to run compared to the FFT function. 
<img width="560" alt="Screenshot 2024-04-05 at 1 19 56 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/90a0eb1c-0c17-41e9-ad3d-9c75ba521444">

## Inverse Fourier Transform

The inverse fourier transform does just as it sounds. It takes the power versus frequency that was created using the fourier transform and converts it back to its original form for amplitude versus time. 

```python
Y = np.fft.rfft(sumwave)
ynew = np.fft.irfft(Y)

plt.figure()
plt.plot(t,ynew,'ko',label='IFFT')
plt.plot(t,sumwave,label='Original Sumwave',lw='1')
plt.xlabel('Time')
plt.ylabel('Amplitude')
plt.grid()
plt.legend()
```

The graph shows the points provided by using the inverse fourier transform function versus the original sum wave. It can be seen that all of the points from the inverse fourier function correspond to a point on the original summed wave. 

<img width="573" alt="Screenshot 2024-04-05 at 1 24 54 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/1dfabb95-fd45-45e5-b699-04798d1ed738">

## Filtering noise from a signal

Sometimes, signals are filtered in order to obtain a more clear, neat wave. In order to successfully filter a signal, we will use the np.fft.rfft function in google colab.

The function below shows how to use the np.fft.rfft function in order to clean the signal. 

```python
def filter_noise(y,fmax=10):
  # take the fft
  Y = np.fft.rfft(y)
  # filter noise - any frequencies above fmax
  n = len(t)
  TMAX = (t[1]-t[0])*(n-1)
  df = 1/TMAX
  frequency = np.arange(int(n/2)+1)*df

  Yfiltered = Y.copy()
  Yfiltered[frequency >=fmax] = 0

  # take the ifft of the filtered wave
  yfiltered = np.fft.irfft(Yfiltered)
  # return results
  return yfiltered
```

The graph shows the unfiltered signal which has rough edges and bumps throughout it. However, after applying the function, the signal is clean and appears to be smooth all throughout.
<img width="576" alt="Screenshot 2024-04-05 at 1 31 41 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/5ac4a25d-4751-454e-82c7-9268f9c89787">

