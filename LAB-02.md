# **LAB 02**

##  **Goal:** 

the goal of this lab was to learn the visualization techniques using the Matplotlib.To get a hang of these visualization techniques we worked with histograms, polar plots, line plots and 3D plots. we learned to display images and histograms; and learned to display data using them. we used various physics related examples to demonstrate data for example:planks constant. 

### **Overview:**

**1- WARM UP FUNCTIONS:**


we started off by practicing the basic python functions like modulo. Modulo is a function in which we divide two numbers and get the remainder
for example:
```python
def test_modulo(a,b):
  return a%b
print(test_modulo(10,2))
```
the result of this function was 0(reminder) of 10/2

**2-READING IN DATA AND PLOTTING IT:**

In this task we learned to import data(using wget) from any external file and then load it in python. By using the Matplotlib we created plots which helped us to understand the data in a more easier way. we used the example of Hertzsprung-Russel diagram to plot the magnitude and temperature.
```python 
star_data = np.loadtxt('stars.txt') # this is loading the data from the file
```

![57B4FADF-D847-4969-8B77-C772581EDCB7](https://github.com/user-attachments/assets/b28cea92-d3f7-4682-bdd9-dc81242cbe26)

**3-POLAR PLOT:**

In this task we learned to make polar plots. In which we observed that data in polar plots do have an angular component. like if we are plotting data from circular motion. 
for example,
```python 
r=np.linspace(0,2,200)
theta=2*np.pi*r
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  
ax.set_rlabel_position(-22.5)  
ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```
the addition of theta explains that this plot is useful to visualize the data with angular component especially in physics and engineering

**4- DISPLAYING AN IMAGE:**
In this task we learned to add an image to data and to integrate them with the plots. this is helpful to compare the visual data. 
for example:
```python
myimage = image.imread("Siena_Obs_3.jpg")#importing the image
plt.imshow(myimage)#displaying the image
```

in this we used the Matplotlib to display the image in the data.

**5- FITTING A LINE TO DATA:**

In this task we explored the data from photoelectric effect. we learned to make the line of best fit in the data and learn the trend; whether it is positive or negative. in this experiment we observed the relationship between voltage and frequency in the experiment using the best fit. 
for example:
```python
c=np.polyfit(freq,volts,1)
```

we used this line of code to make the line of best fit in the data.
![46C997B8-8AEC-467C-834F-71B3A7C5529B](https://github.com/user-attachments/assets/742a0be4-f103-41b4-8122-273742cf86b6)

**6-HISTOGRAM OF DATA:**
In this task we generated data using gaussian/normal distribution and then we explored it using the histogram. we also calculated the mean and the standard deviation of the data. 
code:
```python
plt.figure(figsize=(8,6))
gauss_values = np.random.normal(size=100)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))
average=np.mean(gauss_values)
std=np.std(gauss_values)
plt.axvline(average,color='red',label='Average',linestyle='-',linewidth=2)
plt.axvline(average+std,color='green',label='Average+STD',linestyle='--',linewidth=2)
plt.axvline(average-std,color='blue',label='Average-STD',linestyle='--',linewidth=2)
plt.xlabel('Value')
plt.ylabel('Frequency')
plt.legend()
plt.show()
```

**7- MULTI-PANEL PLOT:**
In this task we learned to make multiple plots and compare them. we plotted the sine, cosine and tangent functions in form of plots and then all 3 together to compare the data. it was easier to compare the data between all 3 plots in one figure using multi-panel plots.
To do so we used the subplots in the code to make 4 different plots using one whole function block.
for example:
```python
plt.subplot(2,2,4)
plt.plot(theta,np.cos(theta),label='cos theta',color='blue')
plt.plot(theta,np.tan(theta),label='tan theta',color='black')
plt.plot(theta,np.sin(theta),label='sin theta',color='red')
plt.title('All functions')
plt.legend()
plt.show()
```
this code gave us an output of all 3 functions(sine, cosine and tangent) in one single plot.
![20FD9FB4-8978-48F4-BD6B-F41C28BAB1F6](https://github.com/user-attachments/assets/815da50e-5f2c-4e57-b032-8cc610335831)


**8- 3D PLOTS:**
In this task we learned to make a plot in which we can visualize the data in 3 dimensions. 
Code:
ax = plt.axes(projection = '3d')
this line of code enabled the 3D visualization of the data 
