# Lab 06: Planetary Motion 
## Goals
The goal of this lab was to model the motion of a planet orbiting a star. We start with the Earth's motion around the Sun, later adapting our code to fit other planets' orbits around their stars. It is assumed that the Sun (or other central body) is at a fixed position. 

## Creating Our Functions

We start by loading in our usual python packages.

~~~python
# import numpy and pyplot
import numpy as np
import matplotlib.pyplot as plt
~~~

Because we are working in 2-dimensions, our initialize function must contain 2 position and velocity arrays.

~~~python
# write your initialize function here
def initialize(x0,y0,v0x,v0y,tmax,dt):
  nsteps=int(tmax/dt)
  t=np.zeros(nsteps)
  x=np.zeros(nsteps)
  y=np.zeros(nsteps)
  vx=np.zeros(nsteps)
  vy=np.zeros(nsteps)
  x[0]=x0
  y[0]=y0
  vx[0]=v0x
  vy[0]=v0y
  return t,x,y,vx,vy
~~~

To determine the separation between the Earth and Sun (or other 2-body systems for later models), we created a distance function that simply adds the x and y separations in quadrature. Because we have positioned the Sun at a fixed origin point for our model, the x and y separations are simply the x and y positions of the revolving body at a point in time. The distance function is shown below.

~~~python
# write your distance function here
def distance(x,y):
  r=np.sqrt(x**2 + y**2)
  return r
~~~

From here, we write a calculate function with an optional "cromer" argument that is defaulted to "True". This calculate function will generate the array values for our 2-dimensional positions and velocities. 

~~~python
# write your calculate function
def calculate(t,x,y,vx,vy,dt,cromer=True):
  for i in range(1,len(t)):
    r=distance(x[i-1],y[i-1])
    t[i]=t[i-1]+dt
    vx[i]=vx[i-1]-4*np.pi**2*x[i-1]*dt/r**3
    vy[i]=vy[i-1]-4*np.pi**2*y[i-1]*dt/r**3
    x[i]=x[i-1]+vx[i]*dt
    y[i]=y[i-1]+vy[i]*dt
    if cromer==False:
      x[i]=x[i-1]+vx[i-1]*dt
      y[i]=y[i-1]+vy[i-1]*dt

  return t,x,y,vx,vy
~~~

Next, we wrote a function to set up our plots. In previous labs, our plots were simply generated through our main program. However, working in 2-dimensions would require us to rewrite a multitude of graphs for each system, so a graphing function was set up to minimize time spent. 

~~~python
# write your make_plots function here
def make_plots(t,x,y,vx,vy):
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.subplot(1,3,1)
  plt.scatter(x,y,c=t,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')
  plt.plot(0,0,'bo')
  plt.axis('equal')

  plt.subplot(1,3,2)
  plt.scatter(t,x,label='x')
  plt.scatter(t,y,label='y')
  plt.scatter(t,np.sqrt(x**2 + y**2),label='radius')
  plt.xlabel('time')
  plt.ylabel('position')
  plt.legend()

  plt.subplot(1,3,3)
  plt.scatter(t,vx,label='xvel')
  plt.scatter(t,vy,label='yvel')
  plt.scatter(t,np.sqrt(vx**2 + vy**2),label='total_vel')
  plt.xlabel('time')
  plt.ylabel('velocity')
  plt.legend()
~~~

This function creates a 3-subplot graph, the first containing the x vs y values to display the orbital arrangement color-coded to time, the second containing the x and y positions plotted vs time, as well as the total separation generated from our distance function, and the third the x and y velocities with respect to time, as well as the total velocity which is also calculated using quadrature addition. 

A main function was then created which would call all of the previous 3 functions (initialize, calculate, make_plots) in one fell swoop.

~~~
# write your main function here
def main(x0,y0,v0x,v0y,tmax,dt,cromer=True):
  t,x,y,vx,vy=initialize(x0,y0,v0x,v0y,tmax,dt)
  t,x,y,vx,vy=calculate(t,x,y,vx,vy,dt,cromer=cromer)
  make_plots(t,x,y,vx,vy)
~~~

Again, the purpose of this function is merely that of a time-saver, allowing us to not have to continually reassign our function outputs to variables, instead only inputting the one set of arguments. 

## Modeling the Earth-Sun System 

Now that our functions are created, it is time to set our input parameter values and analyze the results. The positional inputs are set up for units of AU, and the velocity inputs for units of AU/yr. The Earth orbits the Sun at a separation distance of 1AU. For simplicity, we set our initial y position to 0 and our initial x position to 1AU, representing the Earth in horizontal alignment with the Sun. At this point, the direction of the orbital velocity is entirely in the y direction, with a value $2\pi$, the circumference of a circle with radius 1. Our tmax value was set to 2, representing a 2 year timeframe, and dt was set to .01, or about 3 days. The results are shown below. 

![image](https://github.com/user-attachments/assets/f670688c-e551-4a52-abb9-672af41e86f7)

We see in the graph that the Earth's orbit around the Sun with these parameters creates what appears to be a perfect circle. The orbital radius remains consistent throughout at a value of 1AU. Likewise, the overall magnitude of the orbital velocity remains consistent throughout, at a value just above 6AU/yr. 

### Modifying Initial Velocity 
Next, we wanted to see how adjusting the initial velocity would affect the orbit of the Earth around the Sun. Keeping all other parameters the same, we ran our main program with two different values for y velocity: $2\pi$ -1 and $2\pi$ +1. The resulting graphs for $2\pi$ -1 and $2\pi$ +1, respectively, are shown below. 

![image](https://github.com/user-attachments/assets/f19c461a-4268-4926-bf90-4b3e4c9619ca)

![image](https://github.com/user-attachments/assets/56c17da1-d78e-4409-95d5-c01e0370d17d)

When the initial orbital velocity value is decreased, we see that it "shifts" the orbit to the right, with the Earth's initial position being at max separation. On the other hand, when the initial velocity is increased, the shift occurs to the left, with the Earth's initial position being at minimum separation. 

According to Kepler's 1st Law of Planetary Motion, the planets of our solar system orbit the Sun in elliptical orbits, with the Sun at one foci. We see from these graphs that when the initial velocity is adjusted from the circular orbit value of $2\pi$, elliptical orbits result, consistent with Kepler's 1st. From this, we can assume that the ellipticity of an orbit is related to the orbital velocity value. 

Kepler's 2nd Law of Planetary Motion states that planets sweep out equal areas over equal timeframes. Essentially, this means that planets travel faster when close to the Sun, and slower when far away. Our results are also consistent with Kepler's 2nd, as indicated by the "shifts" mentioned above. 

### Orbital Model Stability: Euler vs Euler-Cromer
We wanted to see how stable the orbital model stayed over differing time frames, so the initial velocity was reset to $2\pi$, and the tmax value set to 2, 3, and 4 years to analyze if there were any differences. There were none, and as such, I am not going to display the resulting graphs as they provide no new information or insights outside of this fact. This suggests the Euler-Cromer as a reliable method for modeling  planetary orbits. 

The Euler-Cromer is reliable for modeling planetary motion, but how does the Euler method stack up? Recall from earlier that our calculate function has an optional Cromer argument defaulted to True, with an "if" command for the Euler method. Setting tmax to 4 years and keeping our initial velocity at $2\pi$, we set the Cromer argument to False, and analyze the results.

![image](https://github.com/user-attachments/assets/4bd89359-712a-4eb4-9f4e-e01710e999fe)

Using the Euler Method results in a "broken" orbital, as seen in the graph. Analyzing the pattern, it shows that the Earth's orbital radius will continually increase until it eventually exits the solar system. But we know this is not true. Therefore, it can be said that the Euler Method is unreliable for modeling long-term planetary orbits. 




