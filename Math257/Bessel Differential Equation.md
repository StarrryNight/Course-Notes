> The way we describe cylindrical/spherical systems in ode. It has different "kinds" but they are just diffenet solutions in frobenius method based on different equations. We want to solve for the coefficients with boundary conditions and thats where the fuzz comes i but they are just diffenet solutions to froin frobenius solmethod based on different equations. We want to solve for the coefficients in with boundary conditions and thats where the fuzz comes inn

### $x^2y''+xy'+(x^2-\alpha^2)y=0$
--> Bessel function of order alpha
$x=0$ is a singular point, and it is regular, so we use [[Frobenius method]]

### Solving for r:
$r=-\alpha$ and $r=\alpha$
$a_n = \frac{-a_{n-2}}{(r+n)^2-\alpha^2}, n\ge2$
so:
$a_n=\frac{-a_{n-2}}{n(n+2\alpha)}$

Basically, we found that $a_1=0$ if $v \ne-1/2$, and $a_1$ is arbitrary if $a_1=1/2$

So when $n$ is even, there is a recursive relation






Case 2:
if $\alpha=0$, repeated root
## Bessel Function of the First Kind
if $\alpha$ is not integer
$y(x)=C_1J_\alpha(x)+C_2J_{-\alpha}(x)$


## Bessel Function of the Second Kind case 1
if $\alpha = 0$:
Not defined at origin, repeated root
$y(x)=C_1J_0(x)+C_2Y_0(x)$
$\lim\limits_{x\to 0} J_0(x)=1$
$\lim\limits_{x\to 0} Y_0(x)=-\infty$
$Y_\alpha = lnx\cdot y_1+\Sigma$

## Bessel Function of the Second Kind case 2
if $\alpha$ is an integer: 
$y(x)=C_1J_\alpha(x)+C_2Y_{\alpha}(x)$
$Y_\alpha = \alpha lnx\cdot y_1+\Sigma$


# Evaluate these with physical boundary solutions
1. If its the first kind, they just work and we can solve for C1 and C2
2. If its second kind, we drop Y_a term in physical solutions because it blows up in r = 0
	1. However, if what we have is hollow, then we can inlcude the Y_a term