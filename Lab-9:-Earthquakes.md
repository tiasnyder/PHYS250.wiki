# Goal 

The goal of this lab was to examine how factors such as soil conditions can amplify the magnitude of earthquakes over long distances like the one in Mexico City. By examining the seismic wave data and using the Fourier transform, we can find the dominant frequencies compared to the natural frequencies of the buildings. This information will tell us at what story level, buildings become a larger risk for damage due to resonance.

# Overview 

## Part 1

The first part of this lab involved downloading a datafile for earthquakes that occured from 1984 to 1986. The only earthquakes that were included were ones with a magnitude greater than 2.5. Once the data was uploaded, we used the plt.scatter to visualize the magnitude of the earthquake versus its longitude and latitude. The data showed that certain areas seemed to have more frequent earthquakes than other areas. The code for creating a scatter plot with the data as well as the graph it produced is below.

```python
plt.scatter(equakes['latitude'],equakes['longitude'],s=equakes['mag'])
plt.xlabel('Latitude')
plt.ylabel('Longitude')
plt.title('Visualizing Earthquakes')
```

<img width="615" alt="Screenshot 2024-04-09 at 10 05 16 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/618c5cde-cce1-4471-8ae2-5c586713f985">

QUESTION

What can you conclude about the positions of the earthquakes on the surface of the Earth? Are the earthquakes distributed evenly across the surface? Explain.

ANSWER

According to the figure, the earthquakes are not distributed evenly across the surface. The plot shows that the magnitude of the earthquakes is stronger at certain latitudes and longitudes compared to others. Therefore, some surfaces of the Earth experience stronger magnitudes.

In order to further interpret the data, we needed to create a histogram of the magnitudes of the earthquakes to show what magnitudes were most frequently occuring. This can help us analyze what is normally expected for the magnitude of an earthquake verus what is unusual.

```python
# plot histogram of magnitudes
mybins = np.arange(2,9,0.5)
plt.hist(equakes['mag'], bins=mybins)
plt.yscale('log')

plt.xlabel('Magnitude')
plt.ylabel('Frequency (log scale)')
plt.title('Histogram of Earthquake Magnitudes')

count = 0
for i in range(len(equakes['mag'])):
    if (equakes['mag'][i] > 2.5) and (equakes['mag'][i] == 8):
        count += 1 

fraction = count / len(equakes['mag'])
print('The fraction of all earthquakes with a magnitude greater than 2.5 and equal to 8 is:', fraction)
```

<img width="839" alt="Screenshot 2024-04-09 at 10 08 55 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/23cc81ee-5752-4d96-89c9-5825f512f25a">

QUESTION

The Mexico City earthquake had a magnitude of 8. How common are earthquakes of this intensity?

To answer this quantitatively, calculate the fraction of all earthquakes with  𝑚𝑎𝑔>2.5  that have a magnitude equal to 8.

ANSWER

The Mexico City earthquake had a very uncommon magnitude as seen on the histogram. The bar is the closest bar to zero which indicates that earthquakes of this strength are pretty rare.

## Part 2

The next datafile that we want to analyze is the seismic waves from the earthquake that effected Mexico City. his file contained data for the measurement number, time of measurement, acceleration, velocity, and the displacement of the wave. The plots for each of the graphs is below. 

```python
plt.figure(figsize=(5,15))

plt.subplot(3,1,1)
plt.plot(mex_equakes['time'],mex_equakes['accel'],'r',label='Acceleration vs Time')
plt.xlabel('Time (s)')
plt.ylabel('Acceleration (cm/s^2)')
plt.title('Acceleration vs Time')
plt.legend()

plt.subplot(3,1,2)
plt.plot(mex_equakes['time'],mex_equakes['vel'],'c',label='Velocity vs Time')
plt.xlabel('Time (s)')
plt.ylabel('Velocity (cm/s))')
plt.title('Velocity vs Time')
plt.legend()

plt.subplot(3,1,3)
plt.plot(mex_equakes['time'],mex_equakes['displ'],'g',label='Displacement vs Time')
plt.xlabel('Time (s)')
plt.ylabel('Displacement (cm))')
plt.title('Displacement vs Time')
plt.legend()
```
<img width="504" alt="Screenshot 2024-04-09 at 10 12 16 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/da5afa0d-5e6b-4a63-875b-a9e2d6fb0fb7">


<img width="497" alt="Screenshot 2024-04-09 at 10 12 30 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/0baf9bac-8b87-4d2b-927f-e03dd25ba8ed">

<img width="498" alt="Screenshot 2024-04-09 at 10 12 43 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/169c173d-161e-4f16-9c13-d1df0c28ad8f">

QUESTION

Can you notice any oscillations in the time series data? If so, what is the approximate period of the oscillations?

ANSWER

In the time series data, some oscillations can be seen more visibly in the displacement graph. The approximate period of the oscillations from the graph seems to vary slightly because the wave is seismic. However, it can be seen that the period of each oscillation is between about 7-10 seconds.

Using this data, we can use the Fourier transform to determine the frequency spectrum of the seismic data. This is important because we will be able to see how the frequencies compare to the Nyquist frequency and the amplitudes of the peaks. The code for generating these new graphs is below: 

```python
# your code to calculate fft here
accel_fft = np.fft.rfft(mex_equakes['accel'])
vel_fft = np.fft.rfft(mex_equakes['vel'])
displ_fft = np.fft.rfft(mex_equakes['displ'])

n = len(mex_equakes['time'])
f = np.arange(int(n/2)+1)*(1/((mex_equakes['time'][1] - mex_equakes['time'][0])*(n-1)))

# your code to plot the results here for frequencies up to the Nyquist frequency
plt.figure(figsize=(5,15))

plt.subplot(3,1,1)
plt.plot(f,np.abs(accel_fft))
plt.ylabel('Acceleration (cm/s^2)')
plt.xlabel('Time (s)')
plt.title('Acceleration Frequencies up to the Nyquist Frequency')

plt.subplot(3,1,2)
plt.plot(f,np.abs(vel_fft))
plt.ylabel('Velocity (cm/s)')
plt.xlabel('Time (s)')
plt.title('Velocity Frequencies up to the Nyquist Frequency')

plt.subplot(3,1,3)
plt.plot(f,np.abs(displ_fft))
plt.ylabel('Displacement (cm)')
plt.xlabel('Time (s)')
plt.title('Displacement Frequencies up to the Nyquist Frequency')

# plotting rYa vs frequency
rYa = np.fft.rfft(mex_equakes['accel'])
rYv = np.fft.rfft(mex_equakes['vel'])
rYd = np.fft.rfft(mex_equakes['displ'])

N = len(mex_equakes['time'])

# create dt for time between each sample
dt = mex_equakes['time'][1] - mex_equakes['time'][0]

f_sample = 1/dt
frequency = np.fft.rfftfreq(len(mex_equakes),d=1/f_sample)

plt.figure(figsize=(5,15))

plt.subplot(3,1,1)
plt.plot(frequency,np.abs(rYa))
plt.xlabel('frequency')
plt.ylabel('rYa')
plt.title('rYa versus Frequency')

plt.subplot(3,1,2)
plt.plot(frequency,np.abs(rYv))
plt.xlabel('frequency')
plt.ylabel('rYv')
plt.title('rYv versus Frequency')

plt.subplot(3,1,3)
plt.plot(frequency,np.abs(rYd))
plt.xlabel('frequency')
plt.ylabel('rYd')
plt.title('rYd versus Frequency')
```

<img width="539" alt="Screenshot 2024-04-09 at 10 16 07 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/951f7ff6-b694-4093-882a-55ab35b00063">

<img width="541" alt="Screenshot 2024-04-09 at 10 16 22 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/8583e628-f96c-4887-9686-b81ac199e082">

<img width="544" alt="Screenshot 2024-04-09 at 10 16 36 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/2fd1cb28-5ceb-4c16-b3bf-3684bcf2413f">

<img width="507" alt="Screenshot 2024-04-09 at 10 17 27 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/cc88ecd2-2fd0-4292-aa43-f12184a880a3">

<img width="502" alt="Screenshot 2024-04-09 at 10 17 40 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/c6cb10d7-4647-4915-9c69-65267e95ecb8">

<img width="503" alt="Screenshot 2024-04-09 at 10 17 50 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/253cbeef-6739-416a-b1db-336f962177d7">

In order to more clearly see the peaks we must zoom in on the frequency range where the amplitudes appear to be the greatest. We can do this by using the plt.xlim() function. The code and the new graphs are below: 

```python
plt.figure(figsize=(5,15))

plt.subplot(3,1,1)
plt.plot(frequency,np.abs(rYa))
plt.xlim(0,1)
plt.xlabel('frequency')
plt.ylabel('rYa')
plt.title('rYa versus Frequency')

plt.subplot(3,1,2)
plt.plot(frequency,np.abs(rYv))
plt.xlim(0,1)
plt.xlabel('frequency')
plt.ylabel('rYv')
plt.title('rYv versus Frequency')

plt.subplot(3,1,3)
plt.plot(frequency,np.abs(rYd))
plt.xlim(0,1)
plt.xlabel('frequency')
plt.ylabel('rYd')
plt.title('rYd versus Frequency')
```

<img width="518" alt="Screenshot 2024-04-09 at 10 20 17 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/8b81eca9-08e7-4a77-9330-be0fea526a2a">

<img width="519" alt="Screenshot 2024-04-09 at 10 20 30 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/5631d66a-6d88-47f8-943d-08be1e9f9841">

<img width="513" alt="Screenshot 2024-04-09 at 10 20 51 PM" src="https://github.com/tiasnyder/PHYS250/assets/93004853/138bd4b8-1340-4ba6-8ba1-cd435233c24f">


As you can see in the graphs above, the frequencies are much more readable because the large amplitudes are targeted. As a result, we can compare the frequency to the period since they are inverses.

QUESTIONS

At what frequency is the amplitude maximum? Over what range in frequencies does the Fourier spectrum show large amplitudes?

After applying the fourier transform, the frequency with a maximum amplitude is around 0.49 on the displacement graph. The largest amplitudes are in the range from 0 to 1 which is why we had to use the plt.xlim in order to see the peaks more clearly.

Are the frequencies the same for the acceleration, velocity, and displacement data?

The frequencies appear to be the same for acceleration, velocity, and displacement. However, the shape of the graphs differ slightly in terms of the peaks.

Convert the range of dominant frequencies of the acceleration into a corresponding range in periods, where  𝑓=1/𝑇 .

In order to convert the dominant frequencies of the acceleration into a range in periods, we can rearrange the equation  𝑓=1/𝑇  to  𝑇=1/𝑓 . If we do this for each frequency, we can then develop acceleration, velocity, and displacement versus period graphs.

## Part 3 

The scaling relation for resonant frequency/period and the number of stories that a building has is given by: f = 10/N(stories) or T = 0.1*N(stories) 

QUESTIONS

Based on this, what size buildings would resonate if another similar earthquake struck near Mexico City?

If we consider another similar earthquake striking near Mexico City, buildings with a number of stories such that their resonant frequency or period matches closely with the dominant frequencies of the earthquake waves would be susceptible to resonance. In this case, buildings with heights around 7-15 stories experienced the most damage. We determined this by examining where the highest peaks occurred during the earthquake. However, after applying the fourier transform, we saw that rYa, rYv, and rYd all had peak values that were about half for the frequency that corresponded to spikes in the amplitude. Therefore, the number of stories would be around 20-25 which means more damage occured because of the resonance.

What changes, if any, would you recommend to the building code regarding the construction of new multistory buildings? Justify your response.

In order to reduce the damage if another earthquake were to hit, I believe that making shorter-story building would be important. As we said above, less stories will lead to a higher frequency. However, after applying the fourier transform we know that frequencies greater than one will have a lower amplitude on the rYa, rYv, and rYd graphs. Therefore, lower story buildings will have less chance for buildings to resonate and cause damage.

## Part 4 

### Why are we analyzing the seismic data?

The point of analyzing the seismic data from the Mexico City earthquake is to assess its impacts on buildings for future precautions. If earthquakes are common in an area, then it is important to see their magnitudes and frequencies. This is so that buildings being restructured can follow a code that will result in potentially less damage next time. 

### Summary of the Lab

	In order to complete this lab, we first needed to open the data file and examine the magnitudes of the earthquake over different latitudes and longitudes. From here, we were able to create a histogram to show the average magnitude of the earthquake. This is important for establishing how dangerous the earthquakes usually range from for restructuring the town. Then, we analyzed the seismic data which included the acceleration, velocity, and displacement of the earthquake. This data helped us to calculate the Fourier transform in order to see how the frequencies ranged. By zooming in on the largest peaks, we were able to find that lower story buildings will result in less damage. This is because the buildings will not resonate as much if they are shorter because their frequency is higher. In other words, frequency and amplitude are inverse of each other so a large frequency yields a lower amplitude. An adjustment for the building code in and around Mexico City should be building shorter buildings. This makes sense not only because of the resonance but also if buildings do fall, less stories will result in less damage around neighboring areas. It also makes it easier for people to get out of the building if it is in danger of falling down.