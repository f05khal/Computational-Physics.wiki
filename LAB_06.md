# **Goal:**
The goal of this lab was to model the motion of the planet orbiting a star using the code. we began with the code to model the motion of earth around the sun. This lab focus on modeling the orbit of the planet by measuring the position, velocity and energy over time. We also reviewed the laws of gravity and motion by Newton. 

$F = \frac{G m_1 m_2}{r^2}$

where G is the constant for gravity, m is the mass of the planet and r is the radial distance between the planets. We also used the Euler and Euler cromer method to model the motion of the planets around sun. 

## **Overview:**
We used Euler and Euler cromer methods to compute velocity and position of the planets over discrete steps. Euler method updates position and velocity at the same time whereas, Euler cromer updates velocity before position which helps to conserve energy in a better way. we began with writing the function to calculate distance between earth and sun.
```python
def distance(x,y):
  r= np.sqrt(x**2 + y**2)
  return r
```
Next, we wrote the calculate function to compute the values for position and velocity by using the given initial values and time steps.
```python
def calculate(tarr,xarr,yarr,vxarr,vyarr,dt,cromer=True):
  nsteps=len(tarr)
  GMs=4*np.pi**2
  for i in range(nsteps-1):
    tarr[i+1]=tarr[i]+dt
    r=distance(xarr[i],yarr[i])
    ax=-xarr[i]*GMs/r**3
    ay=-yarr[i]*GMs/r**3
    vxarr[i+1]=vxarr[i]+ax*dt
    vyarr[i+1]=vyarr[i]+ay*dt
    if cromer:
      xarr[i+1]=xarr[i]+vxarr[i+1]*dt
      yarr[i+1]=yarr[i]+vyarr[i+1]*dt
    else:
       xarr[i+1]=xarr[i]+vxarr[i]*dt
       yarr[i+1]=yarr[i]+vyarr[i]*dt

  return xarr,yarr,vxarr,vyarr
```
Moving forward, we wrote the function to make the plots to visualize the motion of the object with respect to time. In this we made three subplots to visualize:
1- The position of object in x-y plane.
2- The position of x as function of time
3- Plot of velocity and the position  
```python
plt.subplot(1,3,1)
plt.xlabel("X position(AU)")
plt.ylabel("Y position(AU)")
plt.title("Orbit of earth")

plt.subplot(1,3,2)
plt.xlabel("Time(yr)")
plt.ylabel("Position(AU)")
plt.title("Position vs Time")

plt.subplot(1,3,3)
plt.xlabel("Time(yr)")
plt.ylabel("Velocity(AU/yr)")
plt.title("Velocity vs Time")
```
The output of these plots was:
<img width="1283" alt="image" src="https://github.com/user-attachments/assets/2611be15-939a-4ac9-8cae-2a41683307df" />

We observed in this lab that earth moves around the sun in a circular motion. which also means that the radius remains constant so does the speed. gravitational force changes the direction of the velocity but the magnitude remains same.
Moving forward, we also explored the scenario like what would happen if there is a sudden change in the velocity of the earth. To observe this we increased the initial velocity of Earth by 1AU/yr in v0y component.
```python
x0 = 1  # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0  # initial x velocity in AU/yr
v0y = 2*np.pi + 1 # initial y velocity in AU/yr
tmax =2# time in years
dt = 0.01# time step in years
# call main
tarr,xarr,yarr,vxarr,vyarr= main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```
The visual picture of the plots was:
<img width="1278" alt="image" src="https://github.com/user-attachments/assets/7c623999-4f47-4ec7-8ca5-be44bf0e83ee" />

We also repeated this scenerio by decreasing the initial velocity of Earth by one.
<img width="1310" alt="image" src="https://github.com/user-attachments/assets/6a52f9db-f3ab-44ce-85c7-60223a6b1630" />

We also tried using Euler method instead of Euler cromer method to see the difference.
<img width="1262" alt="image" src="https://github.com/user-attachments/assets/4c3f9b8f-6970-44dd-b415-4d69944ca707" />

This clarified that The path is not stable it is drifted because velocity is not updated in Euler method. Radius is fluctuating over time. Euler method do not handle the conservation of energy which means earth is moving either towards or away from the sun.Euler method introduces errors when it comes to conservation of energy and cause change in the orbit of earth. 
We also observed the motion of Mercury. We used the Keplers second law to get the minimum speed.

$$v_{min} = \sqrt{GM_{sun}} \sqrt{\frac{1-e}{a(1+e)} \left( 1 + \frac{M_P}{M_{sun}}\right) }$$

To find the maximum distance we used the formula:

$$r_{max} = a(1+e) $$

When dealing with objects that are orbiting the Sun, if we measure the period in years and the semi-major axis (or radius) in AU, then the relationship simplifies to:

$$p_{yr} ^2 = a_{AU}^3.$$

```python
G=6.67430e-11
GMs=4*np.pi**2
M_sun=2e33
#mercury
a=0.39
e=0.206
M_planet=2.4e23
r_max=a*(1+e)
r0=a*(1-e)
vmin=np.sqrt(GMs*(1-e)/(a*(1+e)*(1+M_planet/M_sun)))
tmax=0.5
dt=0.01
x0=r_max
y0=0
v0x=0
v0y=vmin
tarr,xarr,yarr,vxarr,vyarr=main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```
<img width="1324" alt="image" src="https://github.com/user-attachments/assets/ca3fa426-ac88-4126-a951-64e8dc412907" />




