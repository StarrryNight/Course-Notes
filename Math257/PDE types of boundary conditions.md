### Dirichlet Boundary Conditions (Constant boundary)
$u(0,t) = A_0$
$u(1,t) = A_1$

#### Example: Heat Equation

>$u_t = \alpha^2 u_{xx}$

Boundary conditions: 
$u(0,t) = A_0$
$u(1,t) = A_1$

Initial condition:
$u(x,0) = g(x)$

$u_t$ can use the normal approximation equation: $\frac{U_n^{k+1}-U^k_n}{\Delta t}$
$u_{xx}$ can use the normal approximation equation: $\frac{U_{n+1}^{K}-2U^k_n-U_{n-1}^{K}}{\Delta t}$
So: $U_n^{k+1}-U^k_n = U_{n+1}^{K}-2U^k_n-U_{n-1}^{K}$

In PDE we want to solve for the next time, so:
$U_n^{k+1} =U^k_n+ [U_{n+1}^{K}-2U^k_n-U_{n-1}^{K}]$

We can write this as a matrix
$\hat{U}^{k+1} = A\hat{U}^k$

Based on the equation we got, the matrix looks like:
$\begin{bmatrix} U_0 \\ U_1\\ U_2 \\ U_3 \\  ... \\ U_N \end{bmatrix}^{k+1} = \begin{bmatrix} 1&0&0&0&0 \\  \gamma & 1-2\gamma &\gamma&  \\&\gamma & 1-2\gamma &\gamma& \\ && \gamma & 1-2\gamma &\gamma \\...&...&...&...&...\\0&0&0&0&1  \end{bmatrix}\begin{bmatrix} U_0 \\ U_1\\ U_2 \\ U_3 \\  ... \\ U_N \end{bmatrix}^k$

### Neumann Boundary Conditions (Constant derivative of boundary)
$u_x(0,t) = q_0$
$u_x(1,t) = q_1$
Same thing, we derive the stuff and write it in a matrix. This time there will be an extra constant vector based on your calculation
### Robin Type
$u(0,t) + u_x(0,t) = B_0$
