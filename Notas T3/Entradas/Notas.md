# Physical significance of the number $\Omega(N,V,E)$

### Constant $V$, constant $N$

![Two physical systems brought into thermal contact. Energy can be exchanged, V and N remain fixed](Pasted%20image%2020250505152808.png)

$$
E = E_{1}+ E_{2}= \text{const}
$$

Microstates of the composite system: 

$$
\Omega(E,E_1 ) = \Omega_1 (E_1) \Omega_2 (E-E_1)
$$

$\Omega$ varies with $E_1$. At what value of $E_1$ will the composite system be in equilibrium?

We assert that this happens at the value of $E_1$ that maximizes the number $\Omega$. We regard a macrostate with a large number of microstates a more probable state. 

For a typical system, the number of microstates pertaining to any macrostate that departs even slightly from the most probable one is "orders of magnitude" smaller than the number pertaining to the latter. 

It is natural to identify the most probable macrostate with the equilibrium state of the system. 

Denoting $E_1$'s equilibrium value $\bar E_1$, (same for $E_2$), we obtain, on maximizing $\Omega$:

$$ \begin{aligned}
0 = \frac{\partial\Omega}{\partial E_1} &= \frac{\partial\Omega_1(E_1)}{\partial E_1}\Omega_2(E-E_1)-\frac{\partial\Omega_2(E-E_1)}{\partial E_2}\Omega_1(E_1)\\
&\Rightarrow \frac{\partial\Omega_1(E_1)}{\partial E_1}\Omega_2(E-E_1) = \frac{\partial\Omega_2(E-E_1)}{\partial E_2}\Omega_1(E_1)
\end{aligned} $$

Then:

$$ \begin{aligned}
\frac{\partial \Omega_1(\bar E_1)}{\partial E_1} \Omega_2(\bar E_2) &= \frac{\partial \Omega_2 (\bar E_2)}{\partial E_2} \Omega_1(\bar E_1) \\
\frac{\partial \Omega_1(\bar E_1)}{\partial E_1} \frac{1}{\Omega_1} &= \frac{\partial \Omega_2 (\bar E_2)}{\partial E_2} \frac{1}{\Omega_2}
\\
\frac{\partial \ln \Omega_1(\bar E_1)}{\partial E_1} &= \frac{\partial \ln \Omega_2 (\bar E_2)}{\partial E_2}
\end{aligned} $$

We define $\beta$ for some thermodynamic system in the following way:

$$
\beta = \left.   \frac{\partial \ln \Omega(E, V, N)}{\partial E} \right|_{V,N}
$$

Such that two systems in thermal contact are in equilibrium if their $\beta$'s have the same value.

When two physical systems are brought into thermal contact, they will exchange energy until equilibrium is reached. 

It's natural to expect $\beta$ to be associated with the *thermodynamic temprerature*. We recall the thermodynamic formula

$$
\left. \frac{{\partial S}}{\partial E} \right|_{N,V} = \frac{1}{T}
$$

Such that

$$
\beta = \left.   \frac{\partial \ln \Omega(E, V, N)}{\partial S} \right|_{V,N} \left. \frac{{\partial S}}{\partial E} \right|_{N,V} = \frac{1}{T} \left.   \frac{\partial \ln \Omega(E, V, N)}{\partial S} \right|_{V,N}
$$

Then: 

$$
\left. \frac{{\partial \ln \Omega(E,V,N)}}{\partial S} \right|_{N,V} = \beta T = \text{const $k_B$}
$$

And:

$$
\boxed{S = k_B \ln \Omega}
$$

### Constant $N$ (variable $V$ and $E$)

Thus, 

$$ \begin{cases}
\frac{\partial\Omega}{\partial E_1} = 0 &\Rightarrow \frac{\partial \ln \Omega_1}{\partial E_1} = \frac{\partial \ln \Omega_2}{\partial E_2}\\ 
\frac{\partial\Omega}{\partial V_1} = 0 &\Rightarrow \frac{\partial \ln \Omega_1}{\partial V_1} = \frac{\partial \ln \Omega_2}{\partial V_2}
\end{cases} $$

We define the following parameter, $\eta = \left.\partial \ln \Omega_2 / \partial V_2\right|_{N,E}$, proportional to the pressure: 

$$
\frac{\partial S}{\partial V} = \frac{p}{T} \Rightarrow \eta = \beta p
$$

### Constant (variable $V$, $E$, and $N$)

We now define:

$$
\zeta = \left. \frac{\partial \ln \Omega}{\partial N} \right|_{E,V}
$$

That must be equal to:

$$
\zeta = - \mu \beta
$$

if the relation of $\Omega$ with thermodynamics holds. 

If two systems can exchange thermal energy and do work against each other, but have their particle numbers fixed:

$$
T_1=T_2 \qquad P_1=P_2
$$

If two systems can exchange thermal energy and particles, but can't do net work against each other, in equilibrium:

$$
T_1 = T_2 \qquad \mu_1 = \mu_2
$$

### Specific heat values:

$$
\begin{cases}
C_V = T \left. \frac{\partial S}{\partial T}\right|_{N,V} \\
C_P = T \left. \frac{\partial S}{\partial T}\right|_{N,P}
\end{cases}
$$

## The problem of kinetic theory (Huang)

### Binary collisions

Incident particles crossing unit area per second from the viewpoint of the target:

$$
I = n|\vec v_1 -\vec v_2|
$$

where $n$ is the density of particles in the incident beam. 

$$
I \frac{d\sigma}{d\Omega} d\Omega \equiv \text{Number of incident molecules scattered per second into the solid angle element $d\Omega$ about the direction $\Omega$.}
$$

![Classical scattering of a molecule by a fixed center of force O](Pasted%20image%2020250508010100.png)

$$
d\Omega = \sin(\theta) ~d\varphi ~d\theta 
$$

The differential cross section has the dimension of area.  The total cross section is the number of molecules scattered per second, regardless of scattering angle:

$$
\sigma_\text{tot} = \int ~d\Omega \frac{d\sigma}{d\Omega}(\theta, \varphi)
$$
From the geometry in the figure, it is clear that:

$$
I ~b~db~d\phi = I \frac{d\sigma}{d\Omega}~d\Omega
$$

We can find the relation between $b$ and the scattering angles from the classical orbit equation, thereby obtaining $\frac{d\sigma}{d\Omega}$ as a function of the scattering angles.

## Cosas que tengo que repasar: 

- Integrar con función gamma
- Función generatriz
- Numeros de Stirling, función de partición (integers)
- $C_v$, $C_p$

