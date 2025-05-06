## Part 1: Cosine Wave Transform
This lab used Fourier Transforms to analyze various datatypes. Fourier transforms are a method by which to write a function using sine and cosine waves. We began with a basic summation of cosine waves to introduce the general theory behind the Fourier transforms. The general formula for a cosine wave is 

$$f(t)=Acos(\omega t + \phi)$$

where A is the amplitude of the wave, $\omega$ is the angular frequency, and $\phi$ the phase shift. To incorporate the Fourier method, we coded the following cell to make three cosine waves(f1,f2,f3) over a time array, then summed the waves to make f. 

~~~python
# use linspace to set up time array called t
t=np.linspace(0,4,100)
# set up the three cosine curves
w=[np.pi,2*np.pi,4*np.pi]
A=[0.5,1,0.75]
phi=[np.pi/2,np.pi,3/2*np.pi]
f1=A[0]*np.cos(w[0]*t + phi[0])
f2=A[1]*np.cos(w[1]*t + phi[1])
f3=A[2]*np.cos(w[2]*t + phi[2])
f=f1+f2+f3
~~~

The individual and sum waves were then plotted. The results are shown below:

![image](https://github.com/user-attachments/assets/bf96e4a7-2638-4ad9-8fa2-07017895b09c)

Next, we used numpy's fft functions to calculate the Fourier amplitudes and frequencies. The three fft functions are rfft which returns the amplitudes of the Fourier transform and the component frequencies, rfftfreq which returns a frequency array corresponding to the relative Fourier amplitudes, and irfft which returns the inverse Fourier transform that converts the frequency array back to time data. 

~~~python
# take the FFT of the summed wave by passing sumwave into np.fft.rfft
# save the output into the variable Y

Y = np.fft.rfft(f)

# set power equal to the absolute value of Y
power = np.abs(Y)

# set n equal to the length of the time array
n=len(t)

# calculate the time step between data points
dt =t[1]-t[0]

# use rfftfreq to get the array of frequencies
freq = np.fft.rfftfreq(n, d = dt)


# create a figure showing power versus frequency
plt.figure()
plt.plot(freq,power)
# label the axes
plt.xlabel('frequency')
plt.ylabel('power')
# add a grid using plt.grid()
plt.grid()
~~~

We run rfft on our sum wave to generate the respective amplitudes, setting power equal to the absolute value of the outputs. We then set up a range over which to calculate our frequencies, n, which we set as the length of our time array used to create the cosine wave functions. We then define a time step, dt, by simply taking the difference between successive time values. We then run rfftfreq to get our frequency data, and plot the power relative to the frequency. The results are shown in the graph below:

![image](https://github.com/user-attachments/assets/a7130cd9-186c-4711-8081-c6be61b6a683)

To further illustrate the Fourier transform, we use numpy's inverse fft function to return the original wave. We then plot this, along with our original sum wave, to compare the results. 

![image](https://github.com/user-attachments/assets/c2455cbc-c966-4019-b840-0bee4f2931cb)

The Y-inverse function over plots the original sum wave almost perfectly, showing the effectiveness of these numpy transform functions. 

## Periodicity of Sunspots
Next, we used similar processes to analyze the periodicity of sunspots. Using !wget, we loaded in a datafile containing the number of observed sunspots per month since January 1749. The datafile contains two columns: month and number of sunspots. Using numpy's loadtxt command, we read in the file and reassign the column names to 'month' and 'nspots'. The figure below shows a basic plot of these two variables against each other:

![image](https://github.com/user-attachments/assets/5eeaf83c-96a4-4807-9650-076663100c63)

We then use the same process as Part 1 to calculate the amplitude and frequency values of the sunspots. The frequency values are converted to period by taking the inverse, and then the period converted to years. The number of sunspots are then plotted versus the respective period. 


![image](https://github.com/user-attachments/assets/dc76a9cd-b8ac-44ca-85f3-7f4881ac1867)

We see a sharp peak at around 11 years, which is the known value of the solar cycle. 

## Square Wave

In this part, we created a square wave using the following code:

~~~python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0= 2*np.pi/T
t=np.linspace(0,4,500)
# try adding 50 sine functions together
# let the frequency increase each time, and
# let the amplitude decrease as the frequency increases
sum=0
for i in range(1,100,2):
  # compute a new sine function


  sine=np.sin(i*t*w0)/i
  sum += sine
  # plot the sine versus time
  plt.plot(t,sine)
  # add the new function to the sum

# plot the sumwave vs time
plt.plot(t,sum,color='k')
~~~

The code uses a for loop to continually add sine functions together until the desired square wave is created. The square wave is shown below:

![image](https://github.com/user-attachments/assets/fed4ce9e-9cc8-4676-88f0-0cd5e5b1ebb3)


## Analyzing Sound

You can also use Fourier transforms to analyze sound. In this section, we downloaded two files containing a note played on a piano and a trumpet. The graph below shows the waveforms of each instrument.

![image](https://github.com/user-attachments/assets/c131e1fa-d68e-4c5b-8376-e907ff0bbd58)

We then used our python Fourier functions to reduce the waveforms.

![image](https://github.com/user-attachments/assets/06070ee5-37aa-4570-9896-ea50cc33aa58)

![image](https://github.com/user-attachments/assets/4c9ca889-bd9d-4bb8-a5fd-fe3eaee8d4f5)

Based on the graphs, it seems the piano is louder, but the trumpet has more harmonics.




