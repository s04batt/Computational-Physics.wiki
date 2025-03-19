# Lab 05: Simple Harmonic Oscillator - Mass on Spring
## Goals
This lab aimed to analyze simple harmonic motion of a mass on a spring using the Euler and Euler-Cromer Methods and comparing the results with the analytic solution for position vs time. 

## Part 1: Analytic Solution
The general solution for an oscillating mass on a spring is 

$$x(t)=Acos(\omega t - \phi)$$

Where the position, x, at a point in time, t, is dependent on A, the amplitude of the oscillation, and the cosine term. $\omega$ refers to the angular frequency and $\phi$ is the phase constant, which describes where in the oscillation the mass begins. 

As per usual, our python packages were loaded in according to the cell below:

~~~python
# import your modules here
import numpy as np
import matplotlib.pyplot as plt
~~~

Using pip, we imported the wget program, which allows us to load in datafiles.

~~~python
!pip install wget
import wget
~~~

We then imported a file containing time, position, velocity and acceleration data for a simple harmonic oscillator using wget.

~~~python 
!wget https://raw.githubusercontent.com/rfinn/computational_physics/refs/heads/main/data/shm_mass_spring_good.csv
~~~

Astropy was used to read in the data in the file.

~~~python
# use astropy to read in your data file
from astropy.io import ascii
data = ascii.read("shm_mass_spring_good.csv",delimiter=',')
~~~

The column names were then re-assigned to be more easily called. Additionally, the positional mean was subtracted from the position values so as to redefine the equilibrium position for the spring at 0. 

~~~python
# save the time and position data
time = data["Time(s)"]
position = data["Position(m)"]
velocity = data["Velocity(m/s)"]
# subtract the mean of the position from the position
position=position-np.mean(position)
~~~
