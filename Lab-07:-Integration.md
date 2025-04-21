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

Next, we set up a function to calculate the gaussian distribution. The formula is

$$f(x)=\frac{1}{\sqrt{2\pi\}\sigma}e^{-\frac{1}{2}(\frac{x-\bar{x}}{\sigma})^2}$$

Where $\bar{x}$ is the mean and $\sigma$ the standard deviation. Our function reads

~~~python
def mygauss(x,mean,sigma):
  f=1/(np.sqrt(2*np.pi)*sigma) * np.exp(-0.5*(x-mean/sigma)**2)
  return f
~~~

To test our function, we create an array of x values, then calculate the mean of the array using the numpy mean function. Plugging these into our "mygauss" function, we generate the gaussian distribution. To test the accuracy, we perform our "trap" function on the distribution and compare it to the accepted standard of .682 for one standard deviation using the .isclose command contained within the math package. 

~~~python
x=np.linspace(-1,1,100)
mean=np.mean(x)
mygauss(x,mean,1)
gauss=trap(x,mygauss(x,mean,1))
math.isclose(gauss,.682,rel_tol=.01)
~~~

The output statement is True, meaning our functions work for calculating the normal distribution. We also tried 2 and 3 standard deviations, and compared to the accepted values, with True as the return statements for both. 

## Calculating Area Using Monte Carlo

Lastly, we wanted to write some code to calculate the area under the half circle with the Monte Carlo method, which uses random sampling to generate distributions. The following function was written:


~~~python
# your monte carlo function here
def mcintegrate(x,y,visualize=False):

  if visualize==True:
    plt.figure()
    f=mycircle(x)

    inside_x=[]
    inside_y=[]
    outside_x=[]
    outside_y=[]

    for i in range (0,len(x)):
      if y[i]<=f[i]:
        inside_x.append(x[i])
        inside_y.append(y[i])
      else:
        outside_x.append(x[i])
        outside_y.append(y[i])

    plt.plot(inside_x,inside_y,'bo')
    plt.plot(outside_x,outside_y,'ro')

    x1=np.linspace(-2,2,100)
    y1=mycircle(x1)
    plt.plot(x1,y1,'k-')

    Area=len(inside_x)/(len(inside_x)+len(outside_x))*8
    plt.title(f"Area={Area}")
~~~

The function takes in an x array and a y array with a default parameter relating to the plotting instructions contained within the code. From the x input array, the function uses the "mycircle" function written in Part 2 to generate the corresponding y values, and saves this output as the function f. 

The function then initializes empty arrays that will store the relevant values from our random samples. A for loop then goes through each index of our y input array and the f array generated from the "mycircle" function and compares them. If the y value at a given index is less than the f value at that same index, the program stores both the x and y value in our "inside" arrays. If the y value is higher, the x and y values are stored in the "outside" arrays.

The function then plots the inside and outside y vs x, as well as a reference line for the half-circle circumference. Finally, the area under the half-circle is calculated and printed as the plot's title. 

The following code utilizes np.random.uniform, and was used to generate the input arrays for our Monte Carlo function. This command picks points at random within the given range. 

~~~python
# your code to calculate the area of a half circle using monte carlo
x=np.random.uniform(-2,2,10000)
y=np.random.uniform(0,2,10000)
mcintegrate(x,y,visualize=True)
~~~

After generating our random arrays, we use our "mcintegrate" function to analyze it's effectiveness. The following plot is generated:

![image](https://github.com/user-attachments/assets/a03442e7-787a-46eb-9789-fd6a3d568647)

The area is reported as 6.2912, very close to the accepted value of around 6.28. 