# **Goal:**
In this lab we explored the criteria of the random movements like diffusion and Brownian motion. diffusion is the process of the spread of particles naturally over time. In this lab we explored this process using random walk. random walk is the multiple steps taken in any direction randomly. We observed this pattern using a die, 1D random walk and 2D random walk; in the case 2D walker we also checked how far the walker moves from origin. The output showed that the walker(similar to diffusion) covered More distance over time.

## **Overview:**
In this lab we visualized randomness; we began by writing a function to stimulate the rolling die and checked the variation in output as we increase the number of rolls. we achieved this by using the np.random.random function. As we knew that the fair die has equal chances of giving any number(between 1 to 6) as output so we wrote the following function:
```python
def rolldie():
  x=np.random.randint(1,7)
  return x
```
We tested this function by calling it 10,100 and 1000 times. Then we plotted histograms to visualize how often each number is repeated. 
Histograms showed that as the number of rolls were increased the chances of appearance of each number becomes even.

<img width="424" alt="image" src="https://github.com/user-attachments/assets/aa63feed-96fb-4eef-87dc-b8725bd42a02" />

Next, we stimulated the movement of the walker in 1 dimension. The walker begins to move to left and right from origin with equal probability. To do this, we wrote a function to calculate the position of the walker after couple of steps.
```python
# Your randomwalker function here
def randomwalker(Nsteps=100,stepsize=1):
  x=np.zeros(Nsteps)
  for i in range(1,Nsteps):
    r=np.random.random()
    if r<0.5:
      x[i]=x[i-1]-stepsize
    else:
      x[i]=x[i-1]+stepsize
  return x
```
Moving forward, we also tested this by choosing two walkers each taking 100 steps. Then we visualized the output of their position after each step using a dot(representing discrete movements) in the plot.
```python
walker1=randomwalker(100)
walker2=randomwalker(100)
steps=np.arange(100)
plt.figure(figsize=(10,8))
plt.plot(steps,walker1,label='walker1')
plt.plot(steps,walker2,label='walker2')
plt.xlabel("Step Number")
plt.ylabel("Position")
plt.title("Two 1D random walkers")
plt.grid(True)
```

<img width="425" alt="image" src="https://github.com/user-attachments/assets/49ec8163-6bdf-4a86-9f6e-d2487836b79b" />

Then, we calculated the mean square distance of a group of random walkers. For testing the fucntion we simulate 500 walkers taking 100 steps and squared their position at each step
```python
ef calculate_slope(Nwalkers = 500,Nsteps=100,stepsize=1):

# create an array xsq_sum to store 100 values of the x^2
  xsq_sum=np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
  for i in range(Nwalkers):
    x=randomwalker(Nsteps)
    xsq_sum = xsq_sum+x**2
  return xsq_sum
# after each call, square the x values that are returned and add them to xsum
xsq_sum=calculate_slope(Nwalkers = 500,Nsteps=100,stepsize=1)
Nwalkers = 500
Nsteps=100
# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_avg=xsq_sum/Nwalkers
steps=np.arange(Nsteps)
```

<img width="441" alt="image" src="https://github.com/user-attachments/assets/21f11a4e-bd4d-471f-b0e9-fac7717f15d5" />

We also explored the change in the slope of the mean squared distance with respect to the step size.We used for different step size(1,2,3,4)to check the variation in slope. The results made obvious that the slope is approximately close to the square of step size the bigger the step size is the faster is the walker spreading. 

Moving onto to 2D random walk we explored the diffusive motion after the walker moved in 2 dimensions and we calculated their mean squared position. The function is:
```python
def randomwalker2d(Nsteps=100,stepsize=1):
  x=np.zeros(Nsteps)
  y=np.zeros(Nsteps)
  for i in range(1,Nsteps):
    angle=np.random.uniform(0,2*np.pi)
    x[i]=x[i-1]+stepsize*np.cos(angle)
    y[i]=y[i-1]+stepsize*np.sin(angle)
  return x,y
```

<img width="411" alt="image" src="https://github.com/user-attachments/assets/78bd7452-03df-4c0a-b667-9227b86234bb" />

Then, we explored Brownian motion where particles randomly collided in a closed box. The code for the function brownian_motion is:
```python
def brownian_motion(Nsteps=100,stepsize=1,L=10):
  x,y=np.zeros(Nsteps),np.zeros(Nsteps)
  x[0],y[0]=L/2,L/2
  for i in range(1,Nsteps):
    angle=np.random.uniform(0,2*np.pi)
    newx=x[i-1]+stepsize*np.cos(angle)
    newy=y[i-1]+stepsize*np.sin(angle)
    if newx<0 or newx>L:
      newx=x[i-1]+stepsize*np.cos(np.random.uniform(0,2*np.pi))
    if newy<0 or newy>L:
       newy=y[i-1]+stepsize*np.sin(np.random.uniform(0,2*np.pi))
    x[i],y[i]=newx,newy
  return x,y
```
First, we visualized using 100 steps.

<img width="448" alt="image" src="https://github.com/user-attachments/assets/dc5b5a72-9361-4b69-ace7-3107bd58f196" />

The output for 1000 steps was,

<img width="435" alt="image" src="https://github.com/user-attachments/assets/b3c4e901-5deb-4860-b776-d870ae2580aa" />




