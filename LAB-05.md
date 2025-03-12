# **Goal:**
The goal of this lab is to understand the principles of simple harmonic motion. specifically this lab was revolving around calculating the position, velocity and energy of the systems over time. we learned about the motion of the mass on the spring. we derived the analytical results for the simple harmonic oscillator using the equation of motion. 

$$ x(t) = A cos(\omega t - \phi) $$

where A is amplitude, omega is angular frequency and phi is phase constant. In this lab we used Euler method and Euler cromer method to model the motion of the harmonic oscillator. We also examined the conservation of the energy between Euler and Euler cromer method. 

## **Overview:**
Euler method is used to calculate the velocity and position over discrete time steps whereas, Euler cromer method updates the velocity before the position. We began with plotting the experimental and analytical data on the same graphh
```python
phi= np.pi/-4

analytical_position=calculate_position(A,omega,phi,time)
plt.figure(figsize=(6,6))
plt.plot(time,position,color='k',marker='^',label='Experimental solution')
plt.plot(time,analytical_position,color='r',marker='D',label='Analytical solution')
plt.xlabel("time(s)")
plt.ylabel("position(m)")
plt.legend()
plt.show()
```
![image](https://github.com/user-attachments/assets/bdb06d84-d60f-4109-890f-b0efde8cf885)

Moving forward we wrote the code to calculate the acceleration of the mass on the spring.
```python
def acceleration(k,m,x):
  y=-(k/m)*x
  return y
```
Moving forward, we wrote the function that initialized the arrays of time, position and the velocity and is calculat ing the no of time steps and also sets the initial position.
```python
def initialize(x0,v0,tmax,dt):
  nsteps=int(tmax/dt)
  time=np.zeros(nsteps)
  position=np.zeros(nsteps)
  velocity=np.zeros(nsteps)
  position[0]=x0
  velocity[0]=v0
  return time,position,velocity
```
The code to calculate the Euler(the position and velocity as the function of time) is 
```python
def calculate(time,position,velocity,k,m,dt):
  for i in range(1,len(time)):
    acceleration=-k*position[i-1]/m
    velocity[i]=velocity[i-1]+acceleration*dt
    position[i]=position[i-1]+velocity[i-1]*dt
    time[i]=time[i-1]+dt
  return time,position,velocity
```
To visualize the motion of a mass on a spring we wrote the code and make the plot.This plot helped us to visualize the graph over the analytical solution.

![image](https://github.com/user-attachments/assets/dd1013b4-facd-424a-b70a-918a32e7a810)

Next, we used the equation to calculate the overall mechanical energy on the mass of spring:

$$ E = KE + PE  $$

and the equation for one-dimensional oscillator that is moving only in the x direction, the total energy is: 

$$ E = \frac{1}{2}m v_x^2 + \frac{1}{2} k x^2 $$

then we plotted the total energy vs time for your Euler solution
```python
KE=0.5*m*velocity**2
PE=0.5*k*position**2
E=KE+PE
plt.figure(figsize=(8,6))
plt.plot(time,E,'r^')
plt.xlabel("time(s)")
plt.ylabel("E(J)")
plt.title("Total energy vs time")
plt.legend()
```
![image](https://github.com/user-attachments/assets/4da92c8c-efa0-4233-a9ad-920e9b92fb56)

Lastly, we used the Euler cromer method to see the stability in the energy compared with the Euler method because cromer method begins by using new velocity and then updates the position.
![image](https://github.com/user-attachments/assets/742d5c49-42c2-4770-8898-53b66999d51a)



