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

Next, we were ready to plot our data and analyze the system. The plot is shown below:


![image](https://github.com/user-attachments/assets/8adb0a3d-eb48-47ff-a536-932f54e28013)

From the plot, we visually determined what the values for the amplitude and period were. Omega was then calculated by dividing the period into $2\pi$.

We then created a function using the formula for the simple harmonic motion from above and the values determined.

~~~
# write a function to calculate the position of the SHO
# input = A, omega, phi, t
# return = position
def SHO_pos(A,omega,phi,t):
  pos=A*np.cos(omega*t-phi)
  return pos
~~~

Using a linspace of 5 seconds with 100 points, we then plotted the analytic solution.

![image](https://github.com/user-attachments/assets/c12d648b-b8f3-48fe-a90c-fa325bfd5d55)

## Part 2: Euler Method

To analyze the system using the Euler Method, we first needed to create a function that defines the acceleration of the spring. The acceleration is determined by Hooke's Law, and is dependent on the mass, spring constant, and displacement from the equilibrium position. 

~~~python
# acceleration function here
# write the multi-line comment at the beginning
def acceleration(k,m,x):
  "calculates acceleration of harmonic oscillator"

  acceleration=-(k*x)/m

  return acceleration
~~~

Next, we wrote a function to initialize arrays for time, position and velocity. 

~~~python
# write your initialize function
# be sure to include your multi-line comment string

def initialize(x0,v0,tmax,dt):
  """
  description:
initializes time, position, velocity arrays
  parameters:
x0,v0,tmax,dt
  return:
t,x,v

  """
  nsteps=int(tmax/dt)
  t=np.zeros(nsteps)
  x=np.zeros(nsteps)
  v=np.zeros(nsteps)
  x[0]=x0
  v[0]=v0

  return t,x,v
~~~

The Euler Method function was then written into a 'calculate' function, as shown below.

~~~
# write your calculate function here
def calculate(t,x,v,k,m,dt):
  """
  description:
calculates and fills out time,position,velocity arrays using Euler Method
  parameters:
t,x,v,k,m,dt
  return:
  t,x,v
  """
  for i in range(1,len(t)):
    t[i]=t[i-1]+dt
    x[i]=x[i-1]+v[i-1]*dt
    v[i]=v[i-1]+acceleration(k,m,x[i-1])*dt

  return t,x,v
~~~

The cell below is the main program for the Euler Method. It uses the amplitude and period values from part 1, sets the initialize parameters for initial position and velocity to the first value in our position and velocity arrays, and assigns variable names to the function outputs. The position is then plotted with respect to time, and overlayed with the analytic solution from part 1.

~~~python
# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = position[0]
vx0 = velocity[0]

# set the amplitude, mass and spring constant to the values from Part 1
A = .044
m = .150
k = (omega**2)*m

# Enter the period you determined from Part 1
T = .75
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*T


# call initialize
time,xpos,xvel=initialize(x0,vx0,tmax,dt)


# call calculate
time,xpos,xvel=calculate(time,xpos,xvel,k,m,dt)

# plot position versus time
# set the figure size to (8,6)
plt.figure(figsize=(8,6))
plt.plot(time,xpos,label='function')



# overplot your analytic solution from Part 1
plt.xlabel('time')
plt.ylabel('position')
plt.plot(t,pos,label='analytic')
plt.legend()
~~~

![image](https://github.com/user-attachments/assets/904448db-92d2-4442-b2c6-436dde27973a)

The Euler Method plot diverges from that of the analytic solution with succeeding oscillations. This suggests that perhaps the Euler Method fails at properly modeling simple harmonic motion. To further detail this, we considered the fact that the total energy of this system should be conserved, and that the energy is represented by

$$E=KE + PE = \frac{1}{2}mv**2 + \frac{1}{2}kx**2$$

If Total Energy is conserved, plotting energy vs time should result in a horizontal line. However, the resulting graph differs, and is shown below:

![image](https://github.com/user-attachments/assets/63ea7d54-f18d-4449-a5c0-3295364ab7f7)

This further highlights the Euler Method's inability to properly model simple harmonic motion of a mass on a spring. But perhaps there is a way to adjust the Euler method to accurately model SHM.

## Part 3: Euler-Cromer Method

The Euler-Cromer Method is an alternate method for modeling systems of motion. It works especially well for oscillating systems such as a mass on a spring. Our written function for the Euler_Cromer calculate is shown below:

~~~python
# your euler_cromer_calculate

def euler_cromer_calculate(t,x,v,k,m,dt):
  """
  description:
calculates euler_cromer method for simple harmonic oscillator
  parameters:

  return:
  """

  for i in range(1,len(t)):
    t[i]=t[i-1]+dt
    v[i]=v[i-1]+acceleration(k,m,x[i-1])*dt
    x[i]=x[i-1]+v[i]*dt


  return t,x,v
~~~

There are two key differences when re-writing the Euler formulas as Euler-Cromer: velocity is calculated before the position, and, when calculating position, the i index is used for velocity instead of i-1. The main program for the Euler-Cromer was ultimately the same as the Euler, so I will not show it again here. The resulting graph is shown below:

![image](https://github.com/user-attachments/assets/4ef01673-da53-4215-b50e-52b4aa33c401)

As seen in the graph, the Euler-Cromer appears to be a much more accurate model for harmonic oscillation of a mass on a spring. To further highlight this, the total energy was again plotted vs time for our new method, and overlayed with the previous method's energy vs time. 

![image](https://github.com/user-attachments/assets/0e8c84bc-5067-462c-b16f-c12553d997c7)

The Euler-Cromer Method shows a relatively horizontal line for Energy vs Time, showing the effectiveness of this model. 


