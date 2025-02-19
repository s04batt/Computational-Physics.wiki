# Background
## ODE's
This lab studied the integration of ordinary differential equations using the Euler Method. An ordinary differential equation is one that is dependent on only one variable: in our case time. 
## Taylor Expansion


~~~python
# write function initialize here

def initialize(N0,tao,tmax,dt):
  nsteps=int(tmax/dt)
  t=np.zeros(nsteps)
  n_nuclei=np.zeros(nsteps)
  n_nuclei[0]=N0
  return t, n_nuclei
~~~