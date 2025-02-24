# Lab 01: Python Review
## Goals
The goal of this lab was to review python basics. These included the following methods:
* python syntax
* markdown
* formatted print statements
* loops
* conditionals
* functions
* basic plotting

To begin, we loaded in our go-to python packages pyplot and numpy using the code below:
~~~python
import matplotlib.pyplot as plt
import numpy as np
~~~
Several scrambled cells were then re-written to make them work. We also utilized formatted print statements such as 
~~~python
myage = 24 # Or fill in your age here

print(f"My age is {myage}")
~~~
to generate clean, easily readable outputs. For this cell, the output was "My age is 24". 

Next, we experimented with Markdown to familiarize ourselves with colab's text program. Using one asterisk for italics, two for bold, and three for both, we wrote some basic sentences. We also created a bullet list using horizontal dashes for each list item entry, and through markdown's built in LaTex language, wrote out some clean kinematic equations.

# Markdown
(1 point each)

1. Write out some text in bold, italics, and both.
**I am bold**

*I am fancy*

***I am part-bold, part-fancy***

1. Make a bullet list.

- elephant
- tiger
- zebra
-lion

1. Write out some (3 or more) kinematic equations from Gen Phys I using LaTeX. You can reference a more complete list of
symbols [here](https://artofproblemsolving.com/wiki/index.php/LaTeX:Symbols).

$\vec{F}= m\vec{a}$

$V_f^2=V_i^2+2ad$

$V_f=V_i+at$

$x=x_0 + v_0 t + 1/2at^2$

$E=mgh+1/2mv^2$

## Formatted Printing
We then further experimented with formatted print statements. A particularly nice feature of formatted printing is being able to select how many decimal places to print to. For example,
~~~python
# we can limit the number of decimal places that it prints
# in the statement below, I ask python to print the first two digits after the decimal point
print(f"my ratio = {myratio:.2f}")
~~~
returns a print statement that reads "my ratio = 3.33" as our ratio was set to 10/3.

## Lists
We then worked with lists using one consisting of ten numbers in the Fibonacci sequence, and one consisting of word phrases from Edgar Allen Poe's "The Raven". Lists can be either numbers (floats) or letters(strings). 
~~~python
fib = [1,2,3,5,8,13,21,34,55,84]
~~~
~~~python
 words = ['Once upon a ','midnight dreary ','while I pondered ','weak and weary']
~~~
Python also allows you to start empty lists, which can then be filled with elements using the append function. This method is shown in the code below

~~~python
# Make an empty list and use the append function to add to it the following numbers.
# 16
# 25
# 121
# 169
# 225

list1=[]
list1.append('16')
list1.append('25')
list1.append('121')
list1.append('169')
list1.append('225')

print(list1)
~~~
Each append statement fills in the lowest unfilled index in the list. This code returned the list ['16','25','121','169','225'].
We also worked with sublists. This essentially takes two(or more) lists and combines them into one. 
~~~python
# Make a list of two lists. Add to the first ``sub" list the following words
# 'One'
# 'Two'
# 'Three'
#  and add to the second list
# 1
# 2
# 3
list2=[['One','Two','Three'],[1,2,3]]

~~~
With sublists, we can reference specific datapoints using a two index reference. For example, to print out the last entry of the second list, which is the number 3, we used
~~~python
# Print out the entry with 3
list2[1][2]
~~~
## Loops
Next, we worked with loops. Loops are a very useful python technique that allows you to perform specific operations over specified indices. First, we used a while loop to print out the even numbers up to ten. 
~~~python
# Use a while loop to print out the even numbers from 0-10 (inclusive)
number=0
while number<=10:
  print(number)
  number += 2
~~~
Then, we used a for loop to do the same.
~~~python
# Use a for loop with the range function to print out the even numbers from 0-10 (inclusive)
for number in range(0,11,2):
  print(number)
~~~

Loops can also be used for string manipulations. The following code takes all the word phrases from our earlier string list to construct the first two lines of Poe's "The Raven".
~~~python
# Put all the entries in the following list into a single string and print that string, using a for loop.
words = ['Once upon a ','midnight dreary ','while I pondered ','weak and weary']
output = ""
for word in words:
  #print(word)
  output = output + word
  print("output = ", output)

~~~

## Conditionals
Next, we looked at conditionals. Conditionals are a logic-based program that allow us to fact-check our code in a way. 
~~~python
# Test to see what is larger (without printing the answers to the
# multiplication to the screen)
#
# 25*32
# or
# 17*49
#
# Print which product is larger to the screen.
25*32>17*49
print("17*49 is larger than 25*32")
~~~
The first line of code returns a "False" statement, indicating that 25 times 32 is less than 17 times 49. If it was greater, the return statement would read "True". 

We can also use conditionals to check if two values are equal to each other.
~~~python
# Are these two strings equal? If not write some code to figure out what is different.
x = "00000000000000000000000000000000000000000000000000"
y = "00000000000000000000000000000000000000000000O00000"
x==y
~~~
The output reads "False" because there is a O in y, but not in x, as checked with the following code:
~~~python
print('O' in x)
print('O' in y)
~~~
where we get a "False" return for the first line and a "True" return for the second line.

## Functions
Next, we experimented with functions. The following code is a function that converts a measurement in feet to miles. 
~~~python
# Your code here

def feet2miles(feet=0):
  return feet/5280


# This part is for testing the above.

m = feet2miles(5280)
print(m) # Should be 1

m = feet2miles(1)
print(m)

m = feet2miles(1000)
print(m)

#m=feet2miles()
#print(m)
~~~
We see our input variable is called feet, and it has been given a default value of 0. This means if we don't enter an input value, then it will calculate for zero feet. We could have just have easily called the input variable f, or ft, or banana. It is a placeholder for whatever input value we are trying to calculate.

A key feature of functions is that we are able to enter an input value as an array, as in the following code.
~~~python
# Make an array of values in feet, ranging from 1000 to 20000, in steps of 1000
# using the np.arange function
myfeet = np.arange(1000,20000,1000)

# Use your feet2miles function to create a second array,
# which is the equivalent of myfeet but is instead mymiles
# this should be only one line of code!
feet2miles(myfeet)
~~~
This cell generates an array of values of mile conversions based on 1000 feet to 20000 feet in intervals of 1000. Therefore, our output array has 19 values, as it stops before the stopping index of 20000.

## Plotting
Next, we experimented with basic python plot commands by formulating simple kinematic equations for a ball thrown vertically up from a cliff. We then plotted the acceleration, velocity, and position of the ball relative to the time. The position vs time graph and code is shown below, as it is the most complicated and best representation of the plotting methods. 

~~~python
plt.figure()
t=np.linspace(0,4,50)
h=50+15*t-9.8*t**2
plt.plot(t,h)
plt.xlabel("time")
plt.ylabel("position")
~~~
![image](https://github.com/user-attachments/assets/976b8f10-da8a-4528-ad4d-fdac535fc107)

By making t a linspace, we make it easy to incorporate into our position formula. For this, the time values range from 0 to 4, with 50 steps.

Finally, we experimented with subplots using sine and cosine functions. Subplots allow us to plot multiple graphs within one figure. 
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

The image above shows the sine graph on top, the cosine graph in the middle, and both plotted together on the bottom. 
