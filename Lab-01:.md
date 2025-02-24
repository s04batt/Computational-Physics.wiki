#
Goals:


~~~python
# Your code here

theta= np.linspace(0,2*pi,100)

plt.figure()

plt.subplot(3,1,1)
plt.plot(theta, np.sin(theta),"bo", markersize= 4, alpha= .5)
plt.subplot(3,1,2)
plt.plot(theta, np.cos(theta), "k*");
plt.subplot(3,1,3)
plt.plot(theta, np.cos(theta), "k*");
plt.plot(theta,np.sin(theta), "bo")
~~~

![image](https://github.com/user-attachments/assets/6b26de81-b0bf-4262-97d4-fc3c49cd9b26)
