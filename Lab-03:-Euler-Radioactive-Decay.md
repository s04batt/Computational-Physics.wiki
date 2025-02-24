# Lab 03: Euler Radioactive Decay
## ODE's
This lab studied the integration of ordinary differential equations using the Euler Method. An ordinary differential equation is one that is dependent on only one variable: in our case time. If we know the starting position of our system, and how the system is changing with time, then we can use the Euler Method to step forward and predict where the system will exist at a certain point in the future. 

## Radioactive Decay
For this lab, we analyzed radioactive decay through the Euler Method. In an exponential decay, the number of surviving nuclei can be represented by the formula  
$$\frac{dN}{dt}=-\frac{N}{\tau}$$.
By separation of variables, we can resolve this equation to 
$$N(t)=N_0e^{-t/\tau}$$

## Taylor Expansion
Taylor Series Expansions provide a useful way of solving differential equations. By using infinitesimal time stamps, we can step forward in time to predict how our system will behave. The Taylor Expansion of the previous formula is $$N(t+\Delta t)=N(t)+\frac{dN}{dt}\Delta t$$. Substituting from above, we can rewrite this as $$N(t+\Delta t)=N(t)-\frac{N}{\tau}\Delta t$$

## General Form of the Euler Method
The general form of the Euler Method, as it concerns our problem of radioactive decay, is 

$$n[i]=n[i-1] - n[i-1]/\tau *dt$$

where n refers to the number of remaining nuclei and i refers to a specific index value. For time, the Euler equation is 

$$t[i]=t[i-1] + dt$$

where our timestep, dt, is now added instead of multiplied. 

## Initialize
To begin, the following code was written:

~~~python

def initialize(N0,tao,tmax,dt):
  nsteps=int(tmax/dt)
  t=np.zeros(nsteps)
  n_nuclei=np.zeros(nsteps)
  n_nuclei[0]=N0
  return t, n_nuclei
~~~
This initializes our time and nuclei arrays to be filled with data. The first entry in the nuclei array is set to N0. 

## Calculate
Using the Euler general forms, the following calculate function was written:

~~~python

def calculate(t, n_nuclei, dt, tao):
  for i in range(1,len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tao * dt
    t[i] = t[i-1] + dt
  return t, n_nuclei
~~~

This code loops through the nuclei and time arrays, filling in the data. 

## Main Program
We then defined our input variables for our initialize function:
~~~python
############################################################
# This is your main program that will call the functions.
############################################################



# define initial values
N0 =100
tao = 1
tmax = 5
dt = .05

# call initialize function
init=initialize(N0,tao,tmax,dt)
# call your calculate function
results=calculate(init[0],init[1],.05,1)
results
~~~~
By calling the initialize and calculate functions, we fill in the arrays with data that describes the radioactive decay. As you can see, we started with 100 nuclei with a decay half life of 1, and ran the program out to a time value of 5 with timesteps of .05. 

## Plotting

We then plotted the results to graphically determine the relationship between time elapsed and remaining nuclei. The graph below shows the data generated from the Euler method, as well as that determined from our differential formula.

![image](https://github.com/user-attachments/assets/515a6040-2a84-4758-a3a6-6399b5f6490b)

As you can see, the Euler Method appears to be a very accurate model for this datatype.

## Timestep Accuracy
Finally, we ran some code to determine how the value for the timestep affects the results of the model. The graph below was generated using timestep values of 0.05, 0.2 and 0.5 seconds. The analytic solution is also shown for reference.

![image](https://github.com/user-attachments/assets/c0c3560c-9761-4ac0-a474-384d93e6bb39)

The smaller the timestep, the more accurate the data representation. This makes sense, as a more dramatic step forward will lead to greater inaccuracies in the calculation of the differential. 


