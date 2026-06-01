[[PDE types of boundary conditions]]

## Notation
At a specific time and space
$u(x,t) = u(x_n, t_k)=U^k_n$

## Procedure
1. Rewrite PDE using [[Derivative Approximations]], using forward differences or second order central differences (or more if needed)
2. Rearrange and solve for $u_{t+1}$
3. Merge to coefficients into a common variable $\gamma$
4. Rewrite it as a matrix $\hat{U}^{k+1} = A\hat{U}^k$ 
	1. We might need an another term, $B\hat{U}^{k-1}$ if the equation has it
5. Interior rows can be generalized using the equation we had in step 3 
6. Boundary conditions depends on the type
	1. Dirchlet: $u_{t+1}$ is just $u_{t}$, so boundaries just have a 1 in the corner
	2. Neumann: We need to use ghost nodes
	3. More to see in Handling Boundaries


## Handling Boundaries
#### Dirchlet boundaries:
For Dirchlet boundaries, boundary value stays as a constant. So it makes sense for the exterior rows to just be 1 in the corner.

>$\begin{bmatrix} U_0 \\ U_1\\ U_2 \\ U_3 \\  ... \\ U_N \end{bmatrix}^{k+1} = \begin{bmatrix} 1&0&0&0&0 \\  \gamma & 1-2\gamma &\gamma&  \\&\gamma & 1-2\gamma &\gamma& \\ && \gamma & 1-2\gamma &\gamma \\&&&\\0&0&0&0&1  \end{bmatrix}\begin{bmatrix} U_0 \\ U_1\\ U_2 \\ U_3 \\  ... \\ U_N \end{bmatrix}^k$

As shown, $U_0^{k+1} = U_0^k$  and $U_N^{k+1} = U_N^k$  no matter what, satisfying the boundary condition

### Neumann Boundaries
For Neumann Boundaries, the derivative of boundaries are constant. we can use ghost nodes. Since the boundary derivative is provided, we can use [[Derivative Approximations]], specifically the Central Differences and solve for $U^k_{n-1}$. 

> $\frac{U^k{n+1} - U^k_{n-1}}{2\Delta x} = g$
> $U^k_{n-1}= U_{n+1}^k-2\Delta x g$

Then we can plug it back in the pde equation to get the boundaries.

## Examples
[[Heat Equation]]
[[Wave Equation]]
## Jacobi Iteration