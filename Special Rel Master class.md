## The state before special rel
Consider a coil and a bar magnet moving relative to each other from the frames of:
1. the coil
2. the bar magnet
## Postulates of Special rel
### Postulate 1
If $\mathcal S$ is an inertial frame and a second frame $\mathcal S'$ is moving at a constant velocity relative to $\mathcal S$ then $\mathcal S'$ is an inertial frame

Essentially this postulate states that:
1. There exists inertial frames
2. How to determine if another frame is inertial form a pre-existing one
3. All inertial frames are equivalent and thus have the same laws of physics 
4. There is no such thing as absolute space
### Postulate 2
The speed of light (in a vacuum) is the constant $c$ in **all** inertial frames

This postulate basically accepts the null result of the Michelson-Morley experiment as fact as follows its conclusions.
## Basic boy time dilation
Do train thought experiment with light clock to figure out that
$$
\begin{align}
t_0 = \gamma t
\end{align}
$$
### Discuss supposed paradox
## Full on Lorentz transform
### Has to be linear
Argue that your transformation must be linear because:
- $AB + BC = AC$ must remain true even in the new frame as $AB, BC, AC$ are geometric objects that should not depend on their coordinates
- Our transformation must be continuous
$$
\begin{align}
T(AB) + T(BC) &= T(AC) \\
T(k\vec a) &= T(\vec a + \vec a + \dots + \vec a) \\
&= T(\vec a) + T(\vec a) + \dots + T(\vec a) \\
&= kT(\vec a) \\
T\left(\frac{p}{q} \vec a\right) &= pT\left(\frac{1}{q}\vec a\right) \\
&= \frac{q}{q}pT\left(\frac{1}{q}\vec a\right) \\
&= \frac{p}{q} T\left(\frac{q}{q}\vec a\right) \\
&= \frac{p}{q} T(\vec a) \\
\end{align}
$$
### Apply eigenvectors
Because it is linear and it is applying on a vector we can use the language of matrices. Postulate 2 states that there are two eigenvectors:
$$
\begin{align}
\pmatrix{c \\ c} &\rightarrow \pmatrix{1 \\ 1} \\
\pmatrix{c \\ -c} &\rightarrow \pmatrix{1 \\ -1}
\end{align}
$$
We will say they have eigenvalues $\lambda_+$ and $\lambda_-$ respectively.

Diagonalization states:
$$
\begin{align}
\Lambda &= \pmatrix{1 & -1 \\ 1 & 1} \pmatrix{\lambda_+ & 0 \\ 0 & \lambda_-} \pmatrix{1 & 1 \\ -1 & 1} \\
&= \pmatrix{1 & -1 \\ 1 & 1} \pmatrix{\lambda_+ & \lambda_+ \\ - \lambda_- & \lambda_-} \\
&= \pmatrix{\lambda_+ + \lambda_- & \lambda_+ - \lambda_- \\ \lambda_+ -  \lambda_- & \lambda_+ + \lambda_-}
\end{align}
$$
### Use the case we worked out before
$$
\begin{align}
\pmatrix{\gamma \Delta t \\ ?} &= \Lambda \pmatrix{\Delta t \\ 0} \\
\gamma \Delta t &= (\lambda_+ + \lambda_-) \Delta t \\
\gamma &= \lambda_+ + \lambda_-
\end{align}
$$


