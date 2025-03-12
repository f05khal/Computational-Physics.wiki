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

