Only for linear partial differential equations
## Theory

> If the equation is linear, we can rewrite the time/space derivatives as functions containing only its variable. Then we can solve them separately

## Procedure
1. Setup:
	1. Write $U(x,t) = X(x)T(t)$
	2. Differentiate to get each derivative in the PDE (using heat equation as example)
		1. $u_{xx} = X''T$
		2. $u_{t} = X\dot{T}$
		3. Substitute into PDE:
			1. $X\dot{T}= \alpha^2 X''T$
		4. Divide each side by $XT$
			1. $\frac{\dot{T}}{T}=\alpha^2 \frac{X''}{X}$
2. Substitute them into the old PDE
3. Equate equation to a constant lambda
	1. e.g. $\frac{\dot{T}}{T} = \alpha^2\frac{\ddot{X}}{X} = \lambda$
	2. Tricks: 
		1. Move $\alpha^2$ to time cuz its easier to solve
			1. CHange rhs to $-u^2$ if solving second order
4. Solve for each side $= \lambda$ separately
	1. For second order, there are "cases" on lambda's sign, note that we might want to convert $\lambda$ into $-\lambda^2$ for convenience
	2. Using the boundary conditions, disregard the ones that make lambda definitely trivial
		1. Note that we are not picking one, but we are combining all the non trivial ones
	3. Using the boundary conditions, find an equation for when lambda is not trivial. Usually, that will included a recurring $n$
5. Combine the two functions we got since we know: $U(x,t) = X(x)T(t)$
6. If it includes a recurring $n$, write it in a summation from $n=1 \to \infty$ with a coefficient $b_n$ or $a_n$
7. Find the coefficients

## Finding $b_n$ or $a_n$

### Dirichlet Boundary
	
1. Write initial condition as a fourier series with coefficient $b_n$

> 	$f(x) = \sum\limits_{n=1}^\infty b_n \sin(\frac{n \pi x}{L})$

2. After some manipulation and exploitation of the orthogonal trigonometric functions theorem, we will get:

	> $b_n  = \frac{2}{L} \int^L_0 f(x) \sin(\frac{n\pi x}{L}) dx$
	
3. Plug this back into the $U(x,t)$ equation to get the final answer
### Neumann Boundary
	
1. Write initial condition as a fourier series with coefficient $b_n$

> 	$f(x) =\frac{a_0}{2}+ \sum\limits_{n=1}^\infty a_n \cos(\frac{n \pi x}{L})$

2. After some manipulation and exploitation of the orthogonal trigonometric functions theorem, we will get:

	> $a_n  = \frac{2}{L} \int^L_0 f(x) \cos(\frac{n\pi x}{L}) dx$
	
3. Plug this back into the $U(x,t)$ equation to get the final answer. Add a constant: $\frac{a_0}{2}$

## Solving the final form
Just plug in the values 
## Examples
[[Heat Equation]]
