## Goals
The goal of this lab was to analyze the seismic data from the 1985 Mexico City earthquake. Using Fourier analysis, we determined the dominant frequencies associated with the earthquake, and compared them with known frequencies of buildings to determine building code recommendations. 

## Part 1: Earthquakes from 84-86
We began by loading in a datafile containing information on earthquakes from the years 1984 to 1986, and making a plot of the latitude-longitude locations of these earthquakes. 

![image](https://github.com/user-attachments/assets/7be16578-285e-49a2-81ed-a98a68b05bb0)

We see from the latitude-longitude plot that the earthquakes are not evenly distributed, but are instead concentrated in certain locations on the planet.
Next, we made a histogram of the earthquake's magnitude distribution, which is shown below.

![image](https://github.com/user-attachments/assets/d29d8c70-a2a8-477a-9fe2-1ff9a6841402)

We see that most of the earthquakes fall between magnitude 3 and 6. Since we are focused on earthquakes of devastating power, we ran the following code to determine the percentage of earthquakes that are of magnitude 8.

~~~python
percentage_8=len(equakes[equakes['mag']==8])/len(equakes['mag']) * 100
print(f"The percentage of earthquakes with magnitude of 8 is {percentage_8}%")
~~~

We find that the percentage of earthquakes of magnitude 8 is only .01%. Still, the devastation that these earthquakes can cause make looking into preventative measures crucial. 

## Analyzing Seismic Waves

In this section, we analyzed a datafile containing seismic graph information on the 1985 Mexico City earthquake. After reading in the datafile, we plot the acceleration, velocity, and displacement amplitudes versus time. 

![image](https://github.com/user-attachments/assets/960b6f55-2056-420c-940d-585557ba4351)

By setting concise axis limits, we determined the oscillation period to be approximately 1.5 seconds. 
Next, we used python's Fourier transform functions to analyze the frequency spectrum of the seismic data. The Fourier transform was determined with the following cell: 

~~~python
Y_accel = np.fft.rfft(seismo['accel'])
Y_vel = np.fft.rfft(seismo['vel'])
Y_dis = np.fft.rfft(seismo['displ'])

P_accel = np.abs(Y_accel)
P_vel = np.abs(Y_vel)
P_dis = np.abs(Y_dis)

n=len(seismo['time'])

dt =seismo['time'][1]-seismo['time'][0]

freq = np.fft.rfftfreq(n, d = dt)
~~~

We then plotted the amplitudes with respect to frequency. 

![image](https://github.com/user-attachments/assets/c9c6a50c-37ef-457d-b3c6-f8a371cb12f8)

The Fourier spectrum has a maximum amplitude at 0.5Hz, and continues to show large amplitudes up to a frequency of less than 1Hz. The frequencies across the three plots are the same. In the following plot, we see the dominant range of frequencies. 

![image](https://github.com/user-attachments/assets/27ab95fd-0c84-4026-a109-0a0ccc03f129)

## Building Code Recommendations

The scaling relation for resonant frequency and number of stories in a building is 

$$f_0=\frac{10}{N}$$

Where N is the number of stories. For period, the scaling relation is 

$$T_0=0.1N$$

Based on these relations and our Fourier spectrum, which shows resonant frequency of 0.5Hz, building of 20 stories would resonate if hit by another earthquake like the 1985 Mexico City one. Based on this data analysis, newly constructed buildings should be made less than 20 stories. 

