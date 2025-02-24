# **Goals:**

The goal of this lab is to use the Euler method to model systems that evolve over time.We can describe the physical systems using differential equations that shows how the properties changes with respect to time. Euler Method is really helpful to approximate the behavior of the system by breaking the time into small intervals. 


## **Overview:**

We began with applying the Euler Method to the 2D projectile motion with air resistance. In 2 dimensional projectiles we need to track both position and velocity in both x and y directions. We started with the code by initializing the parameters for stimulating the motion of the canon ball

```python
m = 1  
r = 0.05   
g = 9.81
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0
v0x =v0*np.cos(theta0)
v0y =v0*np.sin(theta0)
dt = 0.01 
```

Moving forward we wrote the code that calculated the coefficient of the air-resistance for the cannon ball using the formula 
$$B_2 = \frac{1}{2} C \rho A$$

```python
C=0.5
rho=1.225
A=np.pi*r**2
myB2=0.5*C*rho*A
print(f"myB2:{myB2}")
```

Next we wrote the function that calculates the vertical acceleration considering both gravity and air resistance. Air resistance acts in the opposite direction to the velocity. We used the Giordano & Nakanashi equation to find the acceleration

$$ a_{drag,y} = -\frac{B_2}{m} v ~v_y.$$

The code to get ay(acceleration in the y direction) is

```python
def vertical_acceleration(v,vy,m,B2=0.0):
  g=9.8
  ay=-g-(B2/m)*v*vy
  return ay
```

To find the total acceleration we need to find acceleration in both x an y direction. similarly, as acceleration in vertical direction we also calculated the acceleration in horizontal direction. 

```python
def horizontal_acceleration(v,vx,m,B2=0.0):
  ax=-(B2/m)*v*vx
  return ax
```

Our calculation should be done while the ball is in the air and should stop when the projectile reaches the ground.The stopping condition for this scenario is when the vertical position becomes zero or negative. To implement this we wrote a function to solve the equation of the motion of the projectile using the Euler method in the presence of air. This function is monitoring the position and velocity of the ball until it hits the ground. 

```python
def calculate(v0,theta0,y0,x0,m,B2=0.0,dt=1):
  v0x=v0*np.cos(theta0)
  v0y =v0*np.sin(theta0)
  xPosition,yPosition=[x0],[y0]
  vx,vy=[v0x],[v0y]
  i=1
  while yPosition[i-1]>0:
    v=np.sqrt(vx[i-1]**2+vy[i-1]**2)
    ay=vertical_acceleration(v,vy[i-1],m,B2)
    ax=horizontal_acceleration(v,vx[i-1],m,B2)
    xPosition.append(xPosition[i-1]+vx[i-1]*dt)
    yPosition.append(yPosition[i-1]+vy[i-1]*dt)
    vx.append(vx[i-1]+ax*dt)
    vy.append(vy[i-1]+ay*dt)
    i+=1
  return xPosition,yPosition
```

To visualize the trajectory of the projectile we wrote the code to make a plot. This plot helped to see the motion of the cannon ball in the presence of air-resistance. 

```python 
plt.figure(figsize=(8,6))
plt.plot(xPosition,yPosition,'k.')
plt.title("With airResistance")
plt.xlabel("X position")
plt.ylabel("Y position")
plt.legend()
plt.show()
```

![image](https://github.com/user-attachments/assets/22227686-e21b-47b6-b911-cb5f6f197916)

To see the motion of the cannon ball when launched at different angles we plotted a graph with multiple trajectories in one graph.

![image](https://github.com/user-attachments/assets/700fef0c-e3b5-4804-939d-273392cda554)

These trajectories of the cannon ball at different angles showed that the range follows the parabolic curve as the initial angle increases the range also initially increases and then decreases. Secondly, the range is shorter ,this is because the air resistance is opposing the motion of the projectile.Lastly, with the absence of air resistance the range is increasing till 45 degrees where is the peak and then decreases with the above angles.


