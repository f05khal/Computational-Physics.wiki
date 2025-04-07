# **Goal:**
Numerical integration is a technique to do integration; in this lab we implemented this to explore trapezoid method. In this lab we wrote a function to implement trapezoid rule and calculate integrals in various scenarios of physics. Then the outcome was compared with the built in numerical integrators of python. We also used this method to get area under curve in different situations such as area of half circle and Gaussian distribution. We also reviewed the method of integration 

$\int_a^b f(x)\,dx$

We also explored Manto Carlo method to estimate the area using random sampling.

## **Overview:**
We began by writing a code to find the area under curve using the trapezoid rule.We used this method to find the area of the half circle and how the increment in the division leads to improved accuracy. 
```python 
def trap(x,y):
  """calculate integral using trapezoid method"""
  sum = 0
  for i in range(len(y)-1):
    sum += 0.5*(y[i]+y[i+1])*(x[i+1]-x[i])
  return sum
```
Following this we wrote the code to find the area under the half circle. The equation for the circle is:

$$ r^2 = x^2 + y^2 $$

In this situation we had the radius as 2 and we solved for the coordinates of y. we used the equation:

$$ f(x) = y = \sqrt{2^2 - x^2} $$

The code was
```python
def mycircle(x,r=2):
  """ get y values for half circle """
  return np.sqrt(r**2 - x**2)
```

We calculated the area under the half circle by creating an array of 100 evenly spaced x-values from -2 to 2. Using the mycircle function, we computed the corresponding y-values, then used our trap function to integrate and find the area. The result was printed to five decimal places. We then compared this value to the accepted area of a half circle and calculated the percent error to assess the accuracy of our numerical integration.The code for this was:
```python
area = trap(x,y)
print(f"area = {area:.5f}")
```
The area was 6.27644 with a %error of 0.11
Then we checked the accuracy by increasing the step size
```python
x = np.linspace(-2,2,1000)
y = mycircle(x)

# calcuate integral
area = trap(x,y)
print(f"area = {area:.5f}")
```
The area for this was 6.28297 with a %error of 0.00335

Moving forward, we wrote the function to implement Gaussian function
 
$$  f(x) = \frac{1}{\sqrt{2 \pi} \sigma} e^{-\frac{1}{2}\left(\frac{x-\bar{x}}{\sigma}\right)^2} $$


where:

* $\bar{x}$ is the average of a distribution

* $\sigma$ is the standard deviation of the distribution

This function was returning the value for Gaussian function. This function was used to calculate probability distribution and to integrate it over different ranges. 

```python
def mygauss(x,mean,sigma):
  """calculate the gaussian function"""
  y = 1/np.sqrt(2*np.pi)/sigma*np.exp(-0.5*((x-mean)/sigma)**2)
  return y
```
Then we implemented this function to find Gaussian between

 $ -\sigma \le x \le \sigma $

```python
sigma = 1
mean = 0

x1 = np.linspace(-1*sigma,1*sigma,100)
y1 = mygauss(x1,mean,sigma)
area = trap(x1,y1)

print(f"area = {area:.3f}")


accepted = .682
perr = np.abs(accepted-area)/accepted*100
print(f"percent error = {perr:.5f}")
```
This gave the area 0.683 with a %error of 0.09869.

Then we used the built in function in python(scipy.integrate.trapezoid) for doing the numerical integration. This function was applied to calculate area under half circle and Gaussian distribution. 
```python
xs = np.linspace(-2,2,100)
ys = mycircle(xs)
# call scipy.integrate.trapezoid to perform the integration
myarea = trapezoid(ys,xs)
# print your result and the expected answer in a formatted print statement
print(f"area of half circle from scipy trap = {myarea:.3f}")
print(f"the accepted value = {2*np.pi:.3f}")
```
This area of half circle from scipy trap was 6.276 and the accepted value was 6.283. 

After doing the Gaussian distribution we used the Monte Carlo method to calculate the area. We began by writing the code that determined the number of points below curve. This function also displayed the plot of the integrated function.
```python
def mcintegrate(N=1000,visualize=False):
  """ monte carlo integration """
  xrand = -2 + 4*np.random.random(N)
  yrand = 2*np.random.random(N)
  ycircle = mycircle(xrand)
  good_values = yrand < ycircle
  area_rectangle = 8
  area = np.sum(good_values)/len(good_values)*area_rectangle
  print(f"integral = {area:.5f}")
  if visualize:
    plt.figure()
    plt.plot(xrand[good_values],yrand[good_values],'bo',label='good',markersize=6)
    plt.plot(xrand[~good_values],yrand[~good_values],'ro',label='bad',markersize=6)
    xline = np.linspace(-2,2,100)
    yline = mycircle(xline)
    plt.plot(xline,yline,'k-',lw=5,label='function')
    plt.xlabel('x',fontsize=22)
    plt.ylabel('y',fontsize=22)
    plt.legend()
```
The output plot was 
![image](https://github.com/user-attachments/assets/b4e06d5c-dfea-40b3-ac16-cee6d77da7ef)


