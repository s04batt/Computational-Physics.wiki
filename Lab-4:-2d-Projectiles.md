# Lab 4: 2d Projectiles

## Goals
The goal of this lab was to use the Euler Method to analyze a 2d projectile motion problem. For 2d projectile motion, we need to consider the position and velocity components in both the x and y directions. The Euler formulas are 

$$x[i]=x[i-1]+v_x[i-1]*dt$$
$$v_x[i]=v_x[i-1]+a_x()*dt$$

Where the empty parentheses following the acceleration variable, $a_x$, refer to input variables that will be defined later. 

To begin, several parameters were assigned values within the following code cell:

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
These are the values we need for our functions.

## Air Resistance
The coefficient of air resistance, B2, was calculated using the following block of code
~~~python
# calculate B2 here and save it as myB2
C=0.5
rho=1.225
A=np.pi*r**2
myB2=.5*C*rho*A
~~~
Rho is the density of air at sea level and A refers to the cross-sectional area of the projectile, in this case a cannonball of radius 0.3 meters, or about a foot. 

## Y Acceleration
~~~python
# write your function to calculate the vertical acceleration
def ay(v,vy,m,B2):
  "calculates vertical acceleration based on drag and gravity"
  drag=-(B2/m) * v * vy
  ay= (drag-g)/m
  return ay
~~~


## X Acceleration

~~~python
# write your function to calculate the horizontal acceleration
def ax(v,vx,m,B2):
  "calculates horizontal acceleration: no gravitational component"
  drag=-(B2/m) * v * vx
  ax= (drag)/m
  return ax
~~~

## Calculate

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
## Plotting
![image](https://github.com/user-attachments/assets/37de6032-bdf9-44c5-b464-c795aafd6782)

![image](https://github.com/user-attachments/assets/d07ba412-1385-4d66-8fc0-8ccbaa0cb987)

## Exploring Range
![image](https://github.com/user-attachments/assets/36dbddbd-8c74-4b8c-a7e8-7f9a06eaccf2)
