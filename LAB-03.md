# Goals:

The goal of this lab was to get an understanding of ordinary differential equations. They tell us how a variable is being changed due to one variable such as position. In this lab we used Taylor series along with Euler method to model systems that do change with time. Taylor series are quite useful because it helps to approximate the function as an infinite sum of its calculated terms by using the calculated terms of its derivatives at one point. Similarly, the Euler method is a way to approximate the answers to ordinary differential equations. By using the Euler method we can predict the next value using the current value. 

## Euler Method:

we used the Euler method to calculate the no of nuclei survived after the radio active decay. To show the number of nuclei survived changes with the time we used the equation. 

$$ \frac{dN}{dt} = - \frac{N}{\tau} $$

in this equation

* N = number of nuclei present

* $\tau$ = half-live of the nuclei

this equation can be integrated to get the analytical solution of how nuclei changes with time.

$$ N(t) = N_0 e^{-\frac{t}{\tau}} $$

Here Euler method is using the current value of N(t) and Δt at the current point to estimate the next point.

# Overview:

We began with writing a code which prepared the radioactive decay ordinary differential equation using with the help of Euler method.

```python
import numpy as np
def initialize(N0,tau,tmax,dt):
  #N0 initial no of nuclei, tau is half life , tmax is max time and dt is time steps
  #calculates no of time steps
  n_steps=int(tmax/dt)
  #initialize the arrays
  t = np.zeros(n_steps)
  n_nuclei=np.zeros(n_steps)
  #ensure that fisrt no in the array is NO
  n_nuclei[0]=N0
  return t,n_nuclei
```

Moving forward we wrote a function to implement the Euler method by approximating the decay curve and outputs the time and the no of nuclei

```python
def calculate(t,n_nuclei,dt,tau):
 #initialize arrays
 t , n_nuclei=initialize(N0,tau,tmax,dt)
 for i in range(1,len(t)):
   #update
   t[i]=t[i-1]+dt
   #N(t+delta(t))= N(t)+Nt/tau *(delta(t))
   n_nuclei[i]=n_nuclei[i-1]-(n_nuclei[i-1]/tau)*dt
 return t , n_nuclei
```

Next, we visualized how close the calculated solution(Euler method) for the radioactive decay of nuclei is to the analytical solution. The analytical solution is represented using the black square markers and the analytical solution is represented by the red solid line.
The code for this graphical output was

```python
plt.plot(t,n_nuclei,'ks',markersize=6,label={"Nuclei count"})
analytical_nuclei=N0*np.exp(-t/tau)
plt.plot(t,analytical_nuclei,'r-',markersize=3,label="Analytical nulei count")
```

![image](https://github.com/user-attachments/assets/ccda0c2d-85af-4a92-8d2e-b1664944de8f)

Lastly, we made a graph to check if the approximation of Euler method's decay value matches with the analytic solution. Especially when we are different time steps(Δt). This graph also shows that smaller time steps shows more accuracy.

![image](https://github.com/user-attachments/assets/6ec8cf4b-af73-4dcc-a960-2848447a0f63)
