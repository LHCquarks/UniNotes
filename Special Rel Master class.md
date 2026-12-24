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
...
## Super secret tensor masterclass
### Definition
"A tensor is an index-able object that transforms like a tensor"

A tensor is an object that lives in a vector space that is the tensor product of a bunch of other vector spaces and their duals ($V \otimes W^* \otimes \dots \otimes$ U). The rank of a tensor is how many vector spaces that make up the combined vector space.
### Tensors as index-able objects
Tensors themselves are independent of basis however, they are almost always expressed in a basis and thus tensor algebra almost always revolves around the analysis of the components of these tensors in different basis.

Say we have a tensor $T \in A \otimes B \otimes \dots$ (no dual spaces for now) and each of the mentioned vector spaces has a basis $\{a_1, \dots \}, \{b_1, \dots \}, \dots$ then we can write our tensor in terms of this basis as:
$$
\begin{align}
T &= \sum_{\alpha, \beta, \dots} T^{\alpha \beta \dots} (a_\alpha \otimes b_\beta \otimes \dots)
\end{align}
$$
Whist we can write out our tensors fully we very rarely do and instead we focus on how we can express the components of our tensors in terms of the components of other tensors in the same basis.

When basis is of the dual vector space we instead write the index of the tensor as a subscript whist we write the index of the dual basis vector in the superscript.
#### Einstein notation
We will often see the pattern of an upper and lower index using the same variable being summed over, in this case we can just drop the summation sign as it is implicit under Einstein notation:
$$
\begin{align}
\sum_\mu T^{\mu \sigma}_{\rho} A^{\lambda \nu}_{\mu} \rightarrow T^{\mu \sigma}_\rho A^{\lambda \nu}_\mu
\end{align}
$$
Indexes that are summed over are often called "summation indices" or "dummy indices".
#### Examples
##### Multipole example
When doing some electrodynamics I needed to simplify the integral:
$$
\begin{align}
\int_{\mathbb R^3} \dot J(\vec r', t_c) (\vec r' \cdot \hat n) d^3r'
\end{align}
$$
where:
- $J$ was the current density (a vector)
- $\hat n$ was a unit vector pointing from the origin to the observer

To do this I defined the tensor
$$
\begin{align}
I_{i}^{j}(t) &= \int_{\mathbb R^3} r_i'J^j(\vec r', t) d^3r' \\
\end{align}
$$
and thus our our integral became
$$
\begin{align}
\left(\int_{\mathbb R^3} \dot J(\vec r', t_c) (\vec r' \cdot \hat n) d^3r'\right)^j &= \sum_{i}\hat n^i\dot I_i^j(t_c)
\end{align}
$$
We also had already defined the electric quadropole tensor
$$
\begin{align}
M_{ij}(t) &= \int_{\mathbb R^3} \rho(\vec r', t) r'_i r'_j d^3 r'
\end{align}
$$
and the magnetic dipole as:
$$
\begin{align}
m(t) &= \frac{1}{2} \int_{\mathbb R^3} \vec r' \times \vec J(\vec r', t) d^3 r'
\end{align}
$$


### Case study
take normal euclidean 3-space and apply a simple scaling transform by 
$$
\begin{align}
e_1 &\rightarrow \tilde e_1 = 2e_1 \\
e_2 &\rightarrow \tilde e_2 = e_2 \\
e_3 &\rightarrow \tilde e_3 = \frac{1}{2}e_3 \\
\end{align}
$$
How does a normal position vector change? Writing the components of our vector $X$ as $X^1, X^2, X^3$ respectively we get:
$$
\begin{align}
X^1e_1 + X^2 e_2 + X^3e_3  &= \tilde X^1 \tilde e_1 + \tilde X^2 \tilde e_2 + \tilde X^3 \tilde e_3 \\
X^1 e_1 + X^2e_2 + X^3 e_3 &= 2\tilde X^1e_1 + \tilde X^2 e_2 + \frac{1}{2}\tilde X^3 e_3 \\
\tilde X^1 &= \frac{1}{2}X^1 \\
\tilde X^2 &= X^2 \\
\tilde X^3 &= 2X^3 \\
\end{align}
$$
This is interesting as we have already discussed an object that transforms differently (the basis vectors). These two ways of transforming will form the basis of our discussion of tensors.
### General Tensor and Transformations

Tensor algebra often revolves around studying how the elements of these tensors transform between different basis. We will focus on the situation where all the vector spaces that make up our tensors are $\mathbb R^4$.

Take two basis for $\mathbb R^4$, $\{e_0, e_1, e_2, e_3\}$ and $\{\tilde e_0, \tilde e_1, \tilde e_2, \tilde e_3\}$ and also take their corrisponding duel basis $\{e^0, e^1, e^2, e^3\}$ and $\{\tilde e^0, \tilde e^1, \tilde e^2, \tilde e^3\}$. Now, we will consider how the representations of $T$ varies between these two basis and their corrisponding duel basis.

The tensor $T$ can be generally written as:
$$
\begin{align}
T = \sum_{\mu_1, \mu_2, \dots} \sum_{\nu_1, \nu_2, \dots} T^{\mu_1\mu_2\dots}_{\nu_1\nu_2\dots} (e_{\mu_1} \otimes e_{\mu_2} \otimes \dots \otimes e^{\nu_1} \otimes e^{\nu_2} \otimes \dots) \\
T = \sum_{\mu_1, \mu_2, \dots} \sum_{\nu_1, \nu_2, \dots} \tilde T^{\mu_1\mu_2\dots}_{\nu_1\nu_2\dots} (\tilde e_{\mu_1} \otimes \tilde e_{\mu_2} \otimes \dots \otimes \tilde e^{\nu_1} \otimes \tilde e^{\nu_2} \otimes \dots) \\
\end{align}
$$
If we have the relation
$$
\begin{align}
\tilde e_\mu &= \Lambda e_\mu \\
\end{align}
$$
Then expanding $\Lambda$ in terms of $e_\mu$ we get:
$$
\begin{align}
\tilde e_\mu = \sum_{\nu}\Lambda_\mu^\nu e_\nu
\end{align}
$$
We will also inspect how the duels transform. Say that the duals transform with $\tilde e^\nu = \sum_\rho M_\rho^\nu  e^\rho$:
$$
\begin{align}
\tilde e^\nu \tilde e_\mu &= \delta_{\mu \nu} \\
\sum_\alpha M_\alpha^\nu e^\alpha \left(\sum_\beta \Lambda_\mu^\beta e_\beta\right) &= \\
\sum_{\alpha,\beta} M_\alpha^\nu \Lambda_\mu^\beta e^\alpha e_\beta &= \\
\sum_{\alpha,\beta} M_\alpha^\nu \Lambda_\mu^\beta \delta_{\alpha\beta} &= \\
\sum_{\alpha} M_\alpha^\nu \Lambda_\mu^\alpha  &= \\
(M\Lambda)^\nu_\mu  &= \delta_{\mu\nu}\\
\implies M\Lambda &= I \\
\implies M &= \Lambda^{-1}
\end{align}
$$
thus we have
$$
\begin{align}
&\ \ \ \ \ \ \ \  \ \sum_{\mu, \nu} \tilde T^{\mu_1\mu_2\dots}_{\nu_1\nu_2\dots} (\tilde e_{\mu_1} \otimes \tilde e_{\mu_2} \otimes \dots \otimes \tilde e^{\nu_1} \otimes \tilde e^{\nu_2} \otimes \dots) \\
&= \sum_{\mu, \nu} \tilde T^{\mu_1\mu_2\dots}_{\nu_1\nu_2\dots} \left(\sum_{\alpha_1} \Lambda_{\mu_1}^{\alpha_1}e_{\alpha_1} \otimes \sum_{\alpha_2} \Lambda_{\mu_2}^{\alpha_2} e_{\alpha_2} \otimes \dots \otimes \sum_{\beta_1} M_{\beta_1}^{\nu_1} e^{\beta_1} \otimes \sum_{\beta_2} M_{\beta_2}^{\nu_2} e^{\beta_2} \otimes \dots\right) \\
&= \sum_{\mu, \nu} \tilde T^{\mu_1\mu_2\dots}_{\nu_1\nu_2\dots}\sum_{\alpha,\beta} \Lambda^{\alpha_1}_{\mu_1}\Lambda_{\mu_2}^{\alpha_2}\dots M_{\beta_1}^{\nu_1} M_{\beta_2}^{\nu_2}\dots \left(e_{\alpha_1} \otimes e_{\alpha_2} \otimes \dots \otimes e^{\beta_1} \otimes e^{\beta_2} \otimes \dots\right) \\
&= \sum_{\alpha,\beta} \left(\sum_{\mu, \nu} \tilde T^{\mu_1\mu_2\dots}_{\nu_1\nu_2\dots} \Lambda^{\alpha_1}_{\mu_1}\Lambda_{\mu_2}^{\alpha_2}\dots M_{\beta_1}^{\nu_1} M_{\beta_2}^{\nu_2}\dots\right) \left(e_{\alpha_1} \otimes e_{\alpha_2} \otimes \dots \otimes e^{\beta_1} \otimes e^{\beta_2} \otimes \dots\right) \\
\end{align}
$$
Comparing this to our original expansion in $e_{\mu_k}$ we get that our components transform like:
$$
\begin{align}
T^{\alpha_1 \alpha_2 \dots}_{\beta_1 \beta_2 \dots} &= \sum_{\mu, \nu} \tilde T^{\mu_1 \mu_2 \dots}_{\nu_1 \nu_2 \dots} \Lambda^{\alpha_1}_{\mu_1} \Lambda^{\alpha_2}_{\mu_2} \dots M^{\nu_1}_{\beta_1} M^{\nu_2}_{\beta_2} \dots \\
\end{align}
$$
Multiplying both sides by $M^{\rho_1}_{\alpha_1}M^{\rho_2}_{\alpha_2} \dots \Lambda^{\beta_1}_{\sigma_1}\Lambda^{\beta_2}_{\sigma_2} \dots$ and summing over $\alpha, \beta$ we get:
$$
\begin{align}
\sum_{\alpha, \beta} M^{\rho_1}_{\alpha_1}M^{\rho_2}_{\alpha_2} \dots \Lambda^{\beta_1}_{\sigma_1}\Lambda^{\beta_2}_{\sigma_2} \dots T^{\alpha_1\alpha_2\dots}_{\beta_1\beta_2\dots} &= \sum_{\alpha, \beta,\mu,\nu} \tilde T^{\mu_1 \mu_2 \dots}_{\nu_1 \nu_2 \dots} \Lambda^{\alpha_1}_{\mu_1} M^{\rho_1}_{\alpha_1} \Lambda^{\alpha_2}_{\mu_2} M^{\rho_2}_{\alpha_2} \dots M^{\nu_1}_{\beta_1} \Lambda^{\beta_1}_{\sigma_1} M^{\nu_2}_{\beta_2} \Lambda^{\beta_2}_{\sigma_2}\dots \\
&= \sum_{\mu,\nu} \tilde T^{\mu_1 \mu_2 \dots}_{\nu_1 \nu_2 \dots} \delta_{\mu_1\rho_1} \delta_{\mu_2\rho_2} \dots \delta_{\nu_1\sigma_1} \delta_{\nu_1\sigma_1}\dots \\
&= \tilde T^{\rho_1 \rho_2 \dots}_{\sigma_1 \sigma_2 \dots}  \\
\end{align}
$$
Wow. This means that when we want to transform a tensor we simply need to multiply the upper indexes by $M$ and multiply the lower indexes by $\Lambda$.
### Summery
A tensor is an object that transforms like a tensor, that transformation depends on the application and for special relativity is the Lorentz transform. Further, there are two types of indexes for a tensor which tell us whether that particular index uses the normal basis or the dual basis. The top index is called contra-variant because it transforms opposite to the basis vectors ($\Lambda^{-1}$) and the bottom index is called co-variant because it transforms in the same way as the basis vectors ($\Lambda$).
### Einstein notation
We will often see the pattern of a covariant and contra-variant index using the same variable being summed over, in this case we can just drop the summation sign as it is implicit under Einstein notation:
$$
\begin{align}
\sum_\mu T^{\mu \sigma}_{\rho} A^{\lambda \nu}_{\mu} \rightarrow T^{\mu \sigma}_\rho A^{\lambda \nu}_\mu
\end{align}
$$
Indexes that are summed over are often called "summation indices" or "dummy indices".
### Examples
1. Write $A B v$ is tensor notation where $A, B$ are matrices and $v$ is a vector
2. Write $\nabla \cdot \vec A$  in tensor notation
### Exercise
It is given that the EM field tensor is given by:
$$
\begin{align}
F^{\mu \nu} = \pmatrix{0 & E_x/c & E_y / c & E_z / c \\ -E_x / c & 0 & B_z & -B_y \\ -E_y/c & -B_z & 0 & B_x \\ -E_z / c & B_y & -B_x & 0}
\end{align}
$$
Let there be an infinite coaxial cable running along the x-axis with an inner radius of $a$ and an outer radius of $b$. Let the voltage difference across the cable be $V$ and the current it's carrying be $I$ in the lab frame.

1. Find $E$ and $B$
2. Find $F^{\mu \nu}$ in a frame moving at velocity $u$ relative to the lab frame
3. Find the velocity $u$ such that the observed $B$-field is zero and from there find $E$
### Invariants
In physics we love invariants like conservation on energy ect and thus it is worth mentioning what invariants look like and how we can make them. Whist the tensors themselves are always invariant under changes of basis their elements are not and these components are what we mean when we refer to invariant.

An invariant tensor is one which has no non-dummy index. Under a transform, as can be seen, the product does not change as the covariant and contra-variant Lorentz transform cancels:
$$
\begin{align}
\tilde T^\mu_\nu \tilde A^{\nu}_\mu &= M_\alpha^\mu \Lambda_\nu^\beta T^\alpha_\beta M_\gamma^\nu \Lambda_\mu^\delta A^\gamma_\delta \\
&= (M_\alpha^\mu \Lambda_\mu^\delta)(M_\gamma^\nu \Lambda_\nu^\beta) T_\beta^\alpha A_\delta^\gamma \\
&= (\delta_\alpha^\delta)(\delta_\gamma^\beta) T_\beta^\alpha A_\delta^\gamma \\
&= T_\beta^\alpha A_\alpha^\beta
\end{align}
$$
### Raising and lowering indices
We will start by establishing a way to measure the "distance" between two events in spacetime. This distance should be invariant under a Lorentz transformation so that it is constant for all observers and should follow the usual notions of a metric.

The simplest candidate for this is just using the time elapsed for an observer who when directly between the two events, the rest time / proper time $\tau$. 

Now using the Lorentz transformation, if we have the displacement vector between the events in a particular reference frame then:
$$
\begin{align}
\pmatrix{c\tau \\ 0} &= \gamma \pmatrix{1 & -\beta \\ - \beta & 1} \pmatrix{c\Delta t \\ \Delta x} \\
0 &=  \gamma [\Delta x - c\beta \Delta t] \\
\Delta x &= c\beta \Delta t \\
c\tau &= \gamma[c\Delta t - \beta \Delta x] \\
&= \frac{c\Delta t - \frac{\Delta x^2}{c\Delta t}}{\sqrt{1 - \frac{\Delta x^2}{c^2\Delta t^2}}} \\
&= \frac{c^2\Delta t^2 - \Delta x^2}{\sqrt{c^2\Delta t^2 - \Delta x^2}} \\
&= \sqrt{c^2 \Delta t^2 - \Delta x^2}
\end{align}
$$
But we also want the dot product to give the square of this metric thus:
$$
\begin{align}
X_\mu X^\mu &= c^2 \Delta t^2 - \Delta x^2 - \Delta y^2 - \Delta z^2
\end{align}
$$
the only problem is what is $X_\mu$? Assume there is some tensor that takes $X^\mu$ to $X_\mu$ and call it "the metric tensor" $\eta$:
$$
\begin{align}
X_\mu X^\mu &= \eta_{\mu\nu}X^\nu X^\mu \\
X^0X^0 - X^1X^1 - X^2X^2 - X^3X^3  &= \eta_{\mu\nu}X^\nu X^\mu
\end{align}
$$
The object that achieves this is:
$$
\begin{align}
\eta = \pmatrix{1 & 0 & 0 &0 \\ 0 & -1 & 0 & 0 \\ 0 & 0 & -1& 0  \\ 0 & 0 & 0 & -1}
\end{align}
$$
## 4-Vectors
A 4-vector is a 4 dimensional vector that transforms via a Lorentz transform. For instance, an events space-time position is a 4-vector $X^\mu$ but a vector formed from components of the for vectors $A^\mu, B^\nu, C^\rho, D^\sigma$ like so $E^\mu = (A^0, B^1, C^2, D^3)$ is not a 4-vector.
### Finding a 4-vector
Something is a 4-vector if the inner product of it and a known 4-vector remains constant under a Lorentz transform:
$$
\begin{align}
K^\nu &= (c\omega, k_1, k_2, k_3) \\
K_\nu X^\nu &= constant
\end{align}
$$
because a scalar field's value should be constant at a specific event point in space.
### 4-Velocity
Take our 4-displacement $X^\mu$ and lets make a new velocity out of it by differentiating. We can not differentiate wrt time as that would be $\frac{dX^\mu}{d X^0}$ which is not a 4-vector hence we differentiate to the invariant $\tau$ instead:
$$
\begin{align}
U^\mu &= \frac{d X^\mu}{d\tau}  \\
&= \left(c \frac{dt}{d\tau}, \frac{dx}{dt}\frac{dt}{d\tau}, \frac{dy}{dt}\frac{dt}{d\tau}, \frac{dz}{dt}\frac{dt}{d\tau} \right) \\
&= \left(c \frac{dt}{d\tau}, v_x\frac{dt}{d\tau}, v_y\frac{dt}{d\tau}, v_z\frac{dt}{d\tau} \right) \\
\end{align}
$$
Now we just need to find $\frac{dt}{d\tau}$ like so:
$$
\begin{align}
c^2(d\tau)^2 &= c^2 (dt)^2 - (dx)^2 - (dy)^2 - (dz)^2 \\
c^2\left(\frac{d\tau}{dt}\right)^2 &= c^2 \left(\frac{dt}{dt}\right)^2- \left(\frac{dx}{dt}\right)^2 - \left(\frac{dy}{dt}\right)^2 - \left(\frac{dz}{dt}\right)^2 \\
c^2\left(\frac{d\tau}{dt}\right)^2 &= c^2 - v_x^2 - v_y^2 - v_z^2 \\
\frac{d\tau}{dt} &= \sqrt{1 - \beta^2} \\
\frac{dt}{d\tau} &= \gamma \\
\end{align}
$$
Thus:
$$
\begin{align}
U^\mu &= \gamma (c,\vec v)
\end{align}
$$
### 4-Momentum
To get to momentum we use the normal 3-vector relation $\vec p = m\vec v$  and replace everything with 4-vectors to get:
$$
\begin{align}
P^\mu &= m U^\mu \\
&= (m \gamma c, \gamma \vec p)
\end{align}
$$
where $m$ is the "rest mass" of the particle. 

Now, you will have to take my word for this because the derivation requires Lagrangian mechanics but the first term is the energy of the particle divided by $c$: $P^\mu = (E / c, \gamma \vec p)$.

We can now see that in the rest frame we have $E = mc^2$. Further, we have the relation:
$$
\begin{align}
\tilde P_\mu \tilde P^\mu &= P_\mu P^\mu \\
(mc, \vec 0)_\mu (mc, \vec 0)^\mu &= (E / c, \gamma \vec p)_\mu(E/c, \gamma \vec p)^\mu \\
m^2 c^2 &= E^2 / c^2 - \gamma^2 p^2 \\
E^2 &=  m^2 c^4 + \gamma^2 c^2 p^2
\end{align}
$$
