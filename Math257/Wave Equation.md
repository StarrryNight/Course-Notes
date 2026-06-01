$U_{tt}=C^2U_{xx}$
Conditions:
$0<x<L, t>0$

Boundary conditions:
$u(0,t)=A_0A$
$u(L,t)=A_1$

Initial conditions:
$u(x,0) = f(x)$
$u_t(x,0) = g(x)$


### [[Numerical Methods]]
We basically have:

$\frac{U^{k+1}_n - 2U^k_n+U_n^{j-1}}{{\Delta t}^2}= C^2\frac{U^{k}_{n+1} - 2U^k_n+U_{n-1}^{k}}{{\Delta x}^2}$
let $\gamma = C\Delta t / \Delta x$

So we get:
$U^{k+1}_n = (2-2\gamma^2)U^k_n+\gamma^2 U^k_{n+1}+ \gamma^2 U^k_{n-1}-U^{k-1}_n$

Making this a matrix:
$\begin{bmatrix} U_0 \\ U_1\\ U_2 \\ U_3 \\ \vdots \\ U_N \end{bmatrix}^{k+1} = \begin{bmatrix} 1&0&0&0&0 \\ \gamma & 2-2\gamma &\gamma&0&0 \\ 0&\gamma & 2-2\gamma &\gamma&0 \\ 0&0& \gamma & 2-2\gamma &\gamma \\ &&&\ddots\\ 0&0&0&0&1 \end{bmatrix}\begin{bmatrix} U_0 \\ U_1\\ U_2 \\ U_3 \\ \vdots \\ U_N \end{bmatrix}^{k} - \begin{bmatrix} 0&0&\cdots&0 \\ 0&1&\cdots&0 \\ \vdots&&\ddots&\vdots \\ 0&0&\cdots&0 \end{bmatrix}\begin{bmatrix} U_0 \\ U_1\\ U_2 \\ U_3 \\ \vdots \\ U_N \end{bmatrix}^{k-1}$o

