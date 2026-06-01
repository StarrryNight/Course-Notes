
### Numerical Methods

> $u_t = \alpha^2 u_{xx}$

$u_t$ can use the normal approximation equation: $\frac{U_n^{k+1}-U^k_n}{\Delta t}$
$u_xx$ can use the normal approximation equation: $\frac{U_{n+1}^{K}-2U^k_n-U_{n-1}^{K}}{\Delta t}$
So: $U_n^{k+1}-U^k_n = U_{n+1}^{K}-2U^k_n-U_{n-1}^{K}$

In PDE we want to solve for the next time, so:
$U_n^{k+1} =U^k_n+ [U_{n+1}^{K}-2U^k_n-U_{n-1}^{K}]$

We can write this as a matrix
$\hat{U}^{k+1} = A\hat{U}^k$

Based on the equation we got, the matrix looks like:
$\begin{bmatrix} U_0 \\ U_1\\ U_2 \\ U_3 \\  ... \\ U_N \end{bmatrix}^{k+1} = \begin{bmatrix} 1&0&0&0&0 \\  \gamma & 1-2\gamma &\gamma&  \\&\gamma & 1-2\gamma &\gamma& \\ && \gamma & 1-2\gamma &\gamma \\&&&\\0&0&0&0&1  \end{bmatrix}\begin{bmatrix} U_0 \\ U_1\\ U_2 \\ U_3 \\  ... \\ U_N \end{bmatrix}^k$


### In 2D, we use the laplace operator
> $U_t = \gamma^2 \nabla^2 u = \gamma^2(u_{xx}+u{yy})$

Boundary conditions:
$u(0,t) = u(L,t) = 0$

Initial condition:
$u(x,0) = f(x)$

### [[Separation of Variables]]
Let $u(x,t) = X(x)T(t)$
$So u_t(x,t)=X\dot{T}$
$u_x(x,t)=\dot{X}T$
$u_{xx}(x,t)=\ddot{X}T$

 So heat equation becomes:
 $\frac{\dot{T}}{T} = \alpha^2 \frac{\ddot{X}}{X}=\lambda$

We get:
$\dot{T}-\lambda \alpha^2T=0$
$\ddot{X}-\lambda X=0$
$X(0) = X(h) = 0$
Solve them separately

This is an eigenvalue problem
$\ddot{X}-\lambda X=0$
$X(0) = X(h) = 0$

## We consider these three cases, and test if which one is not trivial
If $\lambda>0$
$X(x) = A\sinh(ux)+B\cosh(ux)$
In our boundary condition, we need
$X(x) = A\sinh(ux)+B\cosh(ux)=9$
So B must be 0, and A must be 0 because X(h) is 0 too

if $\lambda=0$
then $x''=0$
Then 
X(x)=Ax+B
X(0)= B = 0
X(h) Ah = 0
So A = 0
Then this is trivial as well

if $\lambda<0$
let $\lambda = -u^2$
$x''+u^2x =0$
and its sin and cos when we solve this

$X(x)=Asin(ux)+Bcos(ux)$
When X = 0, B = 0
When X(h), Asin(uh)=0. 
This means $uh=n\pi$
so $u=n\pi/h$
Then we can get
$\lambda=-(\frac{n\pi}{h})^2$
$X_n(x)=B_n\sin(u_n x)$

From above, we know:
$T=e^{\lambda \alpha^2 t}$

We know: $U(x,t)=X(x)T(t)$
$U_n(x,t) = e^{-u_n^2\alpha^2 t}\sin(u_n x)$
So using all the $ns$:
$\sum\limits^\infty_{n=1}bne^{-u_n^2\alpha^2t}\sin(u_nx)$


At boundary condiiton of u(x,0):
$\sum\limits^\infty_{n=1}b_n\sin(\frac{n\pi}{\lambda}x)$

