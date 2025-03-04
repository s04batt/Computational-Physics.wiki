# Lab 4: 2d Projectiles

## Goals
The goal of this lab was to use the Euler Method to analyze a 2d projectile motion problem. For 2d projectile motion, we need to consider the position and velocity components in both the x and y directions. The Euler formulas for the x-direction are 

$$x[i]=x[i-1]+v_x[i-1]*dt$$
$$v_x[i]=v_x[i-1]+a_x()*dt$$

Where the empty parentheses following the acceleration variable, $a_x$, refer to input variables that will be defined later. 

To begin, the necessary python packages were loaded according to the following cell:
~~~python
# import numpy and pyplot here
import numpy as np
import matplotlib.pyplot as plt
~~~
We then assigned values to several parameters necessary for the calculations:

~~~python
# enter the mass, radius of cannon ball
m = 13 # what is a good value for the mass of a cannon ball
r = 0.3 #radius of cannon ball

# enter acceleration
g = 9.8

# enter initial conditions
theta0_deg = 30 # degrees
v0 = 700. #m/s for a cannon ball
# convert angle to radians - numpy functions need angle in radians!
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

# calculate the initial x and y velocities
v0x = v0 * np.cos(theta0)
v0y = v0 * np.sin(theta0)

# enter time step dt
dt = .01
~~~
The mass and radius of the cannonball are in kg and meters, respectively. g refers to the gravitational constant, and the values for v0 and theta0_deg were pre-loaded into the notebook. Because we are working in 2-dimension, the individual velocity components for the x and y directions are calculated separately. The problem concerns a cannonball launched from a 100 meter cliff, hence the value for y0, and a value of 0 was assigned to x0 for simplicity. 



## Air Resistance
Once our packages were loaded in, and our parameters set, we needed to calculate the coefficient of air resistance to implement the effects of drag force by the following cell:
~~~python
# calculate B2 here and save it as myB2
C=0.5
rho=1.225
A=np.pi*r**2
myB2=.5*C*rho*A
~~~
Rho is the density of air at sea level and A refers to the cross-sectional area of the projectile, in this case a cannonball of radius 0.3 meters, or about a foot. 

## X and Y Acceleration
Because of the effects of air resistance, our problem contains both an x and y acceleration. The following code was run to calculate the y acceleration:
~~~python
# write your function to calculate the vertical acceleration
def ay(v,vy,m,B2):
  "calculates vertical acceleration based on drag and gravity"
  drag=-(B2/m) * v * vy
  ay= (drag-g)/m
  return ay
~~~
The calculation of the horizontal acceleration is similar to the vertical. Unlike the y acceleration, however, the x acceleration does not incorporate a gravitational component.

~~~python
# write your function to calculate the horizontal acceleration
def ax(v,vx,m,B2):
  "calculates horizontal acceleration: no gravitational component"
  drag=-(B2/m) * v * vx
  ax= (drag)/m
  return ax
~~~

## Calculate
Next, it was time to write our function to compute the Euler solutions for position and velocity. Because of the influence of air resistance, which results in a horizontal acceleration component, we cannot accurately determine a time, tmax, to stop the calculation. Therefore, the code incorporates a while loop that makes it run until the value of y reaches 0, which represents the cannonball hitting the ground. 

~~~python
# write your calculate function to compute the Euler solution for position and velocity
# NOTE: this function will initialize the x/y position and velocities as empty lists
def calculate(x0,y0,v0x,v0y,dt):
  "Euler solution for position/velocity"
  x=[x0]
  y=[y0]
  vx=[v0x]
  vy=[v0y]
  i=1
  v=[v0]
  while y[i-1]>=0:
    x.append(x[i-1] + vx[i-1]*dt)
    vx.append(vx[i-1] + ax(v[i-1],vx[i-1],m,myB2)*dt)

    y.append(y[i-1] + vy[i-1]*dt)
    vy.append(vy[i-1] + ay(v[i-1],vy[i-1],m,myB2)*dt)

    v.append(np.sqrt(vx[i-1]**2 +vy[i-1]**2))
    i=i+1
  return x,y,vx,vy
~~~

In previous notebooks, we have set up the positional and velocity arrays using the "zeros" function of numpy, which generates an array of zeros based on an input value, in our case tmax. Due to our inability to reliably predict a tmax value for this problem, we instead initiate the arrays as index one. We set the initial values for the x and y positions and velocities in the first four lines of the code, and the overall velocity, v, initial value is set to v0. Within our while loop, we use the Euler method contained within an "append" command to continually calculate the next value and add the values to our index one arrays until the value of y equals zero. 


## Plotting
We then call our function and assign the output arrays to variables. To analyze the model, the x vs y positions are plotted.

![image](https://github.com/user-attachments/assets/37de6032-bdf9-44c5-b464-c795aafd6782)

This is how we would expect a model with drag force to behave. We see that the initial launch results in a relatively linear ascent to the trajectory peak. As the cannonball starts to fall back to ground, the gravitational effect of the vertical acceleration dominates its positioning. The x velocity diminishes and its descent becomes increasingly straight-down. To further illustrate this, the x and y velocities were also plotted against each other. 

![image](https://github.com/user-attachments/assets/d07ba412-1385-4d66-8fc0-8ccbaa0cb987)

The trajectory of the cannonball starts at the upper right corner of the velocity graph. The initial launch above the horizon results in strong initial velocity in both the x and y directions. The overall velocity component then deteriorates as it approaches its peak, which is represented at the point that vy(on the y-axis) equals zero. At this point, we see that there is still some horizontal velocity. This horizontal velocity diminishes to near zero as the vertical velocity goes negative, representing the cannonball on its descent towards the ground. Looking at the graph, the final velocity seems to be just under 50 meters per second almost entirely in the y-direction. 

## Exploring Range
We wanted to see how a varying launch angle affects the trajectory of the cannonball. The following cell creates an array of launch angle values and then calculates the corresponding initial velocity components using a for loop.

~~~python
#
theta0_deg = np.arange(15,90,15)
theta0 = np.radians(theta0_deg)
for i in range(len(theta0)):
  v0x=v0*np.cos(theta0)
  v0y=v0*np.sin(theta0)
~~~

Our calculate function was then run using x0(0), y0(100), and our new values for v0x and v0y. The outputs were then saved as variables and the x vs y positions plotted for each angle. The graph below shows the results:

![image](https://github.com/user-attachments/assets/36dbddbd-8c74-4b8c-a7e8-7f9a06eaccf2)

As seen in the graph, a higher launch angle results in less horizontal displacement but more vertical displacement than a lower launch angle. For the 75 degree launch angle, the ascent and descent trajectories are almost reflections. This is the most "straight up and down" trajectory. The 15 degree launch angle covers the greatest horizontal ground, just barely edging out a launch angle of 30 degrees in this category. This suggests that perhaps a value between these two would be optimal launch angle for maximum displacement. For no air resistance in a vacuum, the ideal launch angle is 45 degrees. So an ideal launch angle with air resistance might be roughly 50 to 60 percent of this value. 
