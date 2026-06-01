Basically frst order euler equations, but with the form of:
$ar^2 x''+b  rx'+ c x = 0$
Or we can rearrange to get the cauchy euler form
### Derivation
We know the solution will have the form of $x^r$
Differentiate it twice, we get:
- $y = x^r$
- $y' = rx^{r-1}$
- $y''=r(r-1)x^{r-2}$

So 
$a r(r-1) x^r + br x^r + cx^r = 0$

Rearrange:
$a r^2 - ar + br + c = 0$

It can be converted into the quadratic form:
$ar^2 + (b-a)r + c = 0$

Then we solve for r

Then its similar to finding complementary solution in general

#### $\Delta >0$:
$x(r) =C_1 x^{r_1} + C_2 x^{r_2}$
#### $\Delta =0$:
$x(r) =C_1 x^r + C_2 x^r ln(x)$
(derivation uses reduction of order to find another root)
#### $\Delta <0$:
$r=\alpha \pm \beta i$
$x(r) =x^\alpha[C_1 cos(\beta ln x) + C_2 sin(\beta ln x)]$


### Particular solution
If case is non-homogenous, we will need to guess the solution. If non homogenous term overlaps with complementary solution, keep mulitplying it by lnx
### Edge Cases
When $\Delta >0$,  if one of $r$ is negative in $x^r$, as x approaches 0, the function diverges to infinity.
If domain contains 0, this violates the requirement that the solution must be bounded at the regular point x =0.
So we need to set the coefficient of that term to be at 0. 
Same for when $\Delta =0$, because the ln term blows up.





