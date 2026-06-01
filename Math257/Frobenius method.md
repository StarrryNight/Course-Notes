Basically:
1. Assume y(x) as a power series, with an extra term:
	1. $y = \sum\limits_{n=0}^{\infty} a_n (x-x_0)^{n+r}$	
2. Differentiate the power series to get other terms in the ODE
	1. $y' = \sum\limits_{n=0}^{\infty}(n+r) a_n (x-x_0)^{n+r-1}$
	2. $y'' = \sum\limits_{n=0}^{\infty}(n+r)(n+r-1) a_n (x-x_0)^{n+r-2}$
3. Manipulate the terms (especially power of x) so they can be combined or grouped 
	1. we can make the series start at $n=2$, which leaves us some new extra terms
4. Simplify the terms by combing the terms with the same x power, shift term again so all power series start at the same spot
	1. Make the powers of x equal by using k = n+(?) for each term
	2. Align indices and group extra terms
5. We use the ***extra terms*** (Indicial equation) to solve for $r_1$, $r_2$, and $a$, because we know everything must add up to zero
6. Plug in $r_1$, $r_2$ separately, with $a_1$, and now can solve the recursive relation
7. Convert back to functions from power series, if can't, its fine
	1. Based on the relation of $r_1$ and $r_2$, we write it differnetly:
		1. $r_1-r_2 =$ ***not integer***
			1. That means the two series and functions are completely seperated
		2. $r_1 =r_2$
			1. We need to introduce logarithm like [[Cauchy-Euler ODE]]
		3. $r_1-r_2=$ ***integers***
			1.  When we found the $r$ from $a_0$ and plug it in $a_1$
				1. there might be a division by 0 error
				2. If there isnt, --> subcase 1
				3. If there is, --> subcase 2
			2. Subcase 1: The series approach 0 at the same time
				1. Then its chill, just do it like case 1
			3. Subcase 2: 
				1. $y_2 = C y_1(x) ln(x)+x^{r_2} \sum\limits_{n=0}^\infty b_n x^n$
				2. Solve for $C$ and $b_n$ 
					1. Separate and differentiate and plug in ODE to solve for each.
8. Use ratio law to find radius of convergence




