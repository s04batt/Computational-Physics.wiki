# Lab 07: Integration

The goal of this lab was to experiment with numerical integration through the trapezoid method and python integration packages. As usual, we load in the necessary python packages:

~~~python
# import your modules here
import numpy as np
import matplotlib.pyplot as plt
import math
~~~

## Trapezoid Integration Method

To begin, we wanted to write a function for the trapezoid method of integration. The formula for the trapezoid method is 

$$area=height\frac{base+top}{2}$$

Where the height can be correlated to the distance being integrated over on the x-axis, and the base and top components are the vertical sides of the trapezoid. Our function, then, can be expressed as the python function shown below:

~~~python
# write your function here
def trap(x,y):
  z=0
  for i in range(1,len(x)):
    z+=(y[i]+y[i-1])*(x[i]-x[i-1])/2
  return z
~~~

Here, x and y are both arrays, with the y array corresponding to the base and top of successive intervals(y[i-1] being the i-1 index base and the i index top). 

## Area Under a Half-Circle

To test our trap function, we first created a function to define the y-values of a half-circle given a set of x-values. The general equation for a circle is 

$$r^2=x^2+y^2$$

Solving for y, we get

$$y=\sqrt{r^2-x^2}$$

We set the radius as an optional parameter with a default value of 2, as seen in the following function:

~~~python
# write your function mycircle here
def mycircle(x,r=2):
  y=np.sqrt(r**2-x**2)
  return y
~~~

We then set up an array of x-values to calculate the corresponding y-values using the mycircle function, and plugged both into our trap function in accordance with the following cell:

~~~python
x=np.linspace(-2,2,100)
y=mycircle(x)
A_experimental=trap(x,y)
print(f"The area under the circle is {A_experimental:.5f}")
~~~

Which resulted in an area calculation of 6.27644, very close to the theoretical area of $2\pi$ for a radius 2 half-circle. The percent error was calculated as 0.10753%. 

Even though our initial calculation was very accurate, we wanted to see if decreasing the x-array spacing would make it even closer to the theoretical value. So we increased the number of points in our x-array to 1000 over the same range, and reran the calculation. The results show a 0.00335 percent error, suggesting that the more intervals used over the same region of integration, the more accurate the integration. 

## Integral of Gaussian Distribution



~~~python
def mygauss(x,mean,sigma):
  f=1/(np.sqrt(2*np.pi)*sigma) * np.exp(-0.5*(x-mean/sigma)**2)
  return f
~~~
