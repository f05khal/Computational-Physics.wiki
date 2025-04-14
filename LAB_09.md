# **Goal:**
The goal of this lab was to analyze the seismic data from the earthquake in Mexico. We used Fourier transform techniques to analyze the data and figure out the prominent frequencies in surface waves. Then we compared these frequencies to the natural frequencies of buildings so that we can understand the structural damage pattern. In the end, we also tried to figure out some solutions to these damages. 

## **Overview:**
In this lab we divided the complex earthquake signal into basic frequency parts.The original signal was in the form of time domain but we converted it into frequency spectrum using a Fourier transform. We began by downloading the data and reading the file. 

```python
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv
filename="earthquakes-1984-1986.csv"
equakes = Table.read(filename)
```
Next, we made the scatter plot using the longitudes and latitudes to visualize the magnitude of the earth quakes around the globe. 

<img width="699" alt="image" src="https://github.com/user-attachments/assets/0be6ad3e-fb8a-465b-a4aa-1959e9e14752" />

This also clarifies that earthquakes are not evenly distributed all around the world but, most of the earthquakes occurs near the tectonic plates.

Moving forward, we plotted a histogram to see the how often the earth quakes of larger magnitudes occur and the range of earthquake magnitudes. 

```python
mybins=np.arange(2,9,0.5)
magnitude=equakes['mag']
total_equakes=len(magnitude)
mag_count=np.sum(magnitude==8.0)
fraction_magnitude=mag_count/total_equakes
print(f"Total eathquakes:{total_equakes}")
print(f"Earthquake magnitudes 8.0:{mag_count}")
print(f"Fraction with magnitude 8.0:{fraction_magnitude:.6f}")

plt.figure(figsize=(10,8))
plt.hist(magnitude,bins=mybins, edgecolor='black',alpha=0.7)
plt.yscale('log')
plt.xlabel("Magnitude")
plt.ylabel("No of earthquakes")
plt.title("Distribution of eathquake magnitudes")
plt.grid(True)
plt.legend()
```
<img width="719" alt="image" src="https://github.com/user-attachments/assets/f2d76252-c75d-405d-8a24-68b50dea1437" />

This also shows that between 1984 and 1986 only 2 earthquakes had a magnitude of 8.0 so 2/19685 = 0.000102% which means earthquakes of such magnitude are very rare.

Moreover, we analyzed the file contains data from a seismograph that was located in Mexico City at the time of the earthquake. This file contained the velocity, acceleration, time and displacement. 
```python
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv
filename="mex1985_waveform.csv"
waveform = Table.read(filename)
print(waveform[:5])
```
Then we plotted the amplitude, velocity and displacement against time to visualize the oscillations. We saw oscillations especially in the displacement graph. We observed around 61 oscillations during the shaking recorded in the given data.The period will be 1second.

<img width="680" alt="image" src="https://github.com/user-attachments/assets/0496d203-d646-4686-918d-2d2fd113df64" />

After this we used the Fourier transform to analyze the frequency spectrum of acceleration, velocity and displacement unto Nyquist Frequency. 
```python
N=len(time)
dt=time[1]-time[0]
accel_fft=np.fft.rfft(acceleration)
vel_fft=np.fft.rfft(velocity)
displ_fft=np.fft.rfft(displacement)
frequencies=np.fft.rfftfreq(N,d=dt)

#amplitudes(absolute values of FFt
accel_amplitude=np.abs(accel_fft)/N
vel_amplitude=np.abs(vel_fft)/N
displ_amplitude=np.abs(displ_fft)/N
```
The output of the code was,

<img width="617" alt="image" src="https://github.com/user-attachments/assets/ef542d7d-f24b-45d3-9b5f-d3f65de879a8" />

Followed by the plots where the amplitudes are large.

<img width="643" alt="image" src="https://github.com/user-attachments/assets/6516fc0d-42fa-4c8e-872d-1aa870028d46" />

We were given that the he scaling relation between resonant frequency/period and the number of stories in a building is:


$$ f_0 = \frac{10}{N_{stories}} $$


or


$$ T_0 = 0.1 N_{stories} $$


and based on this we found that engineers should avoid constructing buildings with 20 stories. It because the buildings which were most affected in the earthquake in Mexico were buildings with 20 stories. This is also because resonant frequencies were very close to dominant frequencies.

The changes that I'll suggest to the buildings to avoid large scale destructions in future are; that structures of should be adjusted to avoid resonance. The new building which are being constructed should avoid 20. For the existing buildings shear walls and isolations should be recommended.

