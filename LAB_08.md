# **Goal:**
The goal of this lab was to explore Fourier transforms and their applications in analyzing waveforms. We constructed a sum wave which was the sum of the three cosine waves; with all different frequencies, amplitudes and phase shifts. Fourier transforms, interpret the results, and examine the relationship between the original components and their Fourier coefficients. We also looked how the sunspots repeat over time. We also added the sine waves to form a square wave.

## **Overview:**
In this lab we used Fourier transform to see from what frequencies they are made of. We began by summing the cosine functions; then used the Fourier transform to extract the frequency components of the summed wave. The general form on a cosine function is:

$$ f(t) = A cos(\omega t + \phi) $$

```python
t=np.linspace(0,4,100)
omega=[np.pi,2*np.pi,4*np.pi]
A=[0.5,1,0.75]
phi=[np.pi/2,np.pi,3*np.pi/2]
# set up the three cosine curves
f1=A[0]*np.cos(omega[0]*t+phi[0])
f2=A[1]*np.cos(omega[1]*t+phi[1])
f3=A[2]*np.cos(omega[2]*t+phi[2])
#sum of 3 functions:
f_sum=f1+f2+f3
```
The output plot of this was
![image](https://github.com/user-attachments/assets/e8eb949c-54d4-42c6-905a-fe25acafb7cf)

Next, we used the Fourier Transform from NumPy to the analyze the components of frequency of the wave we formed by summing the cosine waves. 
```python
Y=np.fft.fft(f_sum)
n=len(t)
TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(1,int(n/2))*df
power=np.abs(Y[1:int(n/2)])/(n/2+1)

# create a figure showing power versus frequency
plt.figure(figsize=(10,8))
plt.plot(frequency,power)
# label the axes
plt.xlabel("Frequency(Hz)")
plt.ylabel("Power")
plt.title("Frequency vs Power")
# add a grid using plt.grid()
plt.legend()
plt.grid()
```
The output of the code was
![image](https://github.com/user-attachments/assets/a29608d8-04fb-4e97-a1ec-d0be4ed6fc52)

Moreover, to observe the repeated pattern of sunspots over time we used the data from sunspots.txt. This file contained the sunspots observed for each months starting from January 1979. The graph displayed that the sunspots are repeated over 11 years. 
```python
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt
filename="sunspots.txt"
# save the month as month and the number of sunspots as nspots
month,nspots=np.loadtxt(filename,unpack=True)
```
![image](https://github.com/user-attachments/assets/4832ee13-4043-4f72-8e39-07c864bf3c19)

In part 4, we created a square wave by summing multiple sine waves with different frequencies and amplitudes.We only used odd-numbered frequencies, and each wave had less strength than the one before it.
```python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T

# try adding 50 sine functions together
t=np.linspace(0,T,1000)
sumwave=np.zeros(len(t))
# let the frequency increase each time, and
# let the amplitude decrease as the frequency increases

for i in range(1,100,2):
  # compute a new sine function
  frequency=i*2*np.pi/2
  amplitude=1/i

  # plot the sine versus time
  plt.plot(t,amplitude*np.sin(frequency*t))

  # add the new function to the sum
  sumwave+=amplitude*np.sin(frequency*t)
# plot the sumwave vs time
plt.plot(t,sumwave)
plt.title("Approximation of square waves using sin waves")
plt.xlabel("Time(s)")
plt.ylabel("Amplitude")
plt.legend()
plt.grid()
```
![image](https://github.com/user-attachments/assets/2f7656a0-9a74-46f9-a750-dd84a8197117)

Then we downloaded sound data for the note plate on both piano and trumpet. We plotted both waveforms to compare how their shapes differ. Even though the note is the same, the waveforms look different because each instrument has a unique sound quality.
```python
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt
# load files
piano_data=np.loadtxt('piano.txt')
trumpet_data=np.loadtxt('trumpet.txt')
```
![image](https://github.com/user-attachments/assets/81c2164b-8ecd-42b4-84ef-ea28659b1420)
![image](https://github.com/user-attachments/assets/1ecc6b61-cd25-4f90-923e-1e924515efc5)

We analyzed the frequency spectrum of sound recordings of a piano and trumpet using the Fourier Transform. The recordings were sampled at 44,100 Hz, and the Fourier Transform was applied to decompose the sound signals into their frequency components.
![image](https://github.com/user-attachments/assets/1cd329d8-9fa6-4e3f-ae37-1d2bbc9ba892)
![image](https://github.com/user-attachments/assets/874563ee-0eb2-4a6f-a2e5-4b3bd7e35168)



