This lab was designed to practice coding with random functions. Particularly, we wanted to model a random walk in 1-d, and a random walk in 2-d. We began by loading in our typical python packages, numpy and matplotlib. 

## Part 0: Random Numbers

Numpy contains several random generative number functions. One is random.random, which returns a random number between 0 and 1. There is also random.randint, which allows you to set a range of integer values to return. To begin, we wrote a function to simulate a six-sided dice roll. 

~~~python
# your function rolldie here
def rolldie():
  result=np.random.randint(1,7)
  return result
~~~

The function uses random.randint to return an integer between 1(inclusive) and 7(exclusive). We then used the following for loop to append a list to store the result of our rolldie function ten, one-hundred, and one-thousand times.

~~~python
# call your function and make your plot here
ten_rolls=[]
for i in range(10):
  ten_rolls.append(rolldie())
hundred_rolls=[]
for i in range(100):
  hundred_rolls.append(rolldie())
thousand_rolls=[]
for i in range(1000):
  thousand_rolls.append(rolldie())

plt.figure(figsize=(10,4))
plt.subplot(1,3,1)
plt.hist(ten_rolls,bins=np.arange(1,8))
plt.title('ten rolls')
plt.xticks([1,2,3,4,5,6])

plt.subplot(1,3,2)
plt.hist(hundred_rolls,bins=np.arange(1,8))
plt.title('one hundred rolls')
plt.xticks([1,2,3,4,5,6])

plt.subplot(1,3,3)
plt.hist(thousand_rolls,bins=np.arange(1,8))
plt.title('one thousand rolls')
plt.xticks([1,2,3,4,5,6])
~~~

The results for each trial(10,100,1000 rolls) are shown in the histograms below.

![image](https://github.com/user-attachments/assets/b05f088e-07e9-4e9b-b69e-34d5b217bacb)


## Part 1: Random Walk 1-d

Next, we wanted to simulate a random one dimensional walk. The conditions of our random walk is that the walker can take a step of length 1 in the positive(right) or negative(left) direction. We set up our function so that there is an equal chance for our walker to go either direction for any given step. Our function is shown below:

~~~python
# Your randomwalker function here
def randomwalker(Nsteps=100,stepsize=1):
  x=np.zeros(Nsteps)
  for i in range(1,Nsteps):
    random=np.random.random()
    if random<0.5:
      x[i]=x[i-1]-stepsize
    else:
      x[i]=x[i-1]+stepsize
  return x
~~~
The function works by initializing an array of zeros equal to our Nsteps, which is defaulted to 100. A for loop is then used that draws a random number between 0 and 1. We set conditions so that if the number is less than 0.5, the walker will take a step to the left, and if it is greater than 0.5, they step to the right.
We then tested our function by assigning its output to two variables, walker_1 and walker_2. The walker's steps were then plotted together. The results are shown below:

![image](https://github.com/user-attachments/assets/66179558-735b-41a9-9fae-47c539ea1e87)

Next, we used our randomwalker function to calculate the mean square distance for a large ensemble of walkers to see if any patterns arise out of the randomness. The following python cell was created:

~~~python
Nwalkers = 500
Nsteps = 100
# create an array xsq_sum to store 100 values of the x^2
xsq_sum=np.zeros(Nsteps)
x_sum=[]
# create a loop to call your function 500 times (or Nwalkers times)
for i in range(Nwalkers):
  x=randomwalker()
# after each call, square the x values that are returned and add them to xsum
  xsq_sum+=x**2
# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave=xsq_sum/Nwalkers
~~~
This code cell calls our randomwalker function 500 times through a for loop. It then takes the square of the output for each walk and adds them together. We then plotted this value versus the number of steps, and used polyfit to generate a linear fit to the data. 

![image](https://github.com/user-attachments/assets/dad66dcd-cbdd-4330-bac5-6b6bf4ec3712)

We determined that the best fit line has an approximate slope of 1, suggesting some pattern even with a random function.
We then repeated the above step for step sizes of 2, 3, and 4 to compare how they would change. The plot of all three together are shown below:

![image](https://github.com/user-attachments/assets/f72afce5-e14b-40f2-a149-1fe331caaa6a)

The relative best fit slopes for step sizes of 2, 3, and 4 were 3.8, 8.8, and 16.6, meaning as the step size is increased, the slope of the x squared plot increases. It is possible that the slope is proportional to two raised to the step size, but it is hard to determine from these outputs alone. 

## Random Walk in 2-d

Next, we simulated a random walk in two dimensions using the following function:

~~~python
# write a function randomwalker2d here
def randomwalker2d(Nsteps=100,stepsize=1):
  x=np.zeros(Nsteps)
  y=np.zeros(Nsteps)
  for i in range(1,Nsteps):
    random=np.random.random()
    if random<0.25:
      x[i]=x[i-1]-stepsize
    if .25<=random<.5:
      x[i]=x[i-1]+stepsize
  for i in range(1,Nsteps):
    random=np.random.random()
    if .5<=random<.75:
      y[i]=y[i-1]-stepsize
    if random>=.75:
      y[i]=y[i-1]+stepsize
  return x,y
~~~
The function initializes arrays for both the x and y directions. A for loop is then set up, but this time, it divides the random.random range into 4 subranges to make our walker go 1 step length up, down, left, or right. Both arrays are then returned as the function output. A scatter plot of the 2-d random walk in shown below:

![image](https://github.com/user-attachments/assets/cff70044-0cb0-4c36-a359-c3b81c597a9f)

We then tried to determine how the displacement scales with step size like above. Because we are now working in 2 dimensions, the x and y displacements were added in quadrature before repeating the same processes from above. We called this total displacement r squared, and the results for step sizes of 1, 2, and 3 are shown below:

![image](https://github.com/user-attachments/assets/dc093539-c49e-40b7-8150-9153a720cb85)
 
As you can see, higher step size for 2-d random walk motion will result in higher overall displacement than lower step size. 

